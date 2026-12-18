# PennyPilot — Updated Copy

This is an updated, separate copy of PennyPilot. It has a refreshed compass logo, a midnight-indigo dark theme with high-contrast native dropdowns, a corrected transaction search field, whole-rupee recurring estimates, generated recurring expense rows, and calendar-month navigation with previous-month budget copying. It remains a local-first finance tracker for Indian users. There is no account provider, bank connection, UPI connection, cloud database, analytics, or automatic sync. The app's JavaScript, CSS, icon, manifest, and service worker are local project files; no fonts or scripts load from a CDN.

## Run and install

1. Open a terminal in this folder and start a static web server, for example:

   ```powershell
   python -m http.server 4174
   ```

2. Visit `http://localhost:4174` in a modern browser. Port 4174 keeps this preview separate from an older PennyPilot running on another localhost port. A localhost URL is needed for IndexedDB, Web Crypto, and service workers; opening `index.html` directly as a `file://` URL will not enable all features.
3. Create a profile and password. To install, use the browser's install app icon or menu after the page has loaded once. The service worker caches the app shell so the interface can open offline after the first successful load.

To stop the server, focus the terminal and press Ctrl+C.

## Data and privacy

All user records are stored in this copy's separate IndexedDB database (`pennypilot-local-updated`) in the browser, separated by local profile ID. It does not read or modify records in the original PennyPilot database. To move records over, export a JSON backup from the original app, create a local profile in this copy, then import and preview that backup from Settings. The active profile ID for the current browser tab is held in session storage; localStorage is not used for personal records or passwords. Passwords are never stored in plain text: the browser derives a PBKDF2-SHA-256 verifier using a unique random salt. This login is a convenience lock, not server-grade authentication. The records are **not encrypted**; someone with access to this browser or its developer tools may read them. There is no email reset or cross-device sync. If you forget the password, delete that profile and its data from the login screen, then start over from a backup if you have one.

Browser site data may be cleared by you or the browser, which can remove all local records. Download a JSON backup regularly and keep it somewhere safe. CSV export contains transactions only. Imported JSON is validated and previewed before you choose to merge it or replace the current profile records. Replace is destructive and cannot be undone without a backup.

IndexedDB is the durable record store. The service worker caches only static app files, in a separate Cache Storage namespace. There is no network call in the app code other than the browser's normal requests for these same-origin static files while loading/caching the application shell.

## Main files

- `index.html` — the page shell, manifest link, and app entry point.
- `app.js` — login/profile flow, screens, validation, finance calculations, charts, CSV/JSON export, and restore flow.
- `db.js` — the single IndexedDB data-access layer and profile data cleanup.
- `styles.css` — responsive layout, accessible focus states, and light/dark themes.
- `sw.js` — caches the app shell for offline startup. It never receives financial records.
- `manifest.webmanifest` and `icon.svg` — install metadata and the locally bundled app icon.

## Demo for a college guide

Use fictional values only. Create a profile with a demo name, add salary and a few expenses, then show the calendar-month dashboard, category breakdown and budget progress. Add a daily chai need for ₹30: its monthly estimate is ₹900 (₹30 × 30 days) and its annual estimate is ₹10,950 (₹30 × 365 days). Select **Add to monthly budget**. The app generates a clearly marked ₹900 monthly expense row that appears with transactions in the dashboard and transaction list. Choose **Daily calendar** to show dated ₹30 occurrences through today in the current month; completed months show the calendar's occurrences. These generated rows are calculated from the need rule and do not duplicate or alter user-entered transaction records. Set a budget for one month, select the following month and use **Copy previous month budgets here**; existing limits are kept. Open Settings to compare the midnight-indigo dark theme with the light theme and change the report-year grouping. Export a JSON backup, then use the restore preview to merge or replace it. Create a second profile to demonstrate that its records are separate. Finally reload once while online, turn off the network, and reopen the installed app to show the cached shell. Do not use real banking credentials or real sensitive records in a classroom demonstration.

PennyPilot is a record-keeping tool only. It does not provide tax, investment, loan, or financial advice.
