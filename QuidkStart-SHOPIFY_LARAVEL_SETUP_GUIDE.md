# Laravel + Shopify App Setup Guide (kyon147/laravel-shopify)

A step-by-step guide for building an **embedded Shopify app** with Laravel and
[`kyon147/laravel-shopify`](https://github.com/Kyon147/laravel-shopify), tested locally through **ngrok**.

It is based on:
- the package's [GitHub wiki](https://github.com/Kyon147/laravel-shopify/wiki) and README,
- the package source (v27.5), and
- the problems we hit while setting up this project. These are marked **⚠️ Problem we hit**.

**Versions used:** PHP 8.5, Laravel 13, kyon147/laravel-shopify v27.5. The package needs PHP `^8.2` and Laravel `^12.0 || ^13.0`.

---

# ⚡ Quick Start

Short version for when you already know the idea. Each step links to the detailed section below.

### A. Shopify dashboard ([details](#4-create-the-app-in-the-shopify-dashboard))
1. Run `php artisan serve` and `ngrok http 8000`. Copy the `https://…` URL.
2. Create the app. Set **App URL** `https://<ngrok>/` and **Redirect URL** `https://<ngrok>/authenticate`.
3. ⚠️ Tick **Embed app in Shopify admin**. Set the scopes. **Release** the version.
4. Copy the **Client ID** and **Client secret**.

### B. Laravel ([details](#5-install-the-package-with--w))
```bash
composer require kyon147/laravel-shopify -W
php artisan vendor:publish --tag=shopify-config
php artisan vendor:publish --tag=shopify-jobs
php artisan shopify-app:add:variables
```

`.env`:
```dotenv
APP_URL=https://<ngrok>
SHOPIFY_API_KEY=<Client ID>
SHOPIFY_API_SECRET=<Client secret>
SHOPIFY_API_SCOPES=read_products,write_products
SHOPIFY_API_VERSION=<current version>
SESSION_SECURE_COOKIE=true
SESSION_SAME_SITE=none
QUEUE_CONNECTION=database
```

`app/Models/User.php`: add `implements IShopModel`, `use ShopModel;`, and **remove** the `'password' => 'hashed'` cast.

`bootstrap/app.php`:
```php
$middleware->trustProxies(at: '*');
$middleware->preventRequestForgery(except: ['*']);
```

`config/cache.php`:
```php
'serializable_classes' => [App\Models\User::class],
```

`routes/web.php`:
```php
Route::get('/', fn () => view('welcome'))->middleware(['verify.shopify'])->name('home');
```

`resources/views/welcome.blade.php`:
```blade
@extends('shopify-app::layouts.default')
@section('content')
    <h1>Welcome</h1>
@endsection
```

`config/shopify-app.php` → `'webhooks'`:
```php
['topic' => 'APP_UNINSTALLED', 'address' => env('APP_URL').'/webhook/app-uninstalled'],
```

### C. Run it ([details](#15-install-and-open-the-app))
```bash
php artisan migrate
php artisan config:clear && php artisan cache:clear
php artisan queue:work
```
Install the app on the dev store, then open it from **Shopify admin → Apps**.

### D. Quick checks
- [ ] ngrok inspector (<http://127.0.0.1:4040>) shows `Sec-Fetch-Dest: iframe` and `embedded=1`.
- [ ] `/?hmac` → `/authenticate/token` → `/?token=` → page renders once, no repeats.
- [ ] If the ngrok URL changed: update `APP_URL`, the dashboard URLs and webhooks, release, `config:clear`.
- [ ] Something broke? See [section 18](#18-problems-we-hit-and-how-to-avoid-them) and [section 19](#19-troubleshooting-table).

---

# 📖 Detailed Guide

## Contents

1. [Before you start](#1-before-you-start)
2. [Create the Laravel project](#2-create-the-laravel-project)
3. [Start ngrok and get your https URL](#3-start-ngrok-and-get-your-https-url)
4. [Create the app in the Shopify dashboard](#4-create-the-app-in-the-shopify-dashboard)
5. [Install the package (with -W)](#5-install-the-package-with--w)
6. [Publish the config and fill in .env](#6-publish-the-config-and-fill-in-env)
7. [Update the User model](#7-update-the-user-model)
8. [Update bootstrap/app.php (proxies and CSRF)](#8-update-bootstrapappphp-proxies-and-csrf)
9. [Allow the shop model in the cache (Laravel 13)](#9-allow-the-shop-model-in-the-cache-laravel-13)
10. [Session cookie settings](#10-session-cookie-settings)
11. [Route and first page](#11-route-and-first-page)
12. [Run the migrations](#12-run-the-migrations)
13. [Webhooks: uninstall and GDPR](#13-webhooks-uninstall-and-gdpr)
14. [Queue worker and scheduler](#14-queue-worker-and-scheduler)
15. [Install and open the app](#15-install-and-open-the-app)
16. [Building pages: links, forms and AJAX](#16-building-pages-links-forms-and-ajax)
17. [Optional features](#17-optional-features)
18. [Problems we hit and how to avoid them](#18-problems-we-hit-and-how-to-avoid-them)
19. [Troubleshooting table](#19-troubleshooting-table)
20. [Full Shopify dashboard checklist](#20-full-shopify-dashboard-checklist)
21. [Final checklist before saying "it works"](#21-final-checklist-before-saying-it-works)

---

## 1. Before you start

- [ ] PHP 8.2 or newer, Composer, Node/npm
- [ ] MySQL, or another database Laravel supports
- [ ] An [ngrok](https://ngrok.com/) account, with ngrok installed and the authtoken added
- [ ] A Shopify **Partner / Dev Dashboard** account
- [ ] A **development store** to test on
- [ ] The computer's clock synced to internet time. Session tokens are time-based, and a clock that is off causes token loops.

---

## 2. Create the Laravel project

```bash
composer create-project laravel/laravel my-shopify-app
cd my-shopify-app
```

Set up the database in `.env` (`DB_CONNECTION`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).

---

## 3. Start ngrok and get your https URL

You need the https URL **before** you set up the Shopify app.

```bash
php artisan serve          # http://127.0.0.1:8000
ngrok http 8000            # gives you https://<something>.ngrok-free.dev
```

- [ ] Copy the `https://...` forwarding URL. This guide calls it `https://<your-ngrok-domain>`.
- [ ] Keep the ngrok inspector open at <http://127.0.0.1:4040>. It's the best debugging tool for this setup.

> On free ngrok plans the URL can change when you restart ngrok. Each time it changes, repeat the
> **"If the ngrok URL changed"** steps in [section 21](#21-final-checklist-before-saying-it-works).

---

## 4. Create the app in the Shopify dashboard

The full list is in [section 20](#20-full-shopify-dashboard-checklist). These are the minimum settings:

- [ ] Create the app in the Dev Dashboard (`dev.shopify.com`) or the Partner Dashboard.
- [ ] **App URL:** `https://<your-ngrok-domain>/`
- [ ] **Allowed redirection URL:** `https://<your-ngrok-domain>/authenticate`
- [ ] ⚠️ **Embed app in Shopify admin:** ticked.
- [ ] **Scopes:** for example `read_products,write_products`
- [ ] **Release** the version.
- [ ] Copy the **Client ID** and **Client secret**.

Both URLs **must** start with `https://`. Otherwise Shopify shows
*"Oauth error invalid_request: The redirect_uri is not whitelisted"*.

---

## 5. Install the package (with -W)

```bash
composer require kyon147/laravel-shopify -W
```

`-W` (`--with-all-dependencies`) lets Composer upgrade or downgrade packages that are already installed so they work with the package's dependencies. Without it, Composer stops with a dependency conflict on a fresh Laravel project.

The service provider and facades are registered automatically. You don't need to register anything in `config/app.php` or `bootstrap/providers.php`.

> If you are moving from the old `osiset/laravel-shopify` package:
> `composer remove osiset/laravel-shopify`, then run the command above.

---

## 6. Publish the config and fill in .env

```bash
php artisan vendor:publish --tag=shopify-config      # creates config/shopify-app.php
php artisan shopify-app:add:variables                # adds the package's default variables to .env
```

Then set these in `.env`:

```dotenv
APP_URL=https://<your-ngrok-domain>

SHOPIFY_APP_NAME="My Shopify App"
SHOPIFY_API_KEY=<Client ID>
SHOPIFY_API_SECRET=<Client secret>
SHOPIFY_API_SCOPES=read_products,write_products
SHOPIFY_API_VERSION=<a current, supported version, e.g. 2026-10>

QUEUE_CONNECTION=database
```

- [ ] ⚠️ `APP_URL` is the **https ngrok URL**, not `http://localhost:8000`.
- [ ] `SHOPIFY_API_KEY` and `SHOPIFY_API_SECRET` come from the **same** app.
- [ ] `SHOPIFY_API_SCOPES` is exactly the same list as the scopes in the dashboard.
- [ ] `SHOPIFY_API_VERSION` is set. The config default (`2024-04`) is too old.

> The wiki: *"Missing auth url"* usually means the API key and secret don't match the app in your dashboard.

---

## 7. Update the User model

The package stores each **shop** as a row in `users`. `name` holds the `*.myshopify.com` domain and `password` holds the access token.

`app/Models/User.php`:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Osiset\ShopifyApp\Contracts\ShopModel as IShopModel;
use Osiset\ShopifyApp\Traits\ShopModel;

class User extends Authenticatable implements IShopModel
{
    use HasFactory, Notifiable, ShopModel;

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            // 'password' => 'hashed',   // MUST be removed: it would hash the Shopify access token
        ];
    }
}
```

- [ ] `implements IShopModel` is added.
- [ ] `use ShopModel;` is added inside the class.
- [ ] ⚠️ The `'password' => 'hashed'` cast is removed or commented out. Laravel 10+ adds it by default, and if it stays, the access token is hashed and every API call fails.

---

## 8. Update bootstrap/app.php (proxies and CSRF)

```php
->withMiddleware(function (Middleware $middleware): void {
    // Trust ngrok / load balancer headers, so Laravel builds https:// URLs
    $middleware->trustProxies(at: '*');

    // The app authenticates with Shopify session tokens, not CSRF tokens (per the package wiki)
    $middleware->preventRequestForgery(except: ['*']);
})
```

- [ ] ⚠️ `trustProxies(at: '*')` is added. Without it, Laravel thinks requests are `http`, redirects to `http://` URLs, and the browser blocks them inside the Shopify admin.
- [ ] CSRF is turned off for the app. On **Laravel 13** use `preventRequestForgery(except: ['*'])`. On Laravel 11/12 the same thing is `validateCsrfTokens(except: ['*'])`, which is deprecated in 13.

> The wiki's alternative to `trustProxies` is to force https in `AppServiceProvider::boot()`:
> `URL::forceScheme('https');`. Either works; `trustProxies` is the cleaner fix behind ngrok.

---

## 9. Allow the shop model in the cache (Laravel 13)

**⚠️ Problem we hit:** *"The script tried to access a property on an incomplete object … App\Models\User"*,
thrown in `IframeProtection`.

**Cause:** the package caches the shop model (`frame-ancestors_<shop>`), and Laravel 13's new default
`'serializable_classes' => false` won't read objects back from the cache.

`config/cache.php`:

```php
'serializable_classes' => [
    App\Models\User::class,
],
```

- [ ] `App\Models\User::class` is listed. Don't set this to `true`, because that turns the protection off for every class.
- [ ] If you get the same error for another class later, add that class to this list too.

---

## 10. Session cookie settings

The wiki recommends secure, cross-site cookies because the app runs inside an iframe on `admin.shopify.com`.

`.env`:

```dotenv
SESSION_SECURE_COOKIE=true
SESSION_SAME_SITE=none
```

- [ ] Both are set. This needs https, which ngrok provides.

---

## 11. Route and first page

The package redirects to a route named **`home`**, which must use the `verify.shopify` middleware.

`routes/web.php`:

```php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
})->middleware(['verify.shopify'])->name('home');
```

`resources/views/welcome.blade.php`:

```blade
@extends('shopify-app::layouts.default')

@section('content')
    <ui-title-bar title="Home"></ui-title-bar>

    <h1>Welcome</h1>
    <p>Shop: {{ Auth::user()->name }}</p>
@endsection
```

- [ ] The route is named `home` and has `verify.shopify`.
- [ ] ⚠️ **Every** page behind `verify.shopify` uses `@extends('shopify-app::layouts.default')`. That layout loads **App Bridge**, and without App Bridge the Shopify admin keeps reloading the app.
- [ ] Don't comment out the `@extends` line while testing. We did, and it caused a reload loop.

Middleware the package provides:

| Alias | Use |
|---|---|
| `verify.shopify` | Authenticates the shop with the session token. Use it on all app pages and AJAX routes. |
| `verify.scopes` | Checks that the granted scopes match `SHOPIFY_API_SCOPES` |
| `auth.webhook` | Verifies incoming webhooks (for custom webhook controllers) |
| `auth.proxy` | Verifies App Proxy requests |
| `billable` | Requires an active charge (when billing is on) |

---

## 12. Run the migrations

```bash
php artisan migrate
```

This adds the shop columns to `users` and creates the package tables (`plans`, `charges`, and so on).

- [ ] The migrations ran without errors.

> If you want to review or edit the package migrations first, set `SHOPIFY_MANUAL_MIGRATIONS=1`,
> run `php artisan vendor:publish --tag=shopify-migrations`, then migrate.

---

## 13. Webhooks: uninstall and GDPR

### How webhooks reach your code

`POST /webhook/{type}` runs the job class `App\Jobs\{PascalCaseType}Job`. For example:

| URL | Job class |
|---|---|
| `/webhook/app-uninstalled` | `App\Jobs\AppUninstalledJob` |
| `/webhook/orders-create` | `App\Jobs\OrdersCreateJob` |

If the job class doesn't exist, the webhook returns **500**.

### 13.1 App uninstalled (required)

```bash
php artisan vendor:publish --tag=shopify-jobs      # creates app/Jobs/AppUninstalledJob.php
```

`config/shopify-app.php` → `'webhooks'`:

```php
'webhooks' => [
    [
        'topic'   => env('SHOPIFY_WEBHOOK_1_TOPIC', 'APP_UNINSTALLED'),
        'address' => env('SHOPIFY_WEBHOOK_1_ADDRESS', env('APP_URL').'/webhook/app-uninstalled'),
    ],
],
```

- [ ] `app/Jobs/AppUninstalledJob.php` exists. The default job soft-deletes the shop and its charges.
- [ ] Topics use the GraphQL form in capitals: `APP_UNINSTALLED`, not `app/uninstalled`. The wrong form fails with *"Variable $topic of type WebhookSubscriptionTopic!"*.
- [ ] Webhooks in config are registered when a shop **installs or logs in**. If you add one later, reinstall the app.

### 13.2 Other webhooks

```bash
php artisan shopify-app:make:webhook OrdersCreateJob orders/create
```

Then add `['topic' => 'ORDERS_CREATE', 'address' => env('APP_URL').'/webhook/orders-create']` to `'webhooks'`.

### 13.3 GDPR / compliance webhooks (required for public apps)

These are **not** added in config. You set them in the dashboard ([section 20](#20-full-shopify-dashboard-checklist)).

```bash
php artisan shopify-app:make:webhook CustomersDataRequestJob customers/data_request
php artisan shopify-app:make:webhook CustomersRedactJob customers/redact
php artisan shopify-app:make:webhook ShopRedactJob shop/redact
```

- [ ] All three jobs exist. If you copy the wiki's `ShopRedactJob` example, add `use Illuminate\Support\Facades\Log;`.

> The wiki warns that webhooks (especially uninstall) can be unreliable through ngrok. Test them again on a real server.

---

## 14. Queue worker and scheduler

Webhook, script-tag and after-install jobs run on the queue. Don't use `sync` in production.

```bash
php artisan queue:work
```

If you use expiring offline tokens ([section 17.4](#174-expiring-offline-access-tokens)), add this to `routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('shopify-app:refresh-expiring-offline-tokens')->daily();
```

and run the scheduler: `php artisan schedule:work` locally, or a cron job on the server.

---

## 15. Install and open the app

1. Clear the cached config:

   ```bash
   php artisan config:clear
   php artisan cache:clear
   ```

2. Check that these three are running: `php artisan serve`, `ngrok http 8000` and `php artisan queue:work`.
3. Install the app on the dev store (dashboard → app → **Install app**, or the install link).
4. Open it from **Shopify admin → Apps → your app**. Don't visit the ngrok URL directly, because there's no shop or token there.

**A healthy load in the ngrok inspector (<http://127.0.0.1:4040>):**

```
GET /?embedded=1&hmac=...&host=...&id_token=...&shop=...   302 or 200
GET /authenticate/token?shop=...&target=...                200   (only when a token is needed)
GET /?token=...&host=...                                   200   (your page)
```

- [ ] The request header `Sec-Fetch-Dest` is **`iframe`**, not `document`.
- [ ] The first URL has **`embedded=1`**.
- [ ] Your page renders once and doesn't repeat.
- [ ] `users` has a row for `<store>.myshopify.com` with an access token in `password`.

---

## 16. Building pages: links, forms and AJAX

Every request to a `verify.shopify` route needs a **session token**. A session cookie alone isn't enough.

**Links to other pages.** Use the token helpers, not `route()`:

```blade
<a href="{{ URL::tokenRoute('orders.view', ['id' => 1]) }}">Order #1</a>
```

```php
return Redirect::tokenRedirect('orders.view', ['id' => 1]);
```

**Forms.** Include the token:

```blade
<form method="POST" action="{{ route('settings.save') }}">
    @sessionToken
    ...
</form>
```

**AJAX.** The package layout keeps `window.sessionToken` fresh and sets the header on `axios` and `jQuery` for you. With `fetch`, add it yourself:

```js
fetch('/api/thing', { headers: { Authorization: `Bearer ${window.sessionToken}` } });
```

- [ ] Every internal link uses `URL::tokenRoute`, or passes `host` along.
- [ ] Every form has `@sessionToken`.
- [ ] Every AJAX call sends `Authorization: Bearer <token>`.
- [ ] Look up the shop with `$request->user()` or `Auth::user()`. Never trust a `shop` parameter on its own.

---

## 17. Optional features

### 17.1 Billing

```dotenv
SHOPIFY_BILLING_ENABLED=1
SHOPIFY_BILLING_FREEMIUM_ENABLED=0
```

- [ ] Add plans to the `plans` table, preferably with a seeder. Columns: `type` (`RECURRING`/`ONETIME`), `name`, `price`, `interval` (`EVERY_30_DAYS`/`ANNUAL`), `capped_amount`, `terms`, `trial_days`, `test`, `on_install`.
- [ ] Only **one** plan has `on_install = 1`.
- [ ] Set `test = 1` while developing. Development stores can only accept test charges.
- [ ] Protect routes with `->middleware(['verify.shopify', 'billable'])`.
- [ ] Link to plan changes with `URL::tokenRoute('billing', ['plan' => 2])`.

### 17.2 Run code after install / login

```bash
php artisan make:job AfterAuthenticateJob --no-interaction
```

`config/shopify-app.php`:

```php
'after_authenticate_job' => [
    'job'    => \App\Jobs\AfterAuthenticateJob::class,
    'inline' => false,   // true = run before the page loads
],
```

- [ ] The job runs on **every** login, not only the first install. Guard any one-time setup yourself.

### 17.3 Script tags

- [ ] Add `write_script_tags` to the scopes in **both** `.env` and the dashboard.
- [ ] Configure `'scripttags'` in `config/shopify-app.php`, with `src` pointing to an https URL.

### 17.4 Expiring offline access tokens

The package README says Shopify **requires** expiring offline tokens for new public apps created on or after **1 April 2026**.

```dotenv
SHOPIFY_EXPIRING_OFFLINE_TOKENS=true
```

- [ ] The package migrations have run. They add the refresh-token columns.
- [ ] The scheduler from [section 14](#14-queue-worker-and-scheduler) is set up.
- [ ] ⚠️ `APP_KEY` must never change. Refresh tokens are encrypted with it.

---

## 18. Problems we hit and how to avoid them

### Problem 1: "incomplete object App\Models\User" (500 on `/authenticate/token`)

| | |
|---|---|
| **Symptom** | `IframeProtection::handle(): The script tried to access a property on an incomplete object … App\Models\User` |
| **Cause** | Laravel 13's `cache.serializable_classes => false` stops the cached shop model being read back |
| **Fix** | Add `App\Models\User::class` to `serializable_classes` in `config/cache.php` ([section 9](#9-allow-the-shop-model-in-the-cache-laravel-13)), then `php artisan config:clear` |
| **Not a cache problem** | `cache:clear` alone only fixes one page load. The next request caches the model again and fails |

- [ ] `config/cache.php` → `serializable_classes` includes `App\Models\User::class`.

### Problem 2: redirects go to `http://` behind ngrok

| | |
|---|---|
| **Symptom** | The ngrok inspector shows `Location: http://<ngrok-domain>/authenticate/token…` |
| **Cause** | Laravel doesn't trust ngrok's `X-Forwarded-Proto: https` header, so it builds `http` URLs. The browser blocks `http` inside the `https` admin |
| **Fix** | `$middleware->trustProxies(at: '*')` in `bootstrap/app.php` ([section 8](#8-update-bootstrapappphp-proxies-and-csrf)), and `APP_URL=https://…` |

- [ ] `trustProxies(at: '*')` is in `bootstrap/app.php`.
- [ ] `APP_URL` is the https ngrok URL.

### Problem 3: the welcome page had no App Bridge

| | |
|---|---|
| **Symptom** | The app kept reloading even with valid tokens |
| **Cause** | The `@extends('shopify-app::layouts.default')` line in `welcome.blade.php` was commented out, so App Bridge never loaded |
| **Fix** | Every app page extends `shopify-app::layouts.default` ([section 11](#11-route-and-first-page)) |

- [ ] Every page behind `verify.shopify` extends the package layout.

### Problem 4: endless reload loop while ngrok shows "200 OK"

| | |
|---|---|
| **Symptom** | ngrok shows `/?hmac=…` → `302` → `/authenticate/token` → `200 OK`, repeating every few seconds, and never `/?token=…` |
| **How to spot it** | Request headers show `Sec-Fetch-Dest: document` (not `iframe`), and the URL has **no** `embedded=1` or `id_token` |
| **Cause** | The app was **not embedded** in the dashboard. App Bridge sends the page back to the admin, and the admin sends it straight back to the app, so it never stops |
| **Fix** | Dashboard → app → **Embed app in Shopify admin: ticked**, then release the version. No code change |

- [ ] "Embed app in Shopify admin" is ticked and the version is released.
- [ ] The ngrok inspector shows `Sec-Fetch-Dest: iframe` and `embedded=1`.

### Problem 5: `No authenticated user or shop domain` (MissingShopDomainException)

| | |
|---|---|
| **Symptom** | 500 on `/authenticate` |
| **Cause** | `/authenticate` was opened directly, without `?shop=…` (or a bot hit it) |
| **Fix** | Always open the app from **Shopify admin → Apps** |

### Problem 6: uninstall webhook returns 500

| | |
|---|---|
| **Cause** | No `App\Jobs\AppUninstalledJob` class, so `/webhook/app-uninstalled` has nothing to run |
| **Fix** | `php artisan vendor:publish --tag=shopify-jobs` ([section 13](#13-webhooks-uninstall-and-gdpr)) |

- [ ] `app/Jobs/AppUninstalledJob.php` exists.

---

## 19. Troubleshooting table

**Check these first:** the ngrok inspector (<http://127.0.0.1:4040>), then `storage/logs/laravel.log`.

| What you see | Likely cause | Fix |
|---|---|---|
| `incomplete object App\Models\User` | Laravel 13 cache serialization | [Section 9](#9-allow-the-shop-model-in-the-cache-laravel-13) |
| `Location: http://…` in redirects | Proxy not trusted | [Section 8](#8-update-bootstrapappphp-proxies-and-csrf) |
| Repeating `/?hmac` → `/authenticate/token`, `Sec-Fetch-Dest: document` | App not embedded | Tick "Embed app in Shopify admin" |
| Repeating `/?hmac` → `/authenticate/token`, `Sec-Fetch-Dest: iframe` | App Bridge can't get a token | Check the API key matches, the page uses the layout, and the clock is synced |
| Page loads, then reloads | Page doesn't load App Bridge | `@extends('shopify-app::layouts.default')` |
| `redirect_uri is not whitelisted` | Redirect URL wrong or not https | Dashboard redirect URL = `https://<domain>/authenticate` |
| `Missing auth url` | API key/secret don't match the dashboard app | Copy both from the same app, then `config:clear` |
| `No authenticated user or shop domain` | `/authenticate` opened without `shop` | Open from Shopify admin → Apps |
| Token expired / token loop | Computer clock out of sync | Sync the system clock |
| Webhook returns 500 | Job class missing | `vendor:publish --tag=shopify-jobs` or `shopify-app:make:webhook` |
| `Variable $topic of type WebhookSubscriptionTopic!` | Old topic format | Use `APP_UNINSTALLED`, not `app/uninstalled` |
| Webhooks never arrive | ngrok URL changed, or no queue worker | Update the webhook URLs, run `queue:work`, reinstall |
| 419 on POST | CSRF still on | `preventRequestForgery(except: ['*'])` |
| 400/403 on AJAX | No session token sent | Send `Authorization: Bearer ${window.sessionToken}` |
| API calls fail with an invalid token | `password` hashed cast still on | Remove `'password' => 'hashed'` and reinstall the app |
| App refused in the iframe | `X-Frame-Options` header from the web server | Remove `add_header X-Frame-Options` (Nginx/Forge) |
| Config change has no effect | Config is cached | `php artisan config:clear` |

---

## 20. Full Shopify dashboard checklist

Shopify moves and renames these settings fairly often. Use the setting names below to find them if a menu looks different.
In the **Dev Dashboard**, settings are saved in an **app version**, and nothing takes effect until you **release** it.

### 20.1 Account and store
- [ ] You have a Partner / Dev Dashboard account.
- [ ] You have a development store and can log in to its admin (`admin.shopify.com/store/<store>`).

### 20.2 Create the app
- [ ] **Create app** (manually / from Dev Dashboard). You don't need the CLI template because Laravel is the backend.
- [ ] Set the app name. Optionally add an icon.

### 20.3 Client credentials
- [ ] **Client ID** → `SHOPIFY_API_KEY`
- [ ] **Client secret** → `SHOPIFY_API_SECRET`
- [ ] ⚠️ Both come from the **same** app.
- [ ] If you rotate the secret, update `.env` and run `config:clear`.

### 20.4 URLs and embedding
- [ ] **App URL:** `https://<your-ngrok-domain>/`. It must be https and must not end in `/authenticate`.
- [ ] ⚠️ **Embed app in Shopify admin:** ticked.
- [ ] **Allowed redirection URL:** `https://<your-ngrok-domain>/authenticate`
- [ ] Optional: **Preferences URL** for a settings page.
- [ ] **Embed app in Shopify POS:** off unless you need it.

### 20.5 Access scopes
- [ ] **Scopes** are exactly the same as `SHOPIFY_API_SCOPES`.
- [ ] Add `write_script_tags` if you use script tags.
- [ ] **Use legacy install flow:**
  - **Unticked (recommended):** Shopify handles the install, and the package gets the token through token exchange (supported in v27).
  - **Ticked:** the OAuth redirect to `/authenticate` is used, so the redirect URL must be correct.
- [ ] If you change scopes, update `.env` and release a new version. The store approves the new scopes the next time the app is opened.

### 20.6 Webhooks
- [ ] **Webhooks API version** = `SHOPIFY_API_VERSION`.
- [ ] `app/uninstalled` → `https://<your-ngrok-domain>/webhook/app-uninstalled`, set either here or in `config/shopify-app.php`.
- [ ] Every webhook URL uses the **current** ngrok domain.

### 20.7 Compliance (GDPR) webhooks
- [ ] Customer data request → `https://<domain>/webhook/customers-data-request`
- [ ] Customer data erasure → `https://<domain>/webhook/customers-redact`
- [ ] Shop data erasure → `https://<domain>/webhook/shop-redact`
- [ ] The matching jobs exist ([section 13.3](#133-gdpr--compliance-webhooks-required-for-public-apps)).

### 20.8 Protected customer data (only if you read customers or orders)
- [ ] **API access → Protected customer data access**: choose the data you need (name, email, phone, address) and give a reason for each.

### 20.9 Billing (only if billing is on)
- [ ] Plans have `test = 1` while you use a dev store.

### 20.10 Distribution
- [ ] **Custom distribution** for one client's store, or **Public distribution** for the App Store.
- [ ] Custom apps: generate the install link for that store's domain.

### 20.11 Release and install
- [ ] **Release** the version with your settings.
- [ ] Install on the dev store.
- [ ] Open the app from **Shopify admin → Apps**.

---

## 21. Final checklist before saying "it works"

### Local code
- [ ] `composer require kyon147/laravel-shopify -W` is done.
- [ ] `config/shopify-app.php` is published.
- [ ] `.env`: `APP_URL` (https), `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_API_SCOPES`, `SHOPIFY_API_VERSION` and `QUEUE_CONNECTION`.
- [ ] `.env`: `SESSION_SECURE_COOKIE=true` and `SESSION_SAME_SITE=none`.
- [ ] `User` implements `IShopModel`, uses `ShopModel`, and the `password => hashed` cast is removed.
- [ ] `bootstrap/app.php`: `trustProxies(at: '*')` and `preventRequestForgery(except: ['*'])`.
- [ ] `config/cache.php`: `serializable_classes` includes `App\Models\User::class`.
- [ ] Home route: `verify.shopify` + `->name('home')`.
- [ ] Every app page: `@extends('shopify-app::layouts.default')`.
- [ ] `php artisan migrate` is done.
- [ ] `app/Jobs/AppUninstalledJob.php` exists, plus the GDPR jobs.
- [ ] `'webhooks'` config uses capitalised topics (`APP_UNINSTALLED`).
- [ ] Links use `URL::tokenRoute`, forms use `@sessionToken`, and AJAX sends `Bearer` tokens.

### Dashboard
- [ ] The Client ID and secret match `.env`.
- [ ] App URL = `https://<current-ngrok-domain>/`
- [ ] **Embed app in Shopify admin** is ticked.
- [ ] Redirect URL = `https://<current-ngrok-domain>/authenticate`
- [ ] The scopes match `.env`.
- [ ] Webhook and compliance URLs use the current domain.
- [ ] The version is **released**, and the app is installed on the dev store.

### Every work session
- [ ] `php artisan serve`, `ngrok http 8000` and `php artisan queue:work` are running.
- [ ] `php artisan config:clear && php artisan cache:clear` has been run after any `.env` or config change.

### If the ngrok URL changed
- [ ] Update `APP_URL` in `.env`, then run `php artisan config:clear`.
- [ ] Update the App URL, redirect URL and webhook URLs in the dashboard, then release.
- [ ] Reinstall or reopen the app so the webhooks are registered again.

### Smoke test
- [ ] Open from Shopify admin → Apps.
- [ ] ngrok shows `Sec-Fetch-Dest: iframe` and `embedded=1`.
- [ ] `/?hmac` → `/authenticate/token` → `/?token=` → the page renders once, with no repeats.
- [ ] `storage/logs/laravel.log` has no new errors.
- [ ] Uninstall and reinstall works, and `AppUninstalledJob` runs on the queue.
