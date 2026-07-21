# Routine Tracker — install + APK guide

## Files
- `index.html` — app (Dashboard / Schema / Instellingen)
- `manifest.json`, `sw.js` — makes it installable + offline
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`

## Install on phone now (no APK needed)
1. Host these 5 files on HTTPS. Free options: GitHub Pages, Netlify, Vercel — drag-drop the folder.
2. Open the URL in Chrome (Android) → menu → **Add to Home Screen / Install app**.
3. Works standalone, offline, own icon. Same steps on the wall tablet.

Local file (`file://`) won't work for install — service workers require HTTPS (`localhost` also works if you ever run it from a dev server).

## Turn it into a real .apk
Two paths. Both need the site hosted on HTTPS first (step 1 above).

### A — PWABuilder (zero setup, recommended)
1. Go to https://www.pwabuilder.com
2. Paste your hosted URL → Start
3. Package → Android → download. Gives a signed APK/AAB, no local Android SDK needed.
4. Copy APK to phone, enable "install unknown apps" for your file manager/browser, tap to install.

### B — Bubblewrap CLI (local control, needs Node + Java)
```
npm install -g @bubblewrap/cli
bubblewrap init --manifest=https://yourdomain.com/manifest.json
bubblewrap build
```
First run auto-installs JDK + Android SDK if missing. Output: `app-release-signed.apk`.

Note: a real Play Store listing also needs Digital Asset Links (`assetlinks.json` on your domain) so the APK opens without a Chrome address bar — PWABuilder generates this file for you in step 3.
