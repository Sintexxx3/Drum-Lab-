# DRUMLIB // Garage Edition v3 (PWA)

This version is installable as a Progressive Web App and supports offline launches after the first successful online load.

## Important: install requires HTTPS
A PWA service worker will NOT work if you simply open index.html as a file. Publish this folder to a free HTTPS static host such as GitHub Pages, then visit that HTTPS address on your phone.

## Free GitHub Pages setup
1. Sign in to GitHub and create a new public repository, e.g. `drumlib`.
2. Upload ALL files from this folder to the repository root:
   - index.html
   - manifest.webmanifest
   - sw.js
   - icon-192.png
   - icon-512.png
3. In the repository, open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS address it gives you on your phone.
6. Android Chrome: use the Install app prompt or browser menu -> Install app / Add to Home screen.
   iPhone Safari: Share -> Add to Home Screen.

## Storage note
The PWA keeps its library locally in each browser/device. Installing it does NOT synchronise the phone with the PC. The app requests persistent browser storage where supported, but browser data can still be removed by the user or operating system. Keep backups. Imported audio stays in IndexedDB on that device.
