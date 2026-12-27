---
title: Command line and deep links
description: Launch OpenBox from a terminal, script backups, and drive the app with openbox:// deep links.
sidebar: false
---

# Command line and deep links

OpenBox is a local app, so the command line is a first-class surface. The shipped launchers (`openbox`, `openbox-native`, `openbox.cmd`, `openbox.ps1`) start the Rust `openbox-server` and the native window. This page covers the flags the current release accepts and the `openbox://` URI scheme. Since 3.1 the window and backup flags below are implemented by the Rust server itself, not just the Python fallback.

## Entry points

| Command | What it starts |
| --- | --- |
| `openbox` | The native window (default) |
| `openbox-native` | The native window (the same host) |
| `openbox --web` | The Rust server without a native window; prints a tokenless loopback URL and opens the UI in a browser app window unless `--no-browser` follows |
| `openbox-server` | The Rust server directly (headless) |

The native window renders the same UI as the web fallback; both serve `index.html` over the loopback server. The launchers resolve `openbox-server` first (`OPENBOX_SERVER_BIN`, bundle/share, `target/release`, then `PATH`) and fall back to `python3 web_app.py` only when `OPENBOX_BACKEND=python` is set or no Rust binary exists.

On macOS, `openbox` is the launcher inside `OpenBox.app`, which `install-macos.sh` links into `~/.local/bin`. The native window is WKWebView, and `openbox --web` serves the same UI without a window.

## Flags

Flags marked **server** are implemented by `openbox-server`. Reach them with `openbox --web <flag>` (`--web` must be the first argument; the launcher strips it and forwards the rest) or by invoking `openbox-server <flag>` directly. Plain `openbox <flag>` does not reach the server for most flags: the launcher special-cases only the library maintenance commands (`--check-library`, `--repair-library`, `--migrate-library`, `--rollback-library`) and `--web`, and everything else goes to the native host, which handles `--play`, `--uri`, and bare `openbox://` arguments but does not parse server flags such as `--backup`, `--launcher`, or `--game-mode`. Flags marked **launcher** are handled by `openbox.sh` / the native host.

| Flag | Behavior |
| --- | --- |
| `-h`, `--help` | **server**: print usage and exit. `openbox --help` is forwarded to the native host and does not print OpenBox usage; use `openbox --web --help` or `openbox-server --help`. |
| `--web` | **launcher**: start the server without a native window. Must be the first argument. The server prints `http://127.0.0.1:<port>/` (no token) and, unless `--no-browser` is also given, opens the UI itself in a browser app window (a regular tab with `--no-app-window`). To open the printed URL yourself, add `?token=<server.token>` or send `X-OpenBox-Token`. |
| `--no-browser` | **server**: suppress browser auto-launch. Without it, `openbox --web` and a bare `openbox-server` both open the UI in a browser window after binding. The native host passes this flag to the server it spawns, so the native window is unaffected. |
| `--game-mode` | **server**: Steam Game Mode / gamescope guest mode; use `openbox --web --game-mode` or `openbox-server --game-mode`. Linux only: on Windows and macOS the server exits with status 2 and prints `Game Mode needs gamescope and is only available on Linux.` Plain `openbox --game-mode` never reaches the server; the native window detects gamescope from the environment instead, so on a Steam Deck no flag is needed. |
| `--play <id>` | **server**: launch a game by stable `game_id` or numeric library id. Without an id, prints usage and exits with status 2. |
| `--uri <openbox://...>` | **server**: dispatch a deep link against a running instance (or start one) and exit. A bare `openbox://...` positional argument is also accepted. |
| `--launcher` | **server**: run the keyboard quick launcher; use `openbox --web --launcher` or `openbox-server --launcher`. It shells out to the shipped `scripts/openbox-launcher.sh`, which still queries the retired unversioned paths (`/api/launcher/menu`, `/api/launch`), so the picker can come up empty against a current server; use the versioned routes directly until the helper is updated. |
| `--backup [--items a,b] [--keep <n>]` | **server**: create a backup archive and print its path; use `openbox --web --backup ...` or `openbox-server --backup ...`. `--items` takes a comma-separated list of `library`, `settings`, `media`, `plugins`, `themes`, and `extension_data`; unknown names are ignored, and the default is `library,settings`. `--keep <n>` rotates after creation, keeping the newest `n` archives; omitted, `0`, or unparsable means no rotation. |
| `--restore-backup <archive>` | **server**: restore a backup archive. The CLI accepts any readable archive path; the API/UI restore additionally restricts the path to the data directory or `backups/`. |
| `--check-library` | **server**: run the library integrity report and exit without starting a window. Exit 0 healthy (including no `library.json` yet), 1 warnings, 2 errors (for example a corrupt or future-schema primary). It never exits 3; exit 3 is the refusal code for `--repair-library` and `--migrate-library`, and exit 4 is a usage error such as passing two library commands at once. This flag is one of the library maintenance commands the plain `openbox` launcher forwards, so no `--web` is needed. |
| `--repair-library [--refresh-backup]` | **server**: rebuild the media manifest and prune expired trash, then exit. No confirmation prompt. Refuses with exit 3 while the server runs or the library is schema 6 or older. Also removes the derived `sqlite_readmodel.db` files. |
| `--migrate-library` | **server**: upgrade a schema 6 library to schema 7 and exit. Refuses while the server runs. Writes `library.v6.backup.json`, `migration-in-progress.json`, and `migration-report.json`. Schemas 1-5 must be opened once on OpenBox 2.1 first. |
| `--rollback-library` | **Removed in 3.0.** Prints `openbox --rollback-library was removed in 3.0. Use OpenBox 2.1.0 to restore library.v6.backup.json.` and exits 4. No file is changed. |
| `--dump-contracts` | **server**: emit canonical API, settings, state, and catalog contract JSON for the contract ratchets. |
| `--selftest` | **macOS native host only** — boot `openbox-server` in an isolated temporary data directory, verify `GET /api/host/capabilities`, and exit without opening a window. |
| `--bigbox` | **server**: open straight into Big Box mode by appending `&deeplink=bigbox` to the launch URL. Use `openbox --web --bigbox` or `openbox-server --bigbox`; plain `openbox --bigbox` goes to the native host, which does not parse it. |
| `--app-window`, `--no-app-window` | **server**: choose how the auto-opened UI appears: a chrome-less browser app window (`--app-window`, the default outside gamescope) or a normal browser tab (`--no-app-window`). No effect with `--no-browser`. |
| `--fullscreen-width <W>` / `--width <W>`, `--fullscreen-height <H>` / `--height <H>`, `--resolution <WxH>` (or `--resolution=<WxH>`) | **server**: size the auto-opened kiosk/app window. Use through `openbox --web ...` or `openbox-server ...`; plain `openbox --resolution ...` never reaches the server. |

