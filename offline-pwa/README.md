# Long Lab v9.3.23 Offline Web App (experimental)

This is a separate Progressive Web App package based on the approved v9.3.22e standalone. It does not modify the standalone release or the currently published homepage.

## Install and prepare offline

Serve this folder over HTTPS (or `http://localhost` for local testing), open `index.html` while online, and wait until the header says **Offline ready**. Then add it to the Home Screen in iPad Safari, install it from Android Chrome, or install it in a supported desktop browser. Open it once online before relying on a cold launch offline.

The calculator bundle itself is self-contained. Its localStorage journey workspace and JSON import/export remain application data; the service worker only caches versioned app-shell resources and never clears browser storage. Updates are activated by the browser's normal service-worker lifecycle. The new shell is cached before an update can activate, and old app-shell caches for this PWA are pruned only after activation.

Offline use cannot provide fresh news. The calculator's simulation and local journey functions do not require a network connection.

## Files

- `index.html`: PWA app shell copied from v9.3.22e with PWA metadata and the offline-readiness indicator.
- `Long_Lab_v9.3.22e_Alternating_Row_Shading.html`: unchanged, independently usable source standalone.
- `manifest.webmanifest`, `service-worker.js`, and `icons/`: install and offline support.

This remains an experimental package. iPad Safari and Android-device installation require device-level verification before claiming compatibility.
