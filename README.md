# Adaptive TDEE PWA

This package wraps the supplied Adaptive TDEE calculator as an installable, offline-capable Progressive Web App.

## Host it
Upload the *contents* of this folder to the same directory on any HTTPS static host. Keep the folder structure intact. The app must be served over HTTPS (or localhost); opening `index.html` directly as a `file://` URL will not enable PWA installation or service-worker offline caching.

## Install on Android with Firefox
1. Open the hosted HTTPS URL in Firefox for Android.
2. Open the Firefox menu (⋮).
3. Choose **Install** or **Add to Home screen** (wording varies by Firefox version).
4. Launch **Adaptive TDEE** from the Android home screen.

## Offline and data
The service worker caches the app shell so it can launch offline after the first successful online visit. Calculator entries remain in the browser's local storage on that device and are not uploaded. Use the calculator's Backup function before clearing browser/site data or uninstalling/resetting browser storage.

## Updating
When changing the app files, increment `CACHE_NAME` in `sw.js` (for example, `adaptive-tdee-shell-v2`) so installed clients fetch the new app shell.
