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

---

## Telemetry

The game emits bounded, anonymous events through `window.insights(name, value)`
when the site tracker is present (it is absent in local dev, where calls are
no-ops). Values are fixed buckets — no answer, name, score or typed text is
ever sent. Names use the `math:` prefix.

| Event | Value grammar | Question it answers |
|---|---|---|
| `math:session_start` | `1`–`4` (chosen difficulty) | How many sessions start, and in which mode? |
| `math:difficulty_set` | `1`–`4` | Which mode do players pick before starting / when they change it? |
| `math:answer` | `correct`, `wrong` | What share of submitted answers are right? |
| `math:round_end` | `solved`, `failed` | How often are all 3 attempts exhausted instead of solved? |
| `math:streak_milestone` | `3_5`, `6_9`, `ge10` | Do players build long streaks, or reset early? |
| `math:complexity_band` | `easy`, `medium`, `hard`, `expert` | Does adaptive difficulty rise for engaged players? |
| `math:round_continue` | `after_fail` | After failing a round, do players continue to the next question? |
| `math:round_abandoned` | `unanswered`, `attempted` | Do players bail before trying, or after struggling? |
| `math:start_blocked` | `no_name` | How often does Start fail validation? |
| `math:answer_invalid` | `nan` | How often is a non-numeric answer submitted? |
| `math:question_failed` | `eval` | Are arithmetic questions ever failing to generate? |
| `math:session_reset` | `manual` | How often is saved progress cleared? |

`math:session_start` fires at most once per page load; `math:round_abandoned`
at most once per round. The timer bar is a CSS animation with no expiry or
on/off control, and difficulty is fixed at start (no in-game level-up), so
neither has an event.

## License

Copyright (C) 2026 Aravinth Shanmugam ([@Aravinth-Earth](https://github.com/Aravinth-Earth))

This program is free software: you can redistribute it and/or modify it under the
terms of the GNU Affero General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along
with this program. If not, see <https://www.gnu.org/licenses/>.

Full text: [LICENSE](LICENSE).
