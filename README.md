# IV Medications Atlas
Cross-platform, offline-first personal PDF index for Elsevier IV Medications 2027. Import your own PDF; the app reads its embedded drug bookmarks and renders the requested page locally. Supports the original 2027 electronic book and the Smart Index edition. No PDF or medical text is included or uploaded.

## Deploy on GitHub Pages
In repository **Settings → Pages → Build and deployment**, choose **GitHub Actions**. Run the Deploy IV Atlas workflow manually if necessary. Open the generated Pages URL. Import the PDF once on each device. On Android/desktop use the browser installation option; on iOS use Safari → Share → Add to Home Screen. Wait until Offline ready before disconnecting. PDF and favorites are stored on each device; browser storage may be cleared by the OS.

## Develop
`npm install`, then `npm run build`. Generate PNG icons from dist/icon.svg if testing independently, and serve dist via HTTPS or localhost (required for service worker). Do not upload the copyrighted PDF.
