# Juicy Slice

A touch-friendly fruit slicing game. Swipe across the fruit to slice it, chain three or more in one swipe for a combo, and stay away from the bombs. Ice fruit slows time, and gold fruit is worth +10. Drop three fruits and the game is over.

It's a plain static site (HTML, a service worker and a web app manifest) with no build step. You can install it to a phone or desktop home screen and play it offline.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole game (canvas graphics, Web Audio sound and music) |
| `manifest.webmanifest` | App name, colours and icons used when installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/`, `favicon.ico` | App icon in every size, including maskable icons for Android |
| `vercel.json` | Headers so the service worker and manifest are served correctly |

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:3000 (or :8000). The service worker only runs on `localhost` or HTTPS.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
3. Click **Deploy**. Every push to `main` then redeploys automatically.

Or from the command line: `npx vercel --prod`.

## Install the app

- **Android / Chrome / Edge:** tap **Install app** on the start screen, or use the browser menu's **Install app** option.
- **iPhone / iPad (Safari):** tap **Share**, then **Add to Home Screen**.

## Updating

The game page is fetched network-first, so changes to `index.html` reach players on their next online visit. If you change icons or other static files, bump `VERSION` in `sw.js` so the old cache is replaced.
