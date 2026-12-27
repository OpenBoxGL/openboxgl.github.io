---
title: Interfaces and data
description: Understand OpenBoxGL interfaces, local state, and environment selection.
---

OpenBoxGL ships one UI over two hosts that share one local library. This page explains what you see, how the pieces fit together, and exactly where your data lives so you can back it up, move it, or diagnose problems.

## One UI, two hosts

| Host | Entry point | What you see | Best for |
| --- | --- | --- | --- |
| Native window | `openbox` or `openbox-native` | A native WebKitGTK window rendering the same three-column workspace: filter sidebar, cover grid or list, detail pane | Default desktop use |
| Web UI | `openbox --web` (Rust server) | The same UI in a browser tab | Development, debugging, REST API, Big Box mode |

Both hosts render the identical `index.html`, `app.js`, and `app.css` served by the loopback server, so there is no second presentation stack to drift. The native host is a small C/Objective-C shim that owns the window chrome and spawns `openbox-server` as a child; it never contains application logic. The Python `web_app.py` path is the `OPENBOX_BACKEND=python` fallback.

### Native host

Starting `openbox` (or `openbox-native`) does three things in order:

1. Acquires a single-instance lock; a second launch focuses the existing window and exits.
2. Spawns `openbox-server --no-browser` (or `python3 web_app.py --no-browser` when `OPENBOX_BACKEND=python`) as a child and waits for it to write `server.port` and `server.token`.
3. Opens a WebKitGTK window at `http://127.0.0.1:PORT/?token=...`, restores the last window geometry, and registers a `window.openboxNative` bridge for native dialogs, external opens, reveal, and window chrome.

On window close the host shuts the server down cleanly. When WebKitGTK is missing, the launcher prints an install hint and falls back to the system-browser app window, so no install bricks.

The bridge surface is `window.openboxNative`, injected by `native_host.c` on Linux, `native_host_win.c` on Windows, and `native_host_mac.m` on macOS:

| Member | Purpose |
| --- | --- |
| `dialog(kind, opts)` | Native file open/save dialogs (C `handle_dialog`) |
| `reveal(path)` | Reveal a data/home-contained path in the file manager (containing folder only; never launches it) |
| `openExternal(target)` | Open an approved external URL in the system handler |
| `windowAction(action)` | Native window chrome actions (minimize, focus, geometry) |
| `onGamepad(callback)` | Gamepad-input hook (no-op stub in the current host) |

### Web UI

Running `openbox --web` starts the Rust loopback server and prints a tokenless URL; open it with `?token=<server.token>` or drive the API with `X-OpenBox-Token`. `python3 web_app.py` is the Python fallback and requires `OPENBOX_BACKEND=python` (or no Rust binary).

The server is loopback-only, so nothing is reachable from the network. The URL carries the per-launch token in the query string; the API also accepts the same value as an `X-OpenBox-Token` header. When the server stops, both files are deleted. The keyboard launcher (`scripts/openbox-launcher.sh`) and `openbox://` deep links read these two files to find and authenticate against the running server. See [Command line and deep links](/reference/cli/) for the full flag and URI reference.

## Where data lives

The default data directory is `~/.local/share/openbox-game-launcher` on Linux, `%LOCALAPPDATA%\openbox-game-launcher` on Windows, and `~/Library/Application Support/openbox-game-launcher` on macOS. Everything OpenBoxGL persists lives there:

| Path (inside the data directory) | Contents |
| --- | --- |
| `library.json` | The library (format 7): the `openbox-library` envelope plus games, profiles, history, settings, playlists, queue, notifications, ui_state |
| `library.json.bak` | Last-known-good copy, rewritten before every commit |
| `.library.json.lock` | Cross-process lock file coordinating concurrent writes |
| `sessions.json` | Active sessions mirrored out of the library for crash recovery (2.0); reconciled at startup and removed when none remain |
| `library.v6.backup.json` | Pre-migration v6 library copy written by `openbox --migrate-library` (or a 2.0/2.1 first start). 3.0 does not restore it; use OpenBox 2.1.0. |
| `migration-report.json`, `migration-in-progress.json`, `migration-acknowledged.json` | The v6→v7 migration record, its in-flight crash marker, and the readiness acknowledgment. |
| `save-vault/` | Save Vault snapshots and `index.json`; excluded from library backups. |
| `rollback-report.json`, `library.v7.kept-<stamp>.json` | Legacy 2.0 rollback artifacts. 3.0 never writes them. |
| `media/manifest.json` | Per-file SHA-256, size, and mtime for media downloads and captures; feeds the integrity check (2.0) |
| `sqlite_readmodel.db`, `dna_index.json` | The search read-model projection and Game DNA index — rebuildable caches |
| `operations.json` | Durable background operations and task lifecycle states |
| `operations_items/` | Per-operation item lists (for example one row per game in a bulk download) |
| `previews/` | Transient Setup Center scan preview documents before commit |
| `server.token`, `server.port` | Per-launch credentials for the running app; deleted on exit |
| `openbox.sock` (Linux and macOS) / named pipe (Windows), `window-geometry`, `native-host-flags` | Native host single-instance endpoint, last window geometry, and tray flags |
| `native-host-recent` | Private recent-game list, one `name<TAB>game id` line per entry, written at boot and after sessions so the Linux, Windows, and macOS tray menus can launch the eight most recent games |
| `save-backups/` | Versioned per-game save backups with retention limits; each archive carries its own `manifest.json` (size, mode, mtime, and SHA-256 per file), not a separate manifest file elsewhere |
| `backups/` | Library backup archives (`OpenBoxBackup-*.zip`) |
| `media/` | Downloaded artwork, screenshots, video, and metadata media, grouped by source (`media/memories/` holds imported Memories gallery items, `media/clips/` holds Record That captures) |
| `exports/` | Library export files (JSON/CSV); the newest 10 are kept (v1.8.0+) |
| `themes/` | Stock themes plus locally imported CSS themes |
| `plugins/` | Installed local plugin packages |
| `metadata/` | The synced LaunchBox Games Database file |
| `cache/` | Rebuildable working files: archive extraction, RetroAchievements lookups, the Launch Audit report (`launch_audit.json`), its rolling history (`launch_audit.jsonl`, rotated at 5 MiB), generated media, and the Steam cache. Safe to delete — OpenBoxGL rebuilds it, though deleting the audit discards the grid readiness badges until the next check. `POST /api/v2/media/cache/cleanup` removes generated media cache files older than a requested number of days (1-3650, default 30) without touching user media |
| `media-queue.json` | Durable media download queue: owner-only JSON with at most 5,000 items, written atomically under `.media-queue.json.lock` |
| `highscores/`, `bezels/` | MAME high-score exports and bezel downloads |

The library file itself is schema-versioned JSON with stable game IDs derived from game identity, never from list position. That is why playtime, queue entries, and save links survive reordering or deleting other entries.

When catalog synchronization is enabled, its immutable events live under `<cloud_folder>/openbox-library-v3/` in the mounted folder you selected; they are separate from local `library.json` and never copy launch paths, commands, credentials, statistics, saves, or media.

### Changing the data directory

Set `OPENBOX_DATA_DIR` in the process environment before starting OpenBoxGL:

```bash
OPENBOX_DATA_DIR=/mnt/library openbox
```

<Callout type="caution" title="Moving an existing library">

Migrate by moving the **whole data directory**, including `library.json`, and pointing the variable at the new location. The sidecar (`.bak`, `.lock`), `media/`, `backups/`, `save-backups/`, `themes/`, `plugins/`, `metadata/`, and `cache/` should move with it because OpenBoxGL expects them all under the data directory. If you copy only `library.json`, media and saves will appear missing and backups will start fresh.