`--backup` and `--restore-backup` act on the library before the server starts, so they work even when no instance is running. They read `OPENBOX_DATA_DIR` from the environment, like every startup path.

There is no `--version` flag. Read the version from Settings → About or `GET /api/v2/version`.

## Deep links

`openbox://` URIs address a running OpenBox instance. The parser rejects foreign hosts and fails cleanly when no server port is known, so a dead link never silently hits the wrong process.

| URI | Action |
| --- | --- |
| `openbox://start` | Open the running UI in the browser. A no-op if the server is already up. |
| `openbox://search/<query>` | Open the UI with the search field prefilled for `<query>`. |
| `openbox://showgame/<id>` (alias `game`) | Open the detail pane for a game by numeric or stable id. |
| `openbox://launch/<id>` | Launch a game by numeric or stable id. `openbox --play <id>` and the tray's recent-game menu use this launch action. |
| `openbox://resume/<id>` | Resume a stored Quick Resume state for a game by numeric or stable id. The adapter must expose a compatible state and the stored state must not be stale unless the caller explicitly allows it through the API. |
| `openbox://moment/<id>` | Open a Moment deep link for its id in the running UI. |
| `openbox://clip/<id>` | Open a Record That clip deep link for its id in the running UI. |
| `openbox://bigbox` (alias `fullscreen`) | Switch the running UI to Big Box mode. |
| `openbox://settings[/<panel>]` | Open Settings. A panel segment is parsed but not currently routed to a specific settings tab. |

Arcade Room is opened from **Tools → 3D arcade room** or the Ctrl/Cmd-K command palette. The current URI parser and SPA do not register an `openbox://arcade` action.

Usage:

```bash
openbox --uri "openbox://search/chrono"
openbox --play "GAME_ID"
openbox --uri "openbox://resume/GAME_ID"
openbox --uri "openbox://moment/MOMENT_ID"
openbox --uri "openbox://clip/CLIP_ID"
```

`--uri` dispatches against the running server using the token and port files, or boots a server if none is running. The browser-facing actions currently wired by the SPA include `?deeplink=bigbox`, `?deeplink=search&q=chrono`, `?deeplink=showgame&id=GAME_ID`, `?deeplink=launch&id=GAME_ID`, `?deeplink=settings`, `?deeplink=recap`, `?deeplink=moment&id=MOMENT_ID`, and `?deeplink=clip&id=CLIP_ID`. The launch action is what the tray's recent-game menu uses. Resume is dispatched by the URI/CLI path to the authenticated API; Arcade Room remains a Tools/palette action.

## Keyboard launcher

`openbox --web --launcher` or `openbox-server --launcher` (or `scripts/openbox-launcher.sh` directly) opens a rofi, wofi, or dmenu picker against the running instance. Plain `openbox --launcher` goes to the native host and never starts the picker. The live routes are `GET /api/v2/launcher/menu` (Big Box, Settings, Search, and up to 40 games) and `POST /api/v2/launch`. The pickers are Linux programs.

```bash
# picker auto-detected (rofi > wofi > dmenu)
openbox --web --launcher

# or run the helper directly with a specific picker
scripts/openbox-launcher.sh rofi
```

The launcher reads `server.port` and `server.token` from the data directory, so it only works while OpenBox is running. Bind a hotkey to `openbox --web --launcher` for a launch-anything menu.

## Related pages

- [Interfaces and data](/interfaces-and-data/), where `server.port` and `server.token` live
- [REST API](/reference/api/), the API the launcher calls under the hood
- [Library backups](/reference/library-backups/), the CLI backup flags in context
- [Big Box and handhelds](/guides/big-box-and-handhelds/), `--game-mode` behavior
