# NAZFAM Quotation (live)

Internal quotation builder for NAZFAM SDN BHD. Single self-contained HTML file — no build step, no CDN, no backend.

- **Live:** https://nazfam.vercel.app/quote/
- **Source of truth:** `C:\Users\Lawrence PA\Desktop\NAZFAM\_quotation\quotation-build.html` (owner's PC) — built with `python build.py`, which inlines the logo + signature as base64. The built file is copied here as `index.html`.
- **Data:** customers and saved quotations live in the browser's `localStorage` (per device). Use *Export backup* / *Import backup* on the Customers tab to move data between phone and PC.
- **Print:** press `P` or the *Print / Save PDF* button → A4, matches the Word quotation template (2 pages for the reference job).

Marked `noindex` — not linked from the public site.