</Callout>

Two details matter:

- The variable is read at startup, before `.env` bootstrap. Putting it inside a discovered `.env` file is too late for this choice; export it in the shell, a desktop entry, or a systemd unit instead.
- If the directory does not exist, it is created on first write. Migrate an existing library by moving the whole data directory, including `library.json`, and pointing the variable at the new location; the sidecar, media, and backups should move with it.

### Legacy data

When `OPENBOX_DATA_DIR` is not set and no `library.json` exists yet, OpenBoxGL looks for the legacy path `~/.local/share/launchbox-linux/library.json` and copies it into the new data directory, so an earlier test install keeps its library.

## Configuring credentials

Credentials and tokens come from saved credential files, the process environment and discovered `.env` files, or persisted application settings (Settings dialog), and the precedence is per provider rather than one global order. For RetroAchievements and EmuMovies a complete saved file (`retroachievements.json`, `emumovies.json`) beats the environment whole, with no field-by-field mixing; Steam is the exception, where a saved value wins per field and the environment fills the gaps. IGDB, ScreenScraper, and SteamGridDB read the environment only, and Gameyfin reads settings only. See [Accounts and media](/integrations/accounts-and-media/#shared-rules) for the per-provider rules. The `.env` search order is an explicit `OPENBOX_ENV_FILE` path if set, the data directory and its parent, your home directory (`~/.env`), and `~/.config/openbox-game-launcher/.env`. The current working directory is not searched. Values already in the environment are never overridden by `.env`.

Supported variables are documented in `.env.example` and [Configuration](/reference/configuration/); they cover RetroAchievements (`RETROACHIEVEMENTS_USERNAME`, `RETROACHIEVEMENTS_API_KEY`), EmuMovies, IGDB, SteamGridDB, ScreenScraper (including its developer credentials), and `GITHUB_TOKEN` for release-API rate limits. Optional service keys can also be stored locally as `integration_tokens` and are returned only masked. Keep these files private; the API and the diagnostic log redact the values, but a `.env` file itself is plaintext.

## Security model

- The server binds to loopback and requires the session token on every request. Prefer the `X-OpenBox-Token` header for API calls you write; a `token` query parameter can leak into browser history and server logs.
- Tokens, passwords, API keys, and authorization headers are redacted in the diagnostic log.
- Webhooks reject plain HTTP targets by default; `OPENBOX_ALLOW_HTTP_WEBHOOKS=1` enables them for trusted local tests only.
- No OpenBox account exists and no library data leaves your machine except what an integration you explicitly trigger sends. Statistics and catalog synchronization use only the mounted folder you choose; catalog sync is opt-in and keeps launch paths, commands, credentials, statistics, saves, and media local.

## Backups and recovery

The state store writes atomically: it writes the backup copy from the temp file first, then swaps the primary into place, so a crash cannot pair a fresh primary with a stale backup. If the primary file ever fails to decode, OpenBoxGL preserves the original, raises a clear error, and recovery must be explicit. Restore paths and archive members are validated, symlink parents are rejected, and a pre-restore safety copy is created automatically.

Make a backup before major changes: Settings has a backup manager, and `openbox --backup [--items ...]` creates an archive from the command line. See [Data and recovery](/reference/data-and-recovery/) and [Library backups](/reference/library-backups/).

## Troubleshooting orientation

- App starts but no browser: run from a terminal and open the printed URL, or pass `--no-browser` and drive the API yourself.
- App starts but the library looks empty: check `OPENBOX_DATA_DIR`; the server is reading a different directory than the one you edited.
- Launch fails: the detail pane names the missing piece (executable permission, launch command, platform profile, or path). Check the diagnostic log for the backend's view.

Related: [Configuration](/reference/configuration/), [Data and recovery](/reference/data-and-recovery/), [REST API](/reference/api/), [Troubleshooting](/guides/troubleshooting/).
