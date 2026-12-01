# Amazing Junagadh Studio v1.0

Static PWA for GitHub Pages. No build step, backend or external API.

## Deploy
Commit these files to the repository root. In Settings > Pages choose Deploy from a branch, main, / (root). Open the HTTPS Pages URL. Import your original PLP from Settings on each device. Templates and drafts (including selected photos) are stored locally; they are not included in this repository. Browser storage may be cleared by the OS or user.

## Test locally
Run `python -m http.server 8000` from this folder and open `http://localhost:8000/`. After offline readiness, disconnect and reload. Test PNG and PLP export; verify PLP in PixelLab on your device.

## Updates
Change the CACHE version in sw.js on each release. Commit and push. Open Settings and apply the update when available.

JSZip is bundled from the existing application, with its original license notice retained. Hind Vadodara is loaded from the user-imported PLP.
