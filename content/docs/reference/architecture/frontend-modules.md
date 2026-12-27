---
title: Frontend modules
description: Inventory of the 61 static/ JS modules, entry wiring, and the search worker contract.
---

The web UI ships as `index.html` plus 61 ES modules in `static/` (59 domain modules plus `app.js` and `worker.search.js`), served from `/static/*` with cache headers. `app.js` is the entry point; most main-thread modules import shared state and helpers from `state.js` / `util.js`, with deliberate exceptions that import neither (the pure helpers `pure.js`, `machines.js`, `pointer_nav.js`, `emulators.js`, and `continue_shelf.js`, plus `util.js` itself and the search worker).

## Module inventory

| Module | Responsibility |
| --- | --- |
| `activity.js` | Activity Center (durable operations, jobs, SSE progress) |
| `app.js` | Entry/boot: wires all domain modules into the shell |
| `arcaderoom.js` | Controller-friendly Arcade Room and kiosk canvas surface |
| `battery.js` | Big Box battery indicator (browser API first, then the `GET /api/v2/native/battery` route, which reads sysfs, `pmset`, or `GetSystemPowerStatus`) |
| `bigbox.js` | Big Box kiosk UI (stage/hybrid/coverflow, gamepad and pointer input, screensaver) |
| `clips.js` | Record That clip gallery and reel actions |
| `compat.js` | Compatibility report dialog (`GET /api/v2/compat/report`) (2.0) |
| `constellation.js` | Library relationship graph |
| `continue_shelf.js` | Continue shelf selector, pins, and bookmarks for desktop and Big Box (3.2) |
| `defs.js` | Settings > Emulators: check, install, and roll back the signed definition pack |
| `details.js` | Popped-out game details window: URL detection, geometry memory, and opening |
| `dialogs.js` | Dialog manager (focus trap, Escape to close) |
| `dna.js` | Game DNA smart-search toggle, results panel, and why-chips |
| `emulators.js` | Shared emulator-settings form helpers |
| `events.js` | The tab's single server-sent event stream (`/api/v2/events`) with backoff retry |
| `gamepad.js` | Unified gamepad rAF poll loop shared by every controller surface |
| `health.js` | Library health score card, breakdown dialog, and fix queue |
| `help.js` | Help & shortcuts dialog with start, glossary, and shortcut tabs |
| `household.js` | Household members, challenges, shares, and leaderboard UI |
| `i18n.js` | Internationalization (`t(key, params)`, `data-i18n` attributes, locale loading) |
| `imports.js` | Import dialogs (storefronts, ROM folders, arcade DATs, wizards) |
| `insights.js` | Play Insights dashboard (heatmap, streaks, rankings; lazy-loaded) |
| `library.js` | Library grid rendering, cover grouping, search worker client |
| `library_storage.js` | Move library preview/apply and integrity-report UI (`/api/v2/library/*`) (2.0) |
| `mastery.js` | Mastery completion dashboard |
| `media.js` | Media audit, gallery, bulk downloads, and media queue |
| `metadata.js` | Artwork & details dialog and batch auto-match |
| `migrate.js` | First-launch migration readiness gate (`/api/v2/setup/migration/*`) (2.0) |
| `model3d.js` | CSS-only 3D cover models (box, jewel, cassette) and rotation |
| `moments.js` | Moments capture, timeline, and resume-from-moment UI |
| `mood.js` | Adaptive cover theming |
| `navigation.js` | Keyboard and gamepad navigation for grid and list views |
| `netplay.js` | RetroArch netplay lobby browser |
| `osk.js` | Big Box on-screen keyboard |
| `palette.js` | Ctrl/Cmd-K command palette and shortcut help |
| `party.js` | Game Night queue, wheel, and round controls |
| `picker.js` | "What should I play?" recommendation picker |
| `plugin_form.js` | JSON-Schema subset renderer for plugin settings forms |
| `pointer_nav.js` | Pointer, wheel, trackball, and spinner navigation for Big Box |
| `pure.js` | DOM-free helpers exercised directly by `node --test` |
| `reader.js` | Document/manual reader |
| `recap.js` | Session recap card and post-session actions |
| `router.js` | Hash router for library view state (ADR 0021) |
| `sessions.js` | Sessions, play-history, and save-management UI |
| `settings.js` | Settings UI |
| `setup.js` | Library Setup Center workflow (preview/commit imports) |
| `sfx.js` | Theme sidecar music and navigation sounds |
| `state.js` | `AppState`, `api` client, session token, search index (`filteredGames`, trigram helpers) |
| `storefront.js` | Storefront manager (Gameyfin install/download, owned-vs-installed) |
| `timeline.js` | History timeline view |
| `timemachine.js` | Journal timeline, as-of view, and revert preview UI |
| `util.js` | Shared helpers (`$`, `escapeHtml`, controller map, trigram utilities) |
| `deals.js` | Deal Radar watchlist, manual entries, price history, and watch toggles (3.0) |
| `itinerary.js` | Backlog Itinerary plan, replan, estimate, and status views (3.0) |
| `machines.js` | Shared job/session state literals mirroring the Rust state-machine table (3.0) |
| `playerlog.js` | Player's Log, Time Capsules, and Milestone Cards (3.0) |
| `savevault.js` | Save Vault snapshot list, diff, restore, and delete (3.0) |
| `trail.js` | Achievement Trail velocity, ETA, next-up, and refresh views (3.0) |
| `whatsnew.js` | What's New panel and local tips |
| `worker.search.js` | Off-main-thread trigram search worker (see contract below) |
| `wrapped.js` | Printable Year in Games report |

## Search worker contract (`worker.search.js`)

Trigram expansion runs off the main thread with identical logic to the main-thread index (`util.js` / `state.js` `indexTerms`) so results match either path.

- Worker script: `static/worker.search.js`, spawned by `library.js` via `new Worker('./static/worker.search.js')`.
- Request: `postMessage {id, type, ...}` where `type` is `search` (`{query, games}`), `expand` (trigram expansion), `warm`, or `facets` (facet counts from `{platforms, platform_categories, generation}`; the platform list is cached in the worker and only resent when it changes).
- Response: `postMessage {id, type: 'search', results, count}` (or `{id, type: 'expand', trigrams}`, `{id, type: 'warm', ok: true}`, `{id, type: 'facets', generation, counts}`); unknown types and exceptions return `{id, error}`.
- Fallback: when `Worker` is unavailable, `library.js` uses the main-thread `filteredGames()` / index path directly — same results, main-thread cost.
