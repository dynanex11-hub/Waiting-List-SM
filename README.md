# Waiting-List-SM

Waiting list app for **Yonny 鱼你 AEON Seri Manjung (SM)** — Dynanex Sdn Bhd.

**App link:** https://dynanex11-hub.github.io/Waiting-List-SM/

Front staff (incl. manager) use it on the staff phone at the entrance: add guests, call / WhatsApp (EN · 中文 · BM), mark seated / no-show.

## How it works
- This repo only hosts the phone page (`index.html`).
- All data is saved in the Google Sheet "Yonny SM – Waiting List" (Apps Script, dynanex11@gmail.com). No customer data is stored here.

## Updating
- **Page (what staff see):** upload the new `index.html` → Commit. Live in 1–2 minutes.
- **Back-end logic:** update Code.gs in Google Apps Script → Deploy → Manage deployments → Edit → New version (keeps the same link).
- Do **not** rename this repo or the account — the link and the QR code would stop working.
