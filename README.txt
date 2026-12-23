RECOMP LOG — iPHONE HOME SCREEN VERSION

This folder is a static Progressive Web App (PWA). To install on iPhone:
1. Host all files in this folder together on an HTTPS website (for example, a GitHub Pages repository). HTTPS is required for the offline service worker.
2. Open the site in Safari on the iPhone.
3. Tap Share > Add to Home Screen > Add.
4. Open Recomp Log from the new Home Screen icon at least once while connected; afterward the app shell can work offline.
5. Body > Backup & restore > Export JSON backup regularly. Save backup to Files or iCloud Drive.

No account is required. Logs are stored in localStorage on the current website / app origin only, not a remote server. Do not clear Safari website data or remove the app without making a backup. On iOS, Home Screen app and Safari storage can be isolated. Import a backup when switching origins or installation contexts.

ALTERNATIVE: Use the separate standalone HTML file, without hosting. It may open via Safari/Files but iOS file preview may not execute JavaScript or preserve localStorage reliably. Home Screen PWA is preferred.

This application has no nutritional or medical personalization. Food numbers are approximate, recipe-dependent estimates. Default goals (2300 kcal/150 g protein etc.) are placeholders, not personalized advice.
