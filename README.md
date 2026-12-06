# La fuga di Dario

Sliding-block puzzle (Klotski) made for Dario's 50th birthday. Installable PWA, works offline.

Live: https://dario50.giuz.io

- `index.html` — the game (12 levels, solver-verified minimum moves)
- `sw.js` — offline cache; bump `CACHE` version on every change
- `manifest.webmanifest`, `icons/`, `fonts/` — app install assets

Static site, no build step. Netlify publishes the repo root.
