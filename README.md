# Hamza Shoe Center — Dukaan Manager

An offline-first, bilingual (Hindi / Hinglish) retail management app built for a real footwear shop in Sikanderpur, Ballia (UP). It runs the shop day to day: billing, size-wise stock, customer credit (udhaar), purchases, suppliers, expenses, daily cash closing and monthly profit.

**Live app:** https://hamza-shoe-center-app.netlify.app (each device starts with its own empty, PIN-locked copy — no shop data is online)

> Screenshots: _add 3–4 phone screenshots here (Home, Bill, Stock, Reports)._

## Why I built it

Small shops in India often run on paper registers: stock by size is hard to track, credit (udhaar) gets forgotten, and the owner can't see real profit. Paid billing software is expensive and usually English-only. This app gives a small shop a free, offline tool in the language the staff actually speak.

## Features

| Area | What it does |
|---|---|
| Billing | 30-second counter billing, split payments (cash / UPI / card / udhaar), print and WhatsApp bills, bill numbers like `HSC-0001` |
| Stock | Size-wise inventory for every product, low-stock and out-of-size alerts, stock count adjustments with reasons |
| Returns | Returns and size exchanges with refunds to cash, UPI or udhaar; owner-only bill cancel with audit trail |
| Udhaar Khata | Customer credit ledger with running balance, payment collection and WhatsApp reminders |
| Purchases & Suppliers | Supplier bills, purchase-rate updates, supplier ledgers and dues |
| Demand & Reorder | Logs customer requests and builds an automatic order list from 30/60-day sales velocity and low stock |
| Expenses & Galla | Expense categories and a daily cash reconciliation (expected vs counted cash) |
| Reports | Profit & loss, sales, stock value, dead stock, cash flow and yearly view; CSV export for Excel |
| Security | Owner and staff PINs with role-based access, staff discount limits and an activity log |
| Data safety | JSON backup and restore; all data stays on the device |

## Tech

- Single-file web app: **HTML, CSS and vanilla JavaScript** (no framework)
- **Progressive Web App**: installable, works offline via a service worker (`sw.js`)
- Data stored on-device with `localStorage`; JSON backup / restore and CSV export
- Hosted on **Netlify**; also packaged as a signed **Android app (TWA)** — `.well-known/assetlinks.json` links the Android app to this site
- Built with AI-assisted development; product design, requirements, testing and deployment by me

## Run it locally

```bash
# any static server works, for example:
python -m http.server 8000
# then open http://localhost:8000
```

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (UI, logic and styles) |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest` | App name, icons and install settings |
| `download.html` | Android APK download page |
| `.well-known/assetlinks.json` | Verifies the Android app for this domain |

## Roadmap

- Online sync so several phones share one set of data
- Barcode labels and scanning
- Google Play listing

## Author

**Arslan Farooqui** — [LinkedIn](https://www.linkedin.com/in/arslan-farooqui-7734a126b)
