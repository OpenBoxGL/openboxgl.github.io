---
title: Import sources
description: Configure Steam, Heroic, Epic, Lutris, Gameyfin, LaunchBox, ES-DE, ROM, and arcade imports.
---

OpenBoxGL imports installed libraries and local files from the sources you already run on Linux, macOS, and Windows, plus native Epic, GOG Galaxy, EA app, and Ubisoft Connect installs on Windows, and existing LaunchBox and ES-DE libraries through preview/apply migration imports. Each source is offered only on the platforms it supports, as noted under its heading. Every importer adds only entries that are not already present, so re-running an import never duplicates. Missing manifests, binaries, or malformed output are reported and skipped according to the source importer.

## Steam

- **Manifests**: `steamapps/appmanifest_*.acf` in every Steam library folder (`~/.local/share/Steam`, `~/.steam/steam`, the Flatpak `~/.var/app/com.valvesoftware.Steam/.local/share/Steam`, plus any library listed in `steamapps/libraryfolders.vdf`).
- **Records**: name, platform `PC`, source `Steam`, `steam_app_id`, install dir, `store_installed`, and a launch command that prefers `steam -applaunch {app_id}`, falls back to `flatpak run com.valvesoftware.Steam -applaunch {app_id}`, then `xdg-open steam://rungameid/{app_id}`.
- **Install state**: `store_installed` is `install_dir.is_dir()` at import time, so a manifest whose game folder is gone still imports but is marked missing. Those games show a red **Missing** badge and an **INSTALL** handoff instead of Play; installed games offer **Verify files**, which calls `POST /api/v2/game/store-action` with `action: "repair"` and opens `steam://validate/<app_id>`. A storefront scan refreshes the flag in place.
- **Prerequisite**: a Steam install or a URL opener, else `"Steam, the Steam Flatpak, or a URL opener is required to launch imported Steam games."`
- `POST /api/v2/import/steam` imports installed games; the storefront catalog also reads owned app ids from `userdata/*/config/localconfig.vdf`.

## Heroic

Heroic is offered on Linux and Windows. It is not offered on macOS, where the import refuses to run.

- **Manifests**: `legendaryConfig/legendary/installed.json` (Epic), `gog_store/installed.json` (GOG), `nile_config/installed.json` (Amazon) under `~/.config/heroic` or the Flatpak `~/.var/app/com.heroicgameslauncher.hgl/config/heroic`, plus the standalone `~/.config/legendary/installed.json`.
- **Records**: source `Epic`/`GOG`/`Amazon`, `heroic_app_id`, launch `xdg-open heroic://launch/<runner>/{heroic_app_id}`.
- DLC records (`is_dlc`) are skipped.
- **Prerequisite**: a URL opener for `heroic://` links, else `"No application is available to open Heroic links."`
- The storefront catalog reads library caches (`store_cache/*.json`, `GamesConfig/legendary.json`) to list owned-but-uninstalled titles.

## Epic (native, Windows)

Epic titles can also be imported directly from the Epic Games Launcher, without Heroic. This is the **Import Epic** button in the Storefront Manager, with its own **Auto-import Epic on startup** option.

- **Manifests**: `%PROGRAMDATA%\Epic\EpicGamesLauncher\Data\Manifests\*.item` (Windows only; other platforms have no manifests to read and the import finds nothing).
- **Records**: name, platform `PC`, source `Epic`, the Epic app id, install directory, and a direct launch path to the game's executable. Incomplete installs and records whose executable is missing are skipped.
- **Route**: `POST /api/v2/import/epic` returns `{"added", "found"}` and merges by app id, so re-running never duplicates. Heroic's Epic (legendary) import above remains the path on Linux.

## Lutris

Lutris is offered on Linux only.

- **Source**: `lutris --list-games --installed --json` (or `flatpak run net.lutris.Lutris --list-games --installed --json`), 30-second timeout.
- **Records**: non-installed entries skipped; numeric `id` required. Origin tagging from the service/source fields: Xbox/Game Pass -> `Xbox`, EA app/Origin -> `EA`, Ubisoft/uPlay -> `Ubisoft`, else `Lutris`. Platform defaults to the record platform, or `Windows` for wine/winesteam runners. Cover art is discovered from Lutris coverart folders when present.
- **Prerequisite**: `lutris` or its Flatpak, else `"Lutris or the Lutris Flatpak is required to import Lutris games."` Malformed JSON raises `"Lutris returned an invalid game list."`

## GOG Galaxy, EA app, and Ubisoft Connect on Windows

