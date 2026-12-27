---
title: Quick Resume, Moments, and Record That
description: Resume supported emulator sessions, capture play moments, and save local clips and reels.
---

OpenBox keeps the context around a session close to the game. **Quick Resume** restores a verified emulator checkpoint where the selected adapter supports capture; **Moments** bookmark a point in a session, including note-only quit reminders for games with no checkpoint; and **Record That** saves a replay-buffer clip or a screenshot fallback.

## Quick Resume

Quick Resume is capability-aware, and capture support is narrower than the list of adapters that merely declare a state file. Only three bundled adapter families declare an automatic capture template: **RetroArch**, **MAME**, and **ScummVM**. Of those, the verified checkpoint pair is **RetroArch and MAME**: normal Play arms capture, a clean exit promotes a SHA-256-verified rolling checkpoint under `<data-dir>/resume_states/`, and **Resume checkpoint** loads the exact checkpoint selected. Dolphin, DuckStation, PCSX2, PPSSPP, and RPCS3 declare load-only state templates with no capture template, so OpenBox does not automatically capture a checkpoint for them. Cemu, Eden, melonDS, Vita3K, xemu, and Xenia declare `state: none`. Games without capture can still use Moments notes and screenshots, quit reminders, and Save Vault or ZIP save backups. Custom per-game commands and profiles may also be unable to resume even when a related emulator has a state-capable definition.

How the verified pair captures:

- **RetroArch** (all 23 bundled definitions) captures through an isolated `--appendconfig {state_config}`, so capture does not touch your normal RetroArch save settings. A legacy definition or override that passes `-s {state_path}` is refused before launch, because `-s` sets battery SRAM, not a save state.
- **MAME** captures with `-autosave -state_directory {state_dir}` on normal Play, which boots cleanly; explicit Resume loads with `-state {state_name}`.

Normal Play never loads a rolling checkpoint by itself. A checkpoint is promoted only after a clean, reliably tracked exit; an unclean exit, a forced kill, a corrupt or changed checkpoint file, a stale adapter or core, or a mismatched expected capture id is refused cleanly instead of silently booting clean or loading a different checkpoint. RetroAchievements Hardcore mode blocks both capture and Resume. The session recap reports the checkpoint outcome for the launch (saved, older checkpoint available, skipped, or failed) and offers **Keep this checkpoint** when the checkpoint came from that exact session.

To use it:

1. Leave the **Quick Resume** capture toggle ("capture a resume state when a session ends") enabled in Settings > Sessions & Saves.
2. Launch a RetroArch or MAME game through its normal OpenBox profile and end the session cleanly.
3. Use **Resume checkpoint** (Continue shelf, Big Box, or the game detail surface) or call `POST /api/v2/resume` with the stable game id.
4. If the emulator, adapter, or core changed, the checkpoint is marked stale and Resume refuses it. Start clean, or make an explicit decision to allow the stale state through the API; do not treat a stale state as guaranteed compatible.

**Resume states kept per game** (`state_retention`, 1-20) controls how many archived state files are retained. Starting a game clean does not silently delete the stored resume state; use `POST /api/v2/resume/discard` when you want to remove it. A pinned Moment keeps its own independent checkpoint copy, so rolling retention does not evict a bookmarked spot.

### Per-game state slot

The game's **Save management** card stores an optional **State slot** (`resume_slot`). Enter 1–32 letters, digits, `-`, or `_`; the value is saved through `POST /api/v2/resume/slot` and used wherever the selected adapter's state template names a slot, both when OpenBox arms capture and when it reloads the state. Leaving the field blank uses the default names (`openbox-session` for capture, `openbox-resume` for reload, which is what MAME expects). An invalid value is rejected with `RESUME_SLOT_INVALID` and the field reverts to the stored value, so a typo cannot silently change which slot an emulator writes.

## Moments

