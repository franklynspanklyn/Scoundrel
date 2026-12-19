SCOUNDREL (32-BIT EDITION) — ANDROID INSTALLABLE APP (PWA)
===========================================================

Files included:
- index.html        : Full playable 32-bit game (with tutorial, used cards, and rotation persistence)
- manifest.json     : Android standalone app manifest (full-screen, no browser bar)
- sw.js             : Offline service worker (caches the game for 100% offline play)
- icons/            : 192x192 and 512x512 32-bit pixel-art home-screen icons

How to install on your Android phone (free, takes ~1 minute):
1. Unzip this folder on your computer or phone.
2. Host the folder on any free HTTPS static host, such as:
   - Netlify Drop: https://app.netlify.com/drop (just drag & drop the unzipped folder)
   - GitHub Pages or Cloudflare Pages
   (Android requires HTTPS for offline app installation.)
3. Open your hosted URL in Chrome on Android.
4. Tap the gold "INSTALL APP" button in the top bar of the game
   (or Chrome's 3-dot menu -> "Install app" / "Add to Home screen").

Once installed, Scoundrel appears in your Android app drawer with its own pixel-art icon,
launches full-screen without browser toolbars, and works completely offline.