- **Discovery**: native and offline. GOG reads `HKCU\Software\GOG.com\Games` and the two `HKLM` variants plus each game's `goggame-*.info`; the EA app reads its installer manifests (`__Installer\installerdata.xml`); Ubisoft Connect reads its `Installs` registry keys. All paths are checked and all provider ids must be digits.
- **Records**: source `GOG`/`EA`/`Ubisoft`, the matching `gog_id`/`ea_id`/`ubisoft_id`, install directory, and `platform: "PC"`.
- **Launch**: GOG runs the executable directly and keeps it inside the install directory, so Galaxy overlay and Galaxy cloud saves do not start. EA launches through the registered `origin2://game/launch` handler; Ubisoft launches through `uplay://launch/<id>/0`.
- **Routes**: `POST /api/v2/import/gog`, `POST /api/v2/import/ea`, and `POST /api/v2/import/ubisoft`. Re-running an import merges by provider id, so it does not duplicate a game.
- **Limits**: installed games only. Owned-but-uninstalled catalogs and Xbox PC packages are not imported. Each source has a per-source **Auto-import on startup** option (off by default) stored as `{enabled, platform, include_uninstalled}` with `include_uninstalled` fixed at false for these three. On non-Windows hosts the routes refuse with `400` (see [API 1.19 changes](/reference/api/one-nineteen/)).
- **Failure model**: a malformed registry entry or a missing install directory is reported in `errors` and skipped; a GOG executable outside its install directory is refused. Uninstalling the EA app or Ubisoft Connect leaves the game in the library but breaks launches until the handler returns.

## Gameyfin

- **Source**: a self-hosted Gameyfin server configured in Settings (`gameyfin_url`, optional `gameyfin_username`/`gameyfin_password`, `gameyfin_install_dir`, `gameyfin_provider`).
- **Behavior**: catalog import lists owned games with installed status; install downloads the game from the server into the install directory (staging, rollback, symlink rejection, 4 GiB per file cap) and marks the entry installed; uninstall removes only files under the install directory.
- The install directory is empty by default; the Settings field shows a `~/Games/Gameyfin` placeholder. Provider resolution falls back to the first provider the server offers, or the bundled Direct Download provider.
- Connection and request failures surface as `400` with the server's message.
- **Exclusions and auto-import**: Gameyfin titles can be excluded per title like any other storefront, and its startup auto-import honors `auto_import_excluded_platforms` plus the `include_uninstalled` option. Its auto-import entry is keyed `gameyfin` in `storefront_auto_import`.

## ROM folders and executables

- **Scan a folder** (Add games → Scan a folder…) scans recursively for supported extensions (see [API content and imports](/reference/api/content-and-imports/) for the full list) and adds each file, grouping multi-disc sets into an `.m3u` and ranking duplicate ROMs (preferring USA/World releases over beta/proto/demo/hack tags, and larger CHD/CUE/M3U over archives).
- Watch folders are rescanned automatically while the server runs: every 10 seconds at first, but each rescan that imports nothing doubles the delay up to a 300-second ceiling, and a successful import resets it to 10 seconds. A newly added file can therefore wait up to five minutes.
- A `chosen_emulators` map can install emulators from Flathub during the wizard flow.

## Arcade sets (MAME / FinalBurn Neo)

- **Import**: `POST /api/v2/import/arcade` with a ROM folder and optionally a DAT/XML file. Without a DAT, MAME's own `mame -listxml` output is used (`mame` must be installed, 60 s timeout, 256 MiB cap).
- **Classification** from the DAT (`cloneof` and per-set ROMs compared to ZIP contents): `parent`, `merged` (clone runs from the parent archive), `split` (own archive missing parent ROMs), `non-merged` (complete own archive).
- Launch command defaults to `mame -rompath <folder> {rom_name}` or `fbneo {path}`; an explicit `command` overrides.
- The set type counts are returned so you can verify classification.

## Loose arcade, console, and small-format helpers

