---
title: Library backups
description: Create, rotate, and restore whole-library backup archives.
---

The **Backup** dialog (Tools → Backup) creates whole-library ZIP archives under `<data-dir>/backups/` named `OpenBoxBackup-%Y-%m-%d-%H-%M-%S-%f.zip`. Each archive contains a manifest plus any of: settings, library, media, plugins, themes, and extension data. The Gameyfin password, the OBS WebSocket password, the per-provider integration tokens (IGDB, ScreenScraper, SteamGridDB, Gameyfin, RetroAchievements), and webhook secrets are redacted from export and safely preserved on restore.

## Create a backup

1. Open **Tools → Backup**.
2. Click **Create backup**. The dialog has no item picker and no rotation control: every archive holds the library, settings, media, plugins, and themes, and the newest 7 archives are kept.
3. Backup and restore are refused while any game is running.

`extension_data` can only be selected through the API or the CLI (`--backup --items ...,extension_data`). When `items` is omitted, the API and the CLI default to library + settings; the API's `keep` default is 0 (no rotation), while **Create backup** uses 7.

The CLI form is:

```bash
openbox-server --backup --items library,settings,media
```

The archive is written via a temp file and `os.replace`, then the directory is fsynced. If you include `plugins`, the archive stores the installed packages and the plugin state file but **not** the capability credential store, and password-format plugin settings are blanked. Local password values are merged back when that archive is restored, so a backup cannot leak a plugin secret or erase one on restore. The other redacted values — the Gameyfin and OBS WebSocket passwords, the per-provider integration tokens, and webhook secrets — are handled the same way: stripped from the archive, merged back from your local copy on restore.

### Scheduled automatic backups (v1.12.0)

Settings can run the same engine on a weekly schedule: enable **Back up the library automatically each week** (Settings > Sessions & Saves), and the Rust server's hourly maintenance tick runs the backup once seven days have passed since `last_auto_backup` (a missing or unparsable stamp counts as due). Scheduled backups always keep the newest **4** archives. The **Automatic backups kept** field (`backup_auto_keep`, 1-52, default 4) is stored but currently has no effect on scheduled backups. The automatic backup covers the library, settings, media, plugins, and themes, never extension data. Automatic archives are byte-identical to a manual backup in the default format 2, so the restore path below applies unchanged.

### Backup format 2 (2.0)

Current releases write backups in **format 2 only**. Format 2 records a SHA-256 hash for every archive member, and restore validates every member's hash and refuses a corrupt member or a member the manifest does not list (`BACKUP_FORMAT_UNSUPPORTED` on an archive format this build cannot read) before writing anything. Format 1 archives still restore, but a new format 1 write returns `410 BACKUP_FORMAT_RETIRED`; use a 2.0.x build if you need a 1.19-compatible export. Save Vault snapshots are not in `BACKUP_ITEMS`; copy `<data-dir>/save-vault/` separately.

## Restore a backup

Restore is guarded at every step:

1. Refused while any game is running.
2. The data directory must not be a symlink.
3. Every member is validated before any write: no empty names, NUL bytes, absolute paths, `..`, duplicates, or symlink/device modes; member cap 4 GiB, total cap 32 GiB.
4. The archive must decode; a non-ZIP raises `"Backup archive is invalid."`, a bad manifest `"Backup manifest is invalid."`
5. **Stale-backup guard**: when restoring `library`, if the archive's `created` time is older than the current `library.json` modification time, restore is refused unless forced: `"This backup is older than the current library. Pass force=True to restore it anyway."` The UI asks before any restore and offers a force path for older archives.
6. When `library` is restored, the current `library.json` is copied to `library.before-restore.json` first, and archived `settings.json` values are merged into the restored library's settings.
7. `media`/`plugins`/`themes`/`extension_data` members are written under the data directory with mode `0o600`, rejecting symlink destinations before and after intermediate `mkdir`s.

The CLI form is `openbox-server --restore-backup <archive>` (plain `openbox --backup` does not reach the server; `openbox --web --backup ...` also works). The CLI accepts any readable archive path; the API/UI restore additionally restricts the path to the data directory or `backups/`.

## Inspect backups

`GET /api/v2/backups` lists archives newest first with `name`, `path`, `size`, `created`, `items`, and `invalid: true` when the archive or manifest cannot be read. `GET /api/v2/backup/manifest` returns the six selectable item keys.

## Troubleshooting

| Problem | Cause / fix |
| --- | --- |
| `"Close running games before creating a backup."` | A game session is active; close games first (**Running now** > **Running Games**). |
| `"This backup is older than the current library. Pass force=True to restore it anyway."` | The archive predates the current library. Only force when you intentionally want the older state; the current library is saved to `library.before-restore.json` first. |
| `"Backup archive is invalid."` / `"Backup manifest is invalid."` | Not a ZIP or missing manifest. Only `OpenBoxBackup-*.zip` archives inside the data directory or `backups/` are accepted. |
| Restore fails on a symlink | Restore refuses symlinks anywhere in the archive or destination; re-create the archive from non-symlinked sources. |

## See also

- [Data and recovery](/reference/data-and-recovery/), the state store and `.bak` recovery
- [Save archives](/reference/save-archives/), per-game save backups
- [Library backups API reference](/reference/library-backups/), full archive contract and limits
