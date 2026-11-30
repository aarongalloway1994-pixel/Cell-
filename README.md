# Cell Training: Lean Gains v2 (PWA)

Static offline-capable app. No build step and no dependencies.

## Deploy with GitHub and Netlify
1. Create a GitHub repository and upload every file at the top level (index.html must not sit inside a subfolder).
2. In Netlify choose Add new site > Import an existing project > GitHub and pick the repository.
3. Leave the build command empty. Publish directory is `.` (netlify.toml sets it). Click Deploy.
4. Open the Netlify URL on your iPhone while online.

## Install on iPhone
1. Open the URL in Safari (or Chrome/Edge on iOS 16.4 or later).
2. Tap Share, then Add to Home Screen. Keep Open as Web App on, then tap Add.
3. Open the new icon once while online and wait a few seconds so everything caches.
4. From then on it opens from the icon with no Safari and no internet.

## Updating
Edit data.js, commit, and Netlify redeploys. Change `CACHE = 'cell-training-v2'` in sw.js to v3, v4 and so on so phones fetch the new files. Open the app online once, close it fully and reopen it. If you already installed an earlier version, the new cache name replaces the old one.

## Data
Logs and media are saved on the device. Deleting the icon or clearing website data removes them. Use Export on the Overview page regularly. Logs are stored by week and day, so an updated programme keeps old entries only where the exercise order is unchanged.