- `POST /api/v2/import/loose-arcade`: `.zip`/`.7z`/`.singe`/`.rom` files, defaulting to `hypseus`/`singe` commands.
- `POST /api/v2/import/xbox360`: folders with `default.xex`, `.xex`, `.xbe`; title from the parent folder for `default.xex`.
- `POST /api/v2/import/scummvm`: games from `scummvm.ini` sections.
- `POST /api/v2/import/rpcs3`: titles from `dev_hdd0/game/*/PARAM.SFO` (PS3), plus external game folders and ISOs declared in `games.yml` (or the `games:` list of `config.yml`) in both the native `~/.config/rpcs3` and Flatpak config directories. A path that no longer exists, a folder without `PARAM.SFO`, or a non-ISO file is reported and skipped; one bad entry never aborts the scan.
- `POST /api/v2/import/vita3k`: titles from `ux0/app/*/sce_sys/param.sfo` (Vita), resolving title ids to readable names.
- `POST /api/v2/import/pico8`: `.p8` and exported `.p8.png` carts, imported on the `pico8-pico8` adapter.
- `POST /api/v2/import/msu1`: pairs a `*.msu` audio-pack folder with its sibling `.sfc`/`.smc` ROM and records `msu1: true` plus `msu_path`; a pack with no matching ROM is an error, not a game.
- `POST /api/v2/import/whdload`: `.lha`/`.slave`/`.hdf` Amiga installs, skipping WHDLoad system drawers, on the `amiga-whdload` adapter.

## LaunchBox and ES-DE (migration imports)

Existing LaunchBox and ES-DE libraries migrate through a preview/apply flow rather than a one-shot import, so you review what will be added before anything is written. The entry points are **Add games > Import from LaunchBox** and **Add games > Import from ES-DE** (also in the Ctrl/Cmd+K palette), which open the import dialog on the matching tab scrolled to the section.

- **LaunchBox**: point the preview at a LaunchBox platform XML file (`xml_path`, for example `/path/to/Platforms.xml`). `POST /api/v2/import/launchbox/preview` returns a reviewable plan; `POST /api/v2/import/launchbox/apply` re-reads the same `xml_path`, refuses with `409 LAUNCHBOX_STALE_PLAN` if the file changed since the preview, and merges the reviewed entries.
- **ES-DE**: point the preview at an ES-DE `gamelist.xml` (`xml_path`, with `gamelist` accepted as an alias). `POST /api/v2/import/esde/preview` and `POST /api/v2/import/esde/apply` follow the same contract, with `409 ESDE_STALE_PLAN` for a changed gamelist.
- Apply accepts either the full reviewed `plan` or the compact `preview_token` plus `source_digest` pair from the preview. `xml_path` is required on apply in both flows, because the source file is re-parsed and digest-checked before any write.

## Faugus Launcher

- **Source**: Faugus data directories and manifests (`~/.config/faugus-launcher`, `~/.local/share/faugus-launcher`, `~/Faugus`, and prefix directories with `drive_c`).
- **Records**: name, path, source `Faugus`, `faugus_id`, `wine_prefix`, and launch command defaulting to `umu-run {path}`.
- `GET /api/v2/faugus/status` checks if Faugus is installed; `GET /api/v2/faugus/scan` scans available games; `POST /api/v2/faugus/import` imports scanned games with canonical identity deduplication.

## Proton & Wine prefix manager

- **Discovery**: discovers active Wine prefixes across standard locations (`~/.wine`, `~/.local/share/wineprefixes`, Heroic, Lutris, Bottles, and Steam Proton prefixes) and detected Proton installations (`~/.local/share/Steam/compatibilitytools.d`, Steam common Proton runtimes).
- **Endpoints**: `GET /api/v2/wine/prefixes` lists known prefixes, `GET /api/v2/wine/protons` lists detected Proton versions, and `GET /api/v2/wine/prefix-for-game?game_id=...` resolves or recommends a prefix for a specific title.

## Import exclusions

Entries added via `/api/v2/import/exclusions` block specific storefront titles from future imports and rescans, keyed by source + external id (Heroic entries can carry a three-part `heroic` key for store-specific exclusions). The sources are Steam, Heroic, Lutris, Gameyfin, GOG, EA, and Ubisoft; Gameyfin exclusions work the same as the other storefronts, including on startup auto-import.

## Failure model

- Missing launchers, malformed manifests, and empty results never create partial entries: the importer raises a clear error (surfaced as `400`) or skips the unusable record.
- `found` counts everything the source reported; `added` counts what the library did not already have. Storefront entries without local files are imported as owned-but-uninstalled (`store_installed: false`).
- A storefront scan is incremental and per source: each source runs in its own process with a 30-second budget, an over-budget source is recorded as `timeout`, and sources already completed keep their results. See [Storefront Manager](/guides/storefront-manager/#scanning-storefronts).

## Related

- [API content and imports](/reference/api/content-and-imports/) for every import route
- [Accounts and media](/integrations/accounts-and-media/) for metadata providers
- [Local services](/integrations/local-services/) for Gameyfin, OBS, and save tools

- [Faugus Launcher](/guides/integrations/faugus/) — scanning and importing an existing Faugus library
- [Storefront Manager](/guides/storefront-manager/) — importing from Steam, Epic, GOG, and Amazon through Heroic and Lutris
