# Mission Tracker — refined Apple-grade edition

A local-first, offline-capable mission tracker built with Vite, React 19, TypeScript, Zustand and Zod. It is designed to feel calm, precise and at home on iPhone, iPad, Mac, Android, Windows and the desktop browser.

## Run it

```powershell
npm install
npm run dev
```

Other scripts:

| Command | What it does |
| --- | --- |
| `npm run build` | Typecheck and create a production build in `dist/` |
| `npm run build:single` | Build and package everything into `release/mission-tracker.html` |
| `npm run preview` | Serve the production build locally (needed for installable PWA / offline service worker) |
| `npm test` | Unit tests (analytics, migration, exports, persistence) |
| `npm run e2e` | Playwright tests (desktop smoke + appearance, missions and mobile layout) |

## Use it without a server

Open **`release/mission-tracker.html`** — one self-contained file with all scripts, styles and icons inlined. Double-click it and it runs offline straight from disk. Your data is saved in that browser's local storage for the file.

For an installable app with offline caching, serve `dist/` over `npm run preview` (or any static host on HTTPS/localhost) and use your browser's Install option.

## What is inside

- **Today** — a live mission hero with deadline countdown, an animated progress ring with a plain-language pace note, six summary tiles, a burn-up chart and daily momentum bars with hover tooltips, a ranked “Today's focus” list you can tick in one tap, and a 12-week consistency heatmap with streaks and best-day stats.
- **Missions** — grid and list layouts (your choice is remembered), instant search, filter segments with live counts, sorting by manual order / progress / title / due date, drag-to-reorder in manual order, inline ticks, checklist steps, archive/restore, and per-mission pacing.
- **Insights** — velocity, projected finish, slippage against the deadline, a completion-by-mission breakdown with daily pace needed, a consistency heatmap, a per-mission data table and a written forecast note.
- **Settings** — editable mission window, visual theme previews (System / Light / Dark), seven accent colors applied everywhere instantly, reduce-motion switch, JSON backup/restore, CSV and Markdown export, print report, optional Chromium file sync, and a reversible progress reset.
- **Command palette** — `⌘/Ctrl+K` to jump between views, search missions, create or edit, switch appearance, export, or print. Arrow keys + Enter work as expected.
- **Keyboard shortcuts** — `1–4` views, `N` new mission, `/` search, `T` theme, `⌘/Ctrl+Z` undo, `⇧⌘Z` / `Ctrl+Y` redo, `Esc` closes dialogs.
- **Design system** — semantic light/dark tokens with AA-friendly muted text, system font stack, glass top bar and floating mobile tab bar, layered soft shadows, tactile micro-interactions, reduced-motion support, safe-area insets and a clean printable report.
- **Data model** — every tick is an explicit object with stable id, label, kind and completion date. The app validates saved and imported data with Zod, supports undo/redo for every change, keeps file sync in Chromium browsers, and ships as a PWA.

## Coming from the original single-file tracker?

1. Open the old `mission-tracker.html`, click **⬇ Backup** and save the JSON.
2. Open this app, go to **Settings → Restore** and choose that file.

The importer accepts both the old exported `{ app: 'final14', v: 2, state }` format and raw `final14_2026_v2` localStorage data. Numbered ticks, page ranges, checklist steps, priorities, theme, dates and the old daily log are all migrated. Already-completed legacy ticks keep their overall progress but are intentionally not re-attributed to a fake date, so your history is not double-counted.

If no saved state is found, the app seeds the original mission set so you can start immediately.

## Project layout

```
src/
  domain/     types, zod schema, analytics, legacy migration, seed, tick reconciliation
  store/      zustand store with undo/redo, versioned local persistence
  components/ shell, four views, charts, stat tiles, editor sheet, palette, toast, icons
  hooks/      effective theme
  lib/        exports, file sync, confetti, date/period helpers
  styles/     design tokens + component layers
scripts/      single-file packaging script
e2e/          Playwright tests
release/      built standalone HTML
```

All data stays on your device unless you explicitly export it or attach a sync file.
