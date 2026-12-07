# Math

A quiet arithmetic practice game. Own theme, own origin.

**Live:** https://math.332321.xyz · Source: this repository

## What it is

Plain HTML, CSS and JavaScript. No build step, no framework, no runtime
dependencies. The repository is the deployable artifact.

- `index.html` — the game
- `privacy.html` — what it stores
- `script.js`, `styles.css` — the game
- `vendor/`, `webfonts/` — Font Awesome, served from this folder
- `assets/` — shared tokens, base, themes, accessibility, shell, icons

## Run locally

```bash
python3 -m http.server 8100
# http://127.0.0.1:8100/
```

## Deploy

Cloudflare Workers static assets. `wrangler.jsonc` sets the asset directory and
the custom domain, so a merge to `main` deploys through Workers Builds;
`npx wrangler deploy` does the same by hand.
