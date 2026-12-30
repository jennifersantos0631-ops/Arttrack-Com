# ArtTrack — Commission Tracker

Upload all files in this folder to the **root** of the `Arttrack-Com` GitHub repository.

## Files
- `index.html` — complete app
- `manifest.json` — PWA/app metadata
- `sw.js` — basic offline cache
- `icon-192.png`, `icon-512.png` — app icons

## Enable GitHub Pages
Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

The app stores commission details in localStorage and artwork images in IndexedDB on the device/browser. Use Export regularly to save a backup.

## Android wrapper note
For a packaged Android app, set the start URL to the published GitHub Pages URL, enable JavaScript and DOM storage, allow file chooser/image upload, and use a full-screen/standalone wrapper. CSS touch scrolling is enabled, but the wrapper's WebView settings also affect installed-app scrolling. Test the installed APK before replacing an existing app.