Press **M** in the desktop library, use the capture action in the pause surface, use **Leave a bookmark** on the session recap card after quitting, or create a Moment from the API. The recap bookmark is a local reminder note (for example, where you left off and what to do next); it does not copy game saves, and **Pin to Continue** can pin it to the Continue shelf. A Moment can contain:

- a title, note, trigger, timestamp, and launch id;
- a screenshot captured by the first available local screenshot tool, or a supplied approved media path; and
- an immutable resume snapshot only when Quick Resume is enabled, available, non-stale, and supported by the adapter; or a note-only quit reminder with no snapshot, which is the form to use for PC and storefront games.

Automatic Moments (first boot, RetroAchievements unlock, progress, and milestones) are controlled by **Moments autocapture** (`moments_autocapture`, default on): when it is off, automatic triggers are skipped while manual captures still work (`crates/openbox-http/src/handlers/moments.rs`). A game keeps at most **500 Moments** (`MAX_MOMENTS_PER_GAME` in `crates/openbox-http/src/handlers/moments.rs`) and **100 clips** of at most **2 GiB each** (`MAX_CLIPS_PER_GAME`, `MAX_CLIP_BYTES` in `crates/openbox-http/src/handlers/clips.rs`); older entries trim first. Screenshot capture is best effort: the note and trigger may still be useful when the host has no screenshot utility. Moment snapshots are copies, not references to the mutable current resume file.

The per-game detail pane's **Moments** tab lists the timeline. Selecting a Moment can resume from that immutable snapshot when its adapter fingerprint and file checks still match. Editing a title or note does not rewrite the captured media.

## Record That

**Record That** is local media capture, not a hosted upload service.

- With **OBS replay** enabled and an authenticated local OBS replay-buffer connection available, **Clip it** asks OBS to save the replay buffer and copies the approved recording into the game's clip gallery.
- Without OBS, OpenBox tries a local screenshot capture and records the clip as a screenshot fallback.
- If neither path is available, the action returns `CLIP_UNAVAILABLE` instead of pretending that a video exists.
- A game keeps a bounded gallery of clips. Existing files are validated as approved local media before they are exposed to the API.

Open the clip gallery from the game's detail pane, the Big Box pause/recap actions, or `GET /api/v2/clips?game_id=GAME_ID`. `POST /api/v2/clips/capture` accepts a stable `game_id` and an optional `launch_id`.

**Highlight reels** combine the game's local cover, clips, and Moments into a deterministic manifest. `POST /api/v2/reels/create` returns `202` and a durable `job_id`; poll the job routes from [Background jobs](/reference/background-jobs/). If `ffmpeg` is available, OpenBox may render an MP4. Otherwise it writes a scrollable local HTML reel. Remote URLs and unapproved paths are ignored.

## Imported memories

Moments are OpenBox-created bookmarks. The optional **memory import** feature brings existing screenshots from Steam, RetroArch, Dolphin, or user-configured folders into a per-game gallery. Enable **Import screenshots** and configure absolute roots in Settings before using **Scan for screenshots now**. The import is queued, bounded, SHA-256 deduplicated, and leaves ambiguous files in an unassigned bucket rather than guessing.

The memory read routes do not scan folders on every request: `GET /api/v2/memories/status` reports the last import state, `GET /api/v2/memories?game_id=GAME_ID` lists a game's imported entries, and `GET /api/v2/memories/media?...` serves an approved local file. `POST /api/v2/memories/import` starts the scan and returns a job id.

## API and deep links

All of the routes in this page are additive authenticated v2 routes. Use `X-OpenBox-Token: TOKEN`; the token grants local read/write access and should not be put in a URL or log. See [API 1.11 additions](/reference/api/one-eleven/) for request and response shapes.

The CLI supports `openbox://resume/GAME_ID`, `openbox://moment/MOMENT_ID`, and `openbox://clip/CLIP_ID`, as well as `openbox --play GAME_ID` for direct launch. See [Command line and deep links](/reference/cli/) and [Keyboard & Controller Shortcuts](/reference/shortcuts/) for the current entry points.
