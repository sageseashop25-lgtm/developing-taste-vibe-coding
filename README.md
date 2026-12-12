# Developing Taste in Vibe Coding

An interactive 20-slide workshop deck by KD, teaching beginners that AI amplifies taste rather than creating it.

## Run locally

```bash
python3 -m http.server 8765
```

Open `http://localhost:8765`. Navigate with ← / → or click the dots. Press `C` for the contents grid.

## Deploy

This is a static site — no build step. For Cloudflare Pages:

- **Build command:** leave empty
- **Output directory:** `.`
- **Root directory:** `kd-vibe-coding` (if deploying from a monorepo)

Or drag the folder directly into Cloudflare Pages. Deep links like `#p12` work via `_redirects`.

## Structure

- `index.html` — all 20 slides
- `css/styles.css` — design system (Dusty Lavender `#C9A0DC`, Light Academia × Japandi × Bento)
- `css/components.css` — interactive widgets
- `js/deck.js` — navigation, quizzes, mood board, fit-to-viewport engine
- `assets/brand/` — KD wordmark (recolored to lavender, geometry untouched)
- `assets/images/` — good/bad UX comparison screenshots
- `assets/fonts/` — self-hosted Instrument Serif / Sans, Geist Mono
