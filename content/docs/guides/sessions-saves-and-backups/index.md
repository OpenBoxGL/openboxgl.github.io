---
title: Sessions, saves, and backups
description: Track play and protect library and save data.
---

OpenBoxGL records session history, play counts, play time, last-played state, and exit outcomes when tracking is enabled, and protects both save data and the whole library with versioned backups.

<Callout type="tip" title="Why sessions and saves are keyed by stable game id">

Every active session, queue entry, and save backup points at a `game_id` derived from the game's *identity* (path, platform, store ids), never its position in the list. Completed history records store the game title string, start timestamp, elapsed duration, and exit code. That is why reordering your library, re-importing, or deleting other games never breaks the link between a session and its game. See [How OpenBoxGL works](/reference/how-it-works/#the-state-store) for the identity model.

</Callout>

## Sessions and history

Every launch starts a session: play count increments, last-played stamps, and the first-launch progress setting applies. When the session ends (see tracking modes in [Emulators and launching](/guides/emulators-and-launching/)), play time adds, the session history records game, start time, duration, and exit code (history keeps the last 2,000 entries), and progress automation may move the game to Playing or Paused. **Track play session history** in Settings disables history recording while still tracking current sessions. On a clean, reliably tracked session end, the Rust server runs the on-close save protection you enabled: **Back up saves when a game session ends** writes a per-game ZIP backup, and **Snapshot saves in Save Vault when a game session ends** takes a Save Vault snapshot. The two are independent, and enabling both writes both copies. Statistics sync is the exception: it still runs only when you press **Sync statistics now** (the Python fallback also runs it after a session).

Active sessions are mirrored to `sessions.json` beside `library.json` (2.0) so a crash can reconcile them at startup; the file is removed when no sessions remain.

The **Running now** button (top bar) opens the **Running Games** dialog, which shows live sessions with Pause/Resume, Restart, Exit, and Force close. **Tools > Play sessions** opens the **Play Session History** dialog, which lists past sessions with timestamps, durations, and exit codes. A session that fails fast (under 5 seconds, nonzero exit) shows a "Session failed" overlay with the code and a hint to check the Launch command and emulator install.

Since 1.16.0 the long-run case is distinguished too: a game that ran for a while and *then* exited with an error shows **Session ended** with the exit code, rather than the ordinary "Play time and history were saved". A normal exit still shows the usual message. After a session, the **Session Recap** card (**Show session recap when a session ends** in Settings > Sessions & Saves) reports what actually happened: duration and exit code, the Quick Resume checkpoint outcome, and the Save Vault and ZIP backup outcomes for that launch (running, saved, skipped, partial, or failed), so a backup is never reported as saved while it is still running. From the recap, **Leave a bookmark** saves a local reminder note for the game (a note-only Moment, useful for PC games with no checkpoint), **Keep this checkpoint** keeps a verified checkpoint from that exact session when one was captured, and **Pin to Continue** can pin the bookmark to the Continue shelf. The same two values reach [webhooks](/integrations/webhooks/), the exit code, plus a separate `timed_out` flag when a session ended because it timed out rather than failing.

## Save discovery

Per game, **Save management** offers **Discover locations**, **Back up now**, **Version history**, a state slot, Ludusavi and Hoard actions, and **Scan library for saves** (in the Library checkup dialog) which applies discovered paths to every game at once. Discovery knows the common locations:

- **Steam Cloud**: `~/.local/share/Steam/userdata/*/<appid>/remote` (also `.steam/steam` and the Flatpak path).
- **PlayStation 2**: PCSX2 `memcards` (native and Flatpak).
- **PSP**: PPSSPP `PSP/SAVEDATA`.
- **PlayStation 3**: RPCS3 `dev_hdd0/home/00000001/savedata`.
- **GameCube**: Dolphin `GC`.
- **Wii / WiiWare**: Dolphin `Wii/title`.
- **Sega Saturn**: RetroArch `saves` (or `~/.mednafen`).
- **Wii U**: Cemu `mlc01/usr/save`.
- **RetroArch**: any save or state file under `saves`/`states` whose stem matches the game name.
- **macOS**: Steam Cloud under `~/Library/Application Support/Steam/userdata/*/<appid>/remote`, PPSSPP under `~/.config/ppsspp/PSP/SAVEDATA`, RPCS3 and Dolphin under `~/Library/Application Support`, and RetroArch under `~/Documents/RetroArch`. See [macOS](/macos/#saves-on-macos).

Discovered paths can be confirmed per game or applied library-wide; configured paths persist on the game (`save_paths`), and the library's "Has saves" view reflects them.

The same **Save management** card stores a **State slot** for RetroArch save states. The slot (1–32 letters, digits, `-`, or `_`) is saved on the game as `resume_slot` and used by Quick Resume wherever the adapter's state template names a slot; blank means the default slot. See [Quick Resume and Moments](/guides/sessions-saves-and-backups/quick-resume-moments/).

## Save backups

**Back up now** creates a ZIP per game under `<data-dir>/save-backups/<hash>/` named `YYYYmmdd-HHMMSS-<label>.zip` containing a `manifest.json` and the configured save roots. Since 1.18.0 the manifest describes every file with its size, permission mode, modification time, and SHA-256, which is what lets a restore preview tell unchanged files from overwritten ones. Files backup individually; directories are walked. Symlinks in save paths or in the backup directory are refused, so backups cannot follow or create links. The **Save backup retention limit** (0-500, default 10) trims oldest archives after each backup; `0` keeps all archives.

**Version history** on the Save management card lists every backup for the game and previews it against your current saves: new, overwritten, unchanged, and missing-from-archive counts. The restore dialog lists the archive contents with checkboxes, supports a dry run, and restores only the checked files after creating a `before-restore` safety backup — that safety copy is skipped when the game has no save root yet. A restore that would overwrite a local file asks for explicit confirmation; the API returns `409` with the preview unless `confirm_conflict` is set. See [Save discovery and restore](/guides/sessions-saves-and-backups/saves/).

Restore validates hard: the archive must belong to this game (its manifest roots must still be among the current configured paths, matched as a subset in manifest order), member paths must be safe (no absolute paths, no `..`, no duplicates, no symlinked destinations, re-checked after creating missing directories), and members are capped at 4 GiB each, 32 GiB total, and 50,000 files. If a saved root's live file/directory type changed, restore refuses. Restores never delete local files. Ludusavi and Hoard are optional command-line tools found on PATH; **Ludusavi backup/restore** and **Hoard backup** run with `--api` JSON output (Ludusavi) and report results in the UI. Restoring with either tool overwrites local files, so it is treated as a destructive operation.

## Library backups

The **Backup** dialog (Tools → Backup) creates a ZIP under `<data-dir>/backups/` named `OpenBoxBackup-<timestamp>.zip` containing a manifest plus any of: settings, library, media, plugins, themes, and extension data. The dialog has no item picker and no rotation control: **Create backup** always archives the library, settings, media, plugins, and themes, and it keeps the newest 7 archives, deleting older ones. `extension_data` is opt-in through the API or the CLI only (`--backup --items ...,extension_data`); when `items` is omitted, the API and the CLI default to library + settings. The opt-in weekly automatic backup covers library, settings, media, plugins, and themes (no extension data), and the Rust server's hourly maintenance tick runs it when it is due.

Restore is guarded:

- Creating or restoring a backup is refused while any game is running.
- The archive is validated before any write: at most 50,000 members, 4 GiB per member, 32 GiB total, no absolute or `..` paths, no duplicate names, no symlinks or device nodes, and the archive must be ZIP. The data directory may not be a symlink.
- The current `library.json` is copied to `library.before-restore.json` before the archived library replaces it.
- If the backup's manifest timestamp is older than the current library's mtime, restore refuses unless forced (the API `force` flag; the UI asks before any restore and a "force" path exists for older archives).
- Restored settings merge into the restored library state.
- Media, plugins, themes, and extension data restore only entries inside their own prefix, re-validating symlinks after each directory is created.

Plugin archives deliberately exclude the capability credential store (`plugins/credentials/`) and blank password-format plugin setting values. The password values are written back as empty strings so required settings still validate on restore, and the local values are merged back in. See [Library backups](/reference/library-backups/#security-notes).

Backup archives can be inspected from the API (manifest listing); the CLI also offers `--backup --items a,b --keep N` and `--restore-backup <file>`.

Settings also offers an opt-in **weekly automatic backup** (v1.12.0, **Back up the library automatically each week** in Settings > Sessions & Saves): when enabled, the Rust server's hourly maintenance tick runs the backup once seven days have passed since the last automatic backup (a missing or unparsable stamp counts as due). Scheduled backups always keep the newest **4** archives. The **Automatic backups kept** field (`backup_auto_keep`, 1-52) is stored but currently has no effect on scheduled backups, so changing it does not change retention. Archives are identical to manual ones and land in the same `backups/` folder.

### Preview a restore before you restore

Restoring a backup replaces your current library with the one inside it. Before 1.16.0 the only warning was a "Restore this backup?" prompt, so restoring an old backup was a leap of faith.

In **Backups**, choose **Preview changes** next to any backup. OpenBox compares it with your current library and shows the difference before anything happens:

- **Games that would be removed** — in your library now but not in the backup, usually games you added since it was made.
- **Games that would come back** — in the backup but not in your library now, usually games you deleted since.
- **Games that would change** — for each one, exactly which fields differ, with your value and the backup's side by side. A game you marked Beaten since the backup would go back to Playing.
- **Your settings** — a line tells you whether the restore would move them too, because that can change where saves are stored and how emulators are set up. If the backup leaves out saved account keys, it says your current ones are kept.
- **True totals on long lists** — big differences show the real count, such as "showing 200 of 1,340", so a truncated list never looks smaller than it is.

The **Restore** button only appears after a preview has loaded successfully. If the preview cannot be loaded — a damaged archive, say — you get a **Retry** button and no way to restore, so you can never restore a backup without having seen what it does. OpenBox still makes the safety copy of your current library before any restore.

The same data is available from `GET /api/v2/backup/diff`; see [API 1.16 additions](/reference/api/one-sixteen/#restore-preview-1160) for the response shape and [Library backups](/reference/library-backups/#restore-preview-v1160) for the full contract.

## Statistics sync

**Settings** has a **Mounted cloud folder** field (any mounted folder: Syncthing, Dropbox, Nextcloud, Drive, or a local path) and a **Sync statistics now** button. Sync reads and writes `openbox-statistics.json` (format 1) in that folder under a file lock. Per game it merges `play_count` and `playtime_seconds` by maximum, `last_played` by newer timestamp, and resolves progress, rating, and favorite by whoever played last (the side with the newer `last_played` is authoritative; if neither side has played, file freshness decides). The file's `generated_at` timestamp is preserved when the remote was newer, and bumped when local state is newer, so later comparisons stay correct. Deleted local games are not resurrected: games present only in the cloud file are dropped from the merged output. Only games that exist locally are written back.

In the Rust server, statistics sync is manual: press **Sync statistics now** (`POST /api/v2/cloud/sync`) when you want a merge. The Python fallback also runs a merge automatically after each session ends. Configure the same folder on another machine to merge stats there.

## Library catalog sync

Separate from statistics sync, **Settings → Integrations** has an opt-in **library catalog sync** (v1.10.0) that shares catalog metadata — names, platforms, metadata, store IDs, tags — through the same mounted folder. Paths, launch settings, credentials, and statistics never leave the machine. The workflow is explicit: **Preview catalog changes**, resolve any field conflicts, **Apply reviewed changes** (a recovery snapshot is written first), then **Publish local changes** for other machines. See [Library catalog sync](/guides/sessions-saves-and-backups/library-sync/).

## Guides in this section

- [Saves](/guides/sessions-saves-and-backups/saves/) — save discovery, per-game management, and where OpenBox looks.
- [Library backups](/guides/sessions-saves-and-backups/library-backups/) — creating backups, the restore guards, and previewing a restore.
- [Statistics sync](/guides/sessions-saves-and-backups/statistics-sync/) — sharing play time through a mounted folder.
- [Library catalog sync](/guides/sessions-saves-and-backups/library-sync/) — sharing catalog metadata, and what deliberately never leaves the machine.
- [Save Vault](/guides/sessions-saves-and-backups/save-vault/): indexed, SHA-256-verified save snapshots with manual, on-close, and scheduled triggers.
- [Quick Resume and Moments](/guides/sessions-saves-and-backups/quick-resume-moments/) — resuming an emulator session, clips, reels, and the recaps.
- [Activity Center](/guides/sessions-saves-and-backups/activity-center/) — watching background jobs, their progress, and failures.
