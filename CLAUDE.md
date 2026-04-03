# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page PWA (Progressive Web App) habit and task tracker called **Ritual**, designed to be installed on iPhone via Safari's "Add to Home Screen". There is no build step, no framework, no package manager — everything is vanilla HTML/CSS/JS in four files.

## Running locally

```bash
python -m http.server 8080
# then open http://localhost:8080
```

The service worker (`sw.js`) only activates over HTTPS or localhost, so local dev works fine. Opening `index.html` directly as a `file://` URL will break the SW and manifest.

## Deploying

Push to the `main` branch of `owazir3-gif/ritual` on GitHub. GitHub Pages serves it automatically at:
`https://owazir3-gif.github.io/ritual/`

```bash
git add -A && git commit -m "..." && git push
```

## Architecture

All app logic lives in `index.html` as a single `<script>` block. There are no modules or imports.

**State** — one plain object `S` holds everything. Mutations go through `set(key, value)` which persists to `localStorage` and calls `render()`. Keys prefixed `rt8_*`.

**Rendering** — fully imperative, no virtual DOM. `render()` does `root.innerHTML = ''` then rebuilds the entire DOM using the `el(tag, props, children)` helper. `props` supports `class`, `style`, and any `on*` event listeners.

**Storage schema** (all `localStorage`, JSON-serialised):
- `rt8_tasks` — `{ [dateStr]: [{id, text, done}] }` — tasks keyed by ISO date
- `rt8_habits` — `[{id, name, color}]`
- `rt8_hchecks` — `{ [habitId]: { [dateStr]: true } }` — habit completions keyed by date
- `rt8_ideas` — `[{id, text, date}]`
- `rt8_stats` — `{ [dateStr]: {total, done} }` — daily task completion snapshot

**Tabs** — `S.tab` is one of `'today'`, `'week'`, `'journal'`. Each tab renders its own section inside the single `render()` call.

**PWA** — `manifest.json` + `sw.js` handle installability and offline caching. The apple-touch-icon is generated at runtime via `<canvas>` and set as a `data:` URL (blob URLs don't work on iOS Safari). The SW caches all four files on install.

## iOS-specific constraints

- Input `font-size` must stay at `16px` or larger — smaller sizes trigger auto-zoom on iOS Safari.
- Service worker registration must point to a real file path (`sw.js`), never a `blob:` URL.
- The install banner checks `window.navigator.standalone` and `display-mode: standalone` to hide itself once the app is installed.
- Safe area insets (`env(safe-area-inset-*)`) are applied on `#app` to handle the notch and home indicator.
