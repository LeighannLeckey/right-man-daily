# Right Man Daily (Being the Right Man)

Leighann's men's app. A static site: no build step.

## Files
- `index.html` — the whole app
- `sw.js` — service worker (works offline; page is network-first so updates show right away)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` — home screen app icon
- `_headers`, `netlify.toml` — tell Netlify not to cache `sw.js` or `index.html`

## Deploying
This repo is linked to its own Netlify site. Push to `main` and Netlify publishes it automatically.
Publish directory: `.` (the repo root). Build command: none.

Keep this repo and site separate from Real Love Daily.
