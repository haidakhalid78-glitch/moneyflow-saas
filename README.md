# MoneyFlow — Local-first budget tracker

MoneyFlow is a lightweight personal budget and expense tracker that runs in the browser.

## Features

- Add income and expense transactions in MAD.
- Monthly totals for income, expenses, balance, and transaction count.
- Monthly spending limit with a progress bar.
- Expense breakdown by category.
- Delete individual transactions.
- Export transactions to CSV.
- Backup and restore data as JSON.
- Basic offline support through a service worker.

## Privacy model

All transactions are stored in the browser's local storage on the device. There is no server, account, database, analytics, or cloud synchronization. The user is responsible for exporting backups. Clearing browser data may erase the records.

## Run locally

Open `index.html` in a modern browser. For PWA/offline testing, serve the folder over localhost or HTTPS so the service worker can register.

## Current product status

This is a usable local-first web app, **not yet a full SaaS**. It has no user authentication, cloud sync, multi-device access, or subscription system. A one-time manual setup service is described in `payment.html`. It does not unlock software features or provision an account. The page intentionally requests a dedicated MoneyFlow PayPal link by email; it does not reuse the IdeaScore checkout URL. Cloud features would require a secure backend, database, privacy/security review, and operating costs; do not claim they exist.

## Manual QA checklist

- [ ] Add income and expense records.
- [ ] Check monthly totals and category breakdown.
- [ ] Change month filter.
- [ ] Set and exceed a monthly budget.
- [ ] Export CSV and open it in a spreadsheet.
- [ ] Export JSON, clear data, and restore the backup.
- [ ] Reload and confirm local persistence.
- [ ] Test offline behavior after the first successful load.

## Monetization path

A zero-upfront-cost first offer is a customized budget setup or spreadsheet-to-MoneyFlow migration service for freelancers and small shops. Validate demand before adding cloud accounts or subscriptions. Never collect a customer's financial records without clear consent and an appropriate secure storage design.

## Paid service checkout

The `payment.html` page describes a one-time manual setup service and provides an email request for a dedicated MoneyFlow PayPal checkout link. It deliberately does not reuse the IdeaScore PayPal URL. The public support address is `Cleanerfootprint@gmail.com`. The offer is a one-time, manually fulfilled setup service: budget/category setup guidance, one compatible initial CSV import, a local-backup guide, and one onboarding session. Payment does not automatically provision or configure the app. Verify the payment in PayPal, then agree the scope and delivery with the buyer by email. No PayPal webhook, automated order intake, hosted fulfillment workflow, or verified sales are configured. Confirm the live deployment and test the checkout path before advertising it. The service price is 18 EUR; confirm the dedicated payment link and displayed currency with the buyer before collecting payment.
