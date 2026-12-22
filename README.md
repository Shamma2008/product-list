# Product Price List (Offline)

Mobile-friendly product catalogue with search, category filters, add/edit/delete, CSV import/export and JSON backup. The original product list is embedded in `index.html`; items without a supplied price remain unpriced rather than guessed.

## Run
Open `index.html` in a modern browser. For reliable service-worker/PWA offline support, serve locally with Python: `python -m http.server 8000`, then visit `http://localhost:8000`. IndexedDB stores edits in the browser on this device.

## Offline and backup
The app shell is cached by the service worker after the first visit over localhost/HTTPS. Product data stays local to this browser/device and is not synced across devices. Use Backup JSON regularly; browser data clearing or device loss may remove records.

## GitHub Pages
GitHub can host the initial app shell, but first visit needs internet. Once cached, the app shell can reopen offline. Product records remain device-local.
