# My Wallet

Mobile-first personal finance & PWA budget tracker built with HTML, Tailwind CSS, and Vanilla JavaScript (MMK focused).

## Features

* **Hero Balance Overview**
  * Displays Available Balance, Total Income, and Total Expense with scope indicator (`All Time` or selected month)
* **3-View Mobile Layout + Bottom Navigation**
  * **Overview:** Budget Limit progress bar, warning banner, Direct / Split Monthly editor, and Monthly Income / Expense breakdown
  * **Add:** Income/Expense entry form with optional Spread Plan (`2`–`24` months)
  * **Records:** Month dropdown (with keyboard navigation), type filters, search, item count badge, edit/delete actions, and backup controls
* **Theme & UX**
  * Dark / Light mode toggle persisted in `localStorage`
  * Interactive onboarding guide modal, What's New modal, and modal focus trapping
  * Persistent copyright footer across all three views
* **Offline & Backup**
  * JSON export/import with safe parsing and version metadata
  * PWA support via `manifest.json`, service worker (`./sw.js`), install prompt, and update banner

## Project Structure

```text
.
├── index.html          # Main app (UI, styles, Wallet logic, tab & modal scripts)
├── manifest.json       # PWA manifest (referenced)
├── sw.js               # Service worker for offline caching & updates (referenced)
├── icon-192.png        # App icon (referenced)
└── icon-512.png        # App icon (referenced)
```

## Getting Started

1. Place `index.html` alongside your PWA assets (`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`).
2. Serve the folder over HTTP/HTTPS (required for Service Worker registration), for example:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
   ```
3. Open the local URL in a mobile or desktop browser.

## Storage Keys

* `student_wallet_pro_v1` — Transactions array
* `student_wallet_budget_v1` — Budget limit (MMK)
* `student_wallet_budget_meta_v1` — Budget mode metadata (`direct` / `split`)
* `student_wallet_theme_v1` — Theme preference (`dark` / `light`)
* `student_wallet_tab_v1` — Last active tab (`overview` / `add` / `records`)
* `student_wallet_onboarding_done_v1` — Onboarding completion flag

## Author

* **Min Thiha Tun** — Telegram: [@Tenebris_Vane](https://t.me/Tenebris_Vane)