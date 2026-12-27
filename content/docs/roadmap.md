---
title: Roadmap
description: What is in the current release, what is in progress, and how to shape what comes next.
sidebar: false
---

# Roadmap

OpenBox is maintained by one person in the open, so the roadmap is short and honest: what is in the current release, what is being worked on, and where new ideas come from. There are no dates and no promises beyond that.

## In the current release

The [changelog](/changelog/) is the accurate record. The latest published release is **3.2.0: Pick Up & Play** (2026-12-25). The highlights below cover 3.2.0 first, then 3.1.0 and 3.0.0:

- **Continue shelf, pins, and quit reminders.** Pin up to 3 current games alongside recent plays (up to 6 titles) above the library grid and in Big Box, attach a quit reminder or Moment bookmark to any pin, and navigate the shelf by keyboard or remapped controller. See the [changelog](/changelog/).
- **Sessions and saves that match what happened.** `openbox-server` tracks the real game past early-exiting launchers and URI openers, runs configured on-close Save Vault snapshots and ZIP backups natively on clean close with truthful per-method recap outcomes, and reports partial restores honestly instead of claiming success.
- **Verified Quick Resume for RetroArch and MAME.** Normal Play arms isolated capture, clean exits promote SHA-256-verified checkpoints, and Resume loads the exact checkpoint selected or refuses with no silent fallback. Other emulators and native PC games keep manual saves, pins, and Save Vault protection.
- **Two-click migration and whole-library matching.** **Add games > Import from LaunchBox** and **Import from ES-DE** open paginated migration review directly, compact token-verified Apply handles plans over 64 KiB, and **Match entire library** resolves metadata across up to 50,000 games in resumable batches. 50,000-game writes run 15x to 24x faster at nearly half the peak RAM.
- **3.1.0: Hardened Rust Core, Cleaner Tree.** The startup and hourly maintenance ticks run auto-backup, auto Save Vault, Deal Radar polls, and health rescans in the Rust server; the CLI gains `--bigbox`, `--app-window`, dimension flags, and `--backup --keep <n>`; Windows gains process-tree pause and resume; and the repository tree is consolidated under `app/`, `native/`, `packaging/`, and `scripts/`. Defects found in 3.1.0 after it shipped are corrected in 3.2.0 and listed in the changelog.
- **3.0.0: The Rust-y Box.** The native Rust `openbox-server` replaces the Python backend in every packaged build with zero bundled CPython, formal scale graduates to 50,000 games, and Save Vault, Achievement Trail, Deal Radar, Player's Log, and Backlog Itinerary ship alongside the desktop UI redesign. Library schema 7 is unchanged from 2.0, so a 2.x, 3.0, or 3.1 library opens in 3.2.0 with zero migration.

Earlier milestones include 2.1.0 (the 2.0 contracts made permanent: `/api/v2` only, backup format 2 writes only); 2.0.0 (library format 7, `/api/v2`, portable library, backup format 2, plugin API v2, and the Windows ARM64 lane); 1.19.0 and 1.19.1 (OpenBox on macOS and platform parity: a universal app bundle for macOS 11 or newer and one server-computed capability contract); 1.18.0 (a clearer, deeper library: one **Add games** menu, six-step setup, platform rename and delete, a media queue that survives a restart, selective save restore, and plugin capabilities); 1.17.0: More of your library, and what it cost (native installed-game imports for GOG Galaxy, the EA app, and Ubisoft Connect on Windows, Game Night decks with a reproducible seed, price paid with cost per hour, translated server notices, and the ScreenScraper fix); 1.16.1: Launch readiness everywhere (blocked and warning badges on the grid, one-button group fixes, Flatpak folder grants, a per-game RetroArch core, and launch definitions for 18 more systems); 1.16.0: Make it true (the whole-library Launch Audit, restore preview, import decisions, and five security fixes that were not backported); 1.15.0: Finish the surface (motion that respects `prefers-reduced-motion`, a readable light theme plus a sixth **High Contrast** theme, toasts that stay above dialogs, signed emulator definition updates, Time Machine compare, a Settings → About panel, a Windows uninstaller, and broader screen-reader and touch-target support); and 1.14.0: Library intelligence (the 0–100 library health score, the Artwork Doctor, missing-file repair and duplicate merge, offline Game DNA search, Plugins 2.0, backlog management, effortless metadata after import, and the thumbnail chooser).

## Coming next

3.2.0 is released. The known limits in the 3.2.0 changelog and release notes are the honest list of open work rather than a promise:

- **Quick Resume verification beyond Linux x86_64.** Capture and Resume are verified against controlled RetroArch and MAME harnesses plus Flatpak CLI probes; hands-on play with live libretro cores and Quick Resume on Windows and macOS still need verification. Quick Resume also does not suspend arbitrary PC processes or sync saves across devices.
- **A translation pass for the remaining first-run surfaces.** The 3.2 What's New cards and Continue shelf text ship in all five locales, but the setup dialog, onboarding checklist, and parts of Help are still English in Spanish, German, French, and Portuguese. Existing translations remain, and native copy follows in a later pass.
- **Backup coverage boundaries.** Plugin service credentials and blank password-format plugin settings are excluded from backups.
- **The settings migration window.** `storefront_auto_import` values are now `{enabled, platform, include_uninstalled}` objects; older boolean values are still read until the next settings save migrates them.
- **Platform boundaries.** Xbox PC package scanning remains unavailable, and the macOS bundle is ad-hoc signed rather than notarized, so first launch and ad-hoc updates need Privacy & Security confirmation. Flathub submission is tracked separately.
- **Storefront auto-import scope.** Native storefront auto-import targets installed games by default; owned-but-uninstalled imports are an explicit per-source option.
- **Python fallback retirement.** Shipped packages are Rust-only, and the Python source fallback stays through 3.2 (ADR 0118) until one full stable cycle completes cross-host lifecycle verification on Linux, macOS, and Windows; retirement takes a separate decision after that.

Work in progress is tracked in the app repository: the [CHANGELOG](https://github.com/vindeckyy/OpenBoxGL/blob/master/docs/CHANGELOG.md) for shipped releases and [GitHub issues](https://github.com/vindeckyy/OpenBoxGL/issues) for planned work. New ideas come from the sources below.

## Where ideas come from

- GitHub issues, using the feature request template. The maintainer triages these directly.
- The [parity matrix](/reference/parity/), which tracks LaunchBox workflows and what is intentionally not replicated on Linux, Windows, and macOS — gamescope and Game Mode, AppImage and Flatpak packaging, XDG desktop integration, and Flathub-aware emulator management stay Linux-only.
- The community: the project is open source (AGPL-3.0), and contributions that follow [Contributing](/project/contributing/) are welcome.

## What will not happen

A few things are ruled out by design, not just postponed: no OpenBox account, no vendor-hosted cloud library, no telemetry, no subscription, and no bundling of games, ROMs, or BIOS files. Local mounted-folder statistics and opt-in catalog synchronization remain available without a vendor account. If a request requires one of those ruled-out services, it will not be built.

## Related pages

- [Changelog](/changelog/)
- [Parity matrix](/reference/parity/)
- [Contributing](/project/contributing/)
- [Request a feature](https://github.com/vindeckyy/OpenBoxGL/issues/new?template=feature_request.yml)
