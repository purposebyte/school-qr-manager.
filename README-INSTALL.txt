# School QR Manager PWA package

## Files to upload to the GitHub Pages repository root
- `index.html` — Gate Scanner
- `teacher.html` — Teacher Portal
- `manifest.webmanifest` — installable app metadata
- `sw.js` — app-shell service worker
- `icons/` — app icons

Keep the `icons` folder. Upload the files and folder into the same repository root as your existing pages.

## GitHub Pages URLs
- Gate Scanner: `https://purposebyte.github.io/school-qr-manager/`
- Teacher Portal: `https://purposebyte.github.io/school-qr-manager/teacher.html`

## Install on Android
1. Open the Gate Scanner URL in Chrome while online.
2. Sign in once and allow the page to finish loading.
3. Open Chrome's menu (three dots).
4. Choose **Install app** or **Add to Home screen** if offered.
5. The installed app opens in a standalone window. The Teacher Portal is also available at the `/teacher.html` URL.

## Important offline limitation
This PWA caches the two page interfaces, manifest, icons, and external JavaScript libraries after they have loaded successfully. It can reopen the cached interface without a connection, but Firebase Authentication and Cloud Firestore operations still require internet. Camera access also requires a secure HTTPS page. This package does not yet turn Firebase into a fully offline local database or provide automatic offline transaction synchronization.

Use fictional student records and photos while testing. Before real school use, the school must review access rules, privacy, data retention, and account verification.
