---
title: Library backups API reference
description: Selected archive items, limits, rollback files, and restore rules.
---

Whole-library backups are ZIP archives in `backups/` that can include settings, the library, media, plugins, themes, and extension data. This page documents items, limits, rotation, and restore safety. The implementation is Rust, `crates/openbox-sync/src/backup.rs` (the Python `parity_backup.py` is the `OPENBOX_BACKEND=python` fallback). Archives are written in backup format 2; format 1 archives remain readable but are no longer written.

## Archive location and naming

- Directory: `<data_dir>/backups/`.
- Name: `OpenBoxBackup-%Y-%m-%d-%H-%M-%S-%f.zip` (with microsecond timestamp).
- Written via a temp file and `os.replace`, then the directory is fsynced.

## Selectable items

| Key | Archive member |
| --- | --- |
| `settings` | `settings.json` (serialized snapshot of `state["settings"]`) |
| `library` | `library.json` (the full state object) |
| `media` | `media/` (the media directory tree) |
| `plugins` | `plugins/` (installed plugin packages, excluding `plugins/credentials/`) |
| `themes` | `themes/` (user themes) |
| `extension_data` | `extension-data/` |

Every archive contains `manifest.json`:

```json
{
 "items": ["library", "settings"],
 "created": "2026-08-11T12:00:00",
 "redacted_secrets": true,
 "format": 2,
 "app_version": "3.2.0",
 "state_schema": 7,
 "library_id": "lib-...",
 "created_by": "openbox",
 "encryption": "none",
 "files": [
  {"name": "settings.json", "size": 1234, "mode": "0600", "sha256": "..."}
 ]
}
```

Format 2 manifests carry `format`, `app_version`, `state_schema`, `library_id`, `created_by`, `encryption`, and a `files` list with the size, mode, and SHA-256 of every archived member, which restore verifies. Format 1 manifests have only `items`, `created`, and `redacted_secrets`.

When no items are given, or the list is empty, the default is `["library", "settings"]` (also used by the CLI `--backup`). A list whose entries are all unknown raises `"Select at least one backup item."`; unknown names mixed with known ones are ignored. Item names are case-folded and deduplicated. Backups redact sensitive API keys and passwords from the archived settings. On restore, redacted values are remerged only from a `<data_dir>/settings.json` sidecar file, which a normal install does not have (settings live inside `library.json`), so in practice redacted credentials restore as empty and must be re-entered after a restore. Keep that in mind before treating a backup as a full credential copy.

### Plugin state in backups

Two plugin secrets never enter a backup:

- The capability credential store, `<data>/plugins/credentials/` (one `<plugin-id>.json` per plugin, mode `0600`), is skipped entirely when `plugins` is archived. Credentials are local-only by design, like a device keychain.
- `plugins-state.json` is redacted: every setting whose manifest field declares `"format": "password"` is written as an empty string, so a required setting still validates on restore. On restore those blanks are merged back from your current local values, so a restore does not wipe a stored plugin secret. If the installed package cannot be read, its settings are copied unchanged rather than guessing which values are secret.

## Limits

| Limit | Value |
| --- | --- |
| Members | 50,000 (`MAX_BACKUP_MEMBERS`) |
| Member size | 4 GiB (`MAX_BACKUP_MEMBER_BYTES`) |
| Total expanded size | 32 GiB (`MAX_BACKUP_TOTAL_BYTES`) |

These caps are enforced when reading an archive back (restore, diff, and manifest verification), not when creating one: creating a backup from a media tree over the caps succeeds, and the resulting archive then refuses to restore. Symlinks anywhere in the backup sources raise `"Backup source is a symlink: ..."` / `"Backup source contains a symlink: ..."`.

## Rotation

`rotate_backups(folder, keep)` keeps the newest `keep` archives and deletes the rest. `keep` must be at least 1 (`"Backup retention must be at least 1."`). The API `POST /api/v2/backup/create` accepts `keep` (default 0 = no rotation).

## Restore rules

`restore_backup` refuses unsafe and surprising restores:

