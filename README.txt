# 2027 Personal Development Tracker

## What's included
- Mobile-first daily habit tracker and journal
- Curated 2027 Bible reading calendar
- Quarterly goal progress sliders and seven growth-area ratings
- Sunday review and weekly habit totals
- Dashboard, backup export and restore
- PWA manifest, icons and service worker for offline use after first load

## Important: installation and hosting
This is a Progressive Web App package. For Chrome on Android to offer a proper **Install app** / **Add to Home screen** option, the files need to be hosted at an HTTPS address. This package is not already published online, and no app has been installed on your phone.

### Easiest route: publish with GitHub Pages
1. On a computer or mobile browser, sign in to GitHub and create a new public repository, e.g. `2027-growth-tracker`.
2. Upload all five files from this folder to the repository's root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/2027-growth-tracker/`.
6. Open that HTTPS address in Chrome on your Android phone.
7. Tap Chrome's three-dot menu → **Install app** or **Add to Home screen** → confirm.
8. Open the new home-screen icon. After the first successful load, the app shell can work offline.

## Data storage
Progress is stored in local browser storage on the device/browser where you use the app. It is not uploaded or synced. Use Dashboard → Export backup periodically. If browser data is cleared, local progress may be erased. Import a previously exported JSON backup to restore it.

## Notes
- This app is a personal productivity tool, not a Bible translation. The reading plan provides chapter references; use your preferred Bible.
- The yearly progress indicator combines habit completion and entered goal progress; it is a simple motivational estimate, not a clinical or objective assessment.
