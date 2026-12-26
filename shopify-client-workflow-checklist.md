# Shopify Client Workflow Checklist (Custom App, Non-Plus)

> Standard Shopify freelance practice. Items marked **(verify)** are things whose UI or details change often. Check the current Shopify docs before you rely on them.

## 1. Before you start
- [ ] Agree on the written scope, price and timeline, and get a deposit if you can
- [ ] Ask for a collaborator request from your Partner account, or staff access. Only ask for the permissions you need
- [ ] Confirm the client's plan. Shopify Plus changes the sandbox and multi-store options

## 2. Development (your side)
- [ ] Create a free dev store in your Partner Dashboard
- [ ] Add sample products that match the client's setup (variants, options, metafields, bundles)
- [ ] Use ngrok with a static domain, so the app URLs don't change
- [ ] Keep the code in Git
- [ ] Use a separate app for development and another for the client

## 3. Testing on the client's live store
- [ ] Back up first: export products as CSV and download the live theme
- [ ] Do theme work on a **duplicate theme** only (Online Store → Themes → Duplicate)
- [ ] Turn on app blocks and app embeds only in the duplicate theme
- [ ] Let the backend change only test products (draft, or tagged `app-test`)
- [ ] Add a dry-run mode and log every API change
- [ ] Send the client a preview link and get approval in writing

## 4. Going live
- [ ] Deploy to the VPS with HTTPS and set the production `.env`, then run migrations
- [ ] Update the app URL, redirect URLs and webhooks to the VPS domain
- [ ] Create the custom-distribution app for the client's `.myshopify.com` domain **(verify)**
  - One custom app is for one store only. Create a new app for each additional client
- [ ] Install the app on the live store
- [ ] Run on a few real products first, then on everything
- [ ] Publish the approved theme

## 5. Handover
- [ ] Give the client short usage notes
- [ ] Agree on a support or maintenance period
- [ ] Remove or reduce your access when the work is done, if the client wants that
- [ ] Collect the final payment

## Not certain
- Shopify has been moving app creation into the new **Dev Dashboard**. The exact screens and menu names change often **(verify)**