1. Refuses while any game is running: `"Close running games before restoring a backup."` (same check on create).
2. The data directory must not be a symlink.
3. Every member is validated before any write: no empty names, NUL bytes, absolute paths, `..`, duplicates, or symlink/device modes; member and total caps apply.
4. The archive must decode; a non-ZIP file raises `"Backup archive is invalid."`; a bad manifest raises `"Backup manifest is invalid."`
5. **Stale-backup guard**: when restoring `library` and the archive's `created` time is older than the current `library.json` modification time, restore is refused unless `force: true`: `"This backup is older than the current library. Pass force=True to restore it anyway."`
6. When `library` is restored, the current `library.json` is copied to `library.before-restore.json` first, and archived `settings.json` values are merged into the restored library's settings (so settings always come back with the library).
7. `media`/`plugins`/`themes`/`extension_data` members are written under the data directory with mode `0o600`, rejecting symlink destinations before and after intermediate `mkdir`s.

The CLI form is `openbox --web --backup [--items a,b] [--keep <n>]` for creation and `openbox --web --restore-backup <archive>` for restore (`openbox-server` with the same flags works too). Plain `openbox --backup` never reaches the server. `--keep <n>` rotates after creation, keeping the newest `n` archives; omitted or `0` means no rotation. The CLI accepts any readable archive path; the API/UI restore restricts the path to the data directory or `backups/`.

## Listing and inspection

`GET /api/v2/backups` lists archives newest first with `name`, `path`, `size`, `created` and `items` from the manifest, and `invalid: true` when the ZIP or manifest cannot be read. `GET /api/v2/backup/manifest` returns the six selectable item keys.

## Backup diff (v1.7.2+)

`GET /api/v2/backup/diff?archive=<name>` compares the current library against a backup archive without restoring it. Returns:

- `added`: game IDs present in the current library but not in the backup.
- `removed`: game IDs present in the backup but not in the current library.
- `changed`: game IDs present in both but with differing fields.
- `settings_changed`: boolean indicating whether app settings differ.
- `summary`: counts (`added`, `removed`, `changed`).

A missing `archive` parameter returns `400`, an archive that does not exist returns `404`, and an unreadable or invalid archive returns `400`. This is useful for reviewing what changed since a backup before deciding whether to restore.

### Restore preview (v1.16.0+)

The three flat lists above are named relative to the **current library**, which is the 1.7.2 contract. Alongside them, the same response carries a `restore` block named from the point of view of someone about to restore — the only block the UI reads:

- `restore.will_remove`: games you have now that the backup lacks. What a restore would delete.
- `restore.will_add`: games in the backup that you no longer have. What a restore would bring back.
- `restore.will_change`: games in both whose fields differ, each row carrying per-field `from` / `to` (a game you marked Beaten since the backup would go back to Playing).

Each of the three is `{"total": <true count>, "truncated": <bool>, "rows": [...]}` and rows include display names, so a long difference can be capped for transport without understating the number.

Settings are reported as an object: `settings.restored` is what a restore would act on, `settings.present` is what the archive physically holds, and `settings.would_change` is the question the UI asks — would this restore move my settings? It can be `false` while `settings.differs` is `true`, because a library-only backup can differ without the restore being able to act on it. `truncated` names which list lost rows.

In the Backups dialog this renders as **Preview changes**: the Restore button is built only from a successful diff, and a failed diff offers a retry and no way to restore, so a restore can never happen unseen. See [Sessions, saves, and backups](/guides/sessions-saves-and-backups/#preview-a-restore-before-you-restore).

## Security notes

- Restoring `library` replaces your current library (after the automatic `library.before-restore.json` copy). Keep both copies safe.
- Media restores bump the media epoch so the UI refreshes artwork URLs.
- Archives contain exported library data and local paths; treat them as sensitive.

## Related

- [API saves and operations](/reference/api/saves-and-operations/) for the backup routes
- [Save archives](/reference/save-archives/) for per-game save backups
- [Data and recovery](/reference/data-and-recovery/) for the state store
