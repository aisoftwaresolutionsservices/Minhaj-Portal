# MIC Bursary Counter

Bursar web app: purchases (uniform, books…), fee/purchase payments, 58mm slips,
WhatsApp receipt image, statement of account PDF, fees dashboard. Works offline and syncs.

- `index.html` — the app. Set `API_URL` to the "MIC Bursary" Apps Script web app `/exec` URL.
  While `API_URL` is empty the page runs in **DEMO MODE** (sample data only).
- `sw.js` — offline copy of the app. Raise `CACHE` (mic-bursary-vN) after every change.
- `manifest.json`, `mic-logo.jpg` — install to home screen.
