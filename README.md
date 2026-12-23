# SME Experts app

A mobile-style web app for SME Experts: 36 services, an eligibility checker for government schemes, an AI adviser and a callback request to a human expert. English and Hindi.

## Run it

It is a static site with no build step. Serve the folder and open it:

```bash
python3 -m http.server 8000
```

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: styles, service and scheme data, checker rules, screens |
| `logo.png`, `logo-full.png` | Logo without and with the tagline |
| `scrollcraft.js`, `scrollcraft.css` | Scroll engine from [scroll-craft](https://github.com/nateherkai/scroll-craft), MIT (see `scrollcraft-LICENSE.txt`). Do not edit |

In `index.html`, services are in `SV`, scheme limits in `MAX`, checker questions in `Q` and the matching rules in `judge()`.

## What does not work outside Claude yet

The app was built as a Claude artifact and uses `window.claude` for two things. On any other host:

- **AI adviser**: falls back to simple keyword answers from the service list. It needs a small server endpoint that calls an AI API. Keep the API key on the server, never in `index.html`.
- **Callback requests and the Leads screen**: a request cannot be saved, so the form shows an error with the toll-free number. It needs a backend or database.

Browsing, the eligibility checker, both languages and the call links work anywhere.

## Before going live

- Recheck scheme amounts and eligibility against official sources. They were taken from smeexperts.in in December 2026, with the Startup India turnover limit updated to ₹200 crore.
- Fonts load from Google Fonts.
