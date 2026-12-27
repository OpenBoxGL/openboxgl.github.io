---
title: Updating
description: Update OpenBoxGL to 3.2.0, migrate a library from 2.x or 1.x, and understand the package boundaries.
---

OpenBoxGL 3.2.0 (published 2026-12-26) ships the Rust `openbox-server` with no bundled Python. The in-app update **check** works on every platform, but the verified **install** step is implemented for the AppImage only. Windows and macOS install a new release by running the new release's installer. Flatpak, source, and system installs follow their own package or source workflow.

## Upgrading to 3.2

3.2.0 is a drop-in install over 3.1.0, 3.0.0, 2.1, or 2.0: library schema 7, backup format 2, sync format 3, and `/api/v2` are unchanged, so there is zero migration and zero re-scraping. Quit OpenBox first and confirm no game session is active, install 3.2.0 over the existing copy, then start it. `GET /api/v2/version` reports `version` 3.2.0, `api_version` 2, `state_schema` 7, `plugin_api_version` 2, `backup_format` 2, `sync_format` 3, and `runtime: "rust"`.

Caveats that are new or newly effective in 3.2:

- **Legacy RetroArch state templates are refused.** A local emulator override or older definition pack whose `state.template` / `state.capture` still contains `-s {state_path}` fails before launch with a `400`. Update the override to the bundled `--appendconfig {state_config}` form, or roll back the definition pack under Tools > Emulators > Emulator definitions. Rolling back the app and rolling back the emulator-definition pack are separate operations; doing one does not do the other.
- **On-close save protection runs natively.** Configured Save Vault snapshots (`save_vault_on_close`) and ZIP save backups (`backup_on_close`) both run in `openbox-server` on a clean session exit in 3.2; in 3.1.0 the Rust server did not run them. If both switches are on under Settings > Sessions & Saves, both formats are written and use twice the disk space, so leave on only the method you want.
- **Capture files live in the data directory.** Quick Resume checkpoints are under `<data-dir>/resume_states/` and Save Vault snapshots under `<data-dir>/save-vault/`. Neither is part of a library backup; copy those folders separately if you need them off-machine.
- **Rollback differs by platform.** The AppImage updater keeps a `.previous.AppImage` and the Windows installer keeps `share\openbox.previous`. The macOS installer deletes the old `OpenBox.app` and keeps no previous copy, so rolling back on macOS means re-running the older release's `install-macos.sh --replace`. Downgrading the app never requires touching live save folders, `resume_states/`, or `save-vault/`.

Coming from 1.19 or earlier, the 3.0 breaks below still apply before 3.2 will open your library. The historical detail is in [Upgrading to OpenBox 3.0](/upgrading-3-0/).

## Coming from 1.x: breaks that still apply

3.2 keeps library schema 7, backup format 2, sync format 3, and `/api/v2`. A 2.0, 2.1, 3.0, or 3.1 library opens without migration. The breaks run the other way: 3.2 will not boot a schema 6 file, will not run a v1 plugin, will not roll a library back, and will not start on Python 3.10.

### Before you upgrade

- **If the library is still schema 6** (a 1.19 library that 2.1 has not opened yet): quit OpenBox, then either run `openbox --migrate-library` on 3.2 or open the library once on 2.1 before you install 3.2. Startup does not upgrade it. The command keeps `library.v6.backup.json`.
- **If the library is schema 1 through 5:** open it on OpenBox 2.1 first, then install 3.2 directly. 3.2 migrates schema 6 only and does not rewrite an older file.
- **If a plugin omits `api_version` or still says `1`:** set `"api_version": 2` and follow the [plugin reference](/reference/plugins/). 3.2 does not run the v1 runner; the manifest fails with `PLUGIN_API_RETIRED`.
- **If you run from source on Python 3.10:** install Python 3.11 or newer before you start the fallback. The Rust server itself needs no Python.
- **If you still need `openbox --rollback-library`:** that command is gone since 3.0. OpenBox 2.1.0 is the last build that restores `library.v6.backup.json`. Current builds do not delete a backup that is already on disk.

### Upgrade

1. Quit OpenBox.
2. If the library is older than schema 7, migrate it as described above. A schema 7 library needs no migration.
3. Install 3.2.0 over 2.1, or over an older build after the library is schema 7.
4. Start OpenBox. `GET /api/v2/version` reports `version` 3.2.0, `api_version` 2, `state_schema` 7, `plugin_api_version` 2, `backup_format` 2, `sync_format` 3, and `runtime: "rust"`.

### What did not change

- Library schema 7, the required envelope, and backup format 2 (format 1 is still read).
- Sync format 3.
- The public API at `/api/v2` and the host channel at `/api/host`.
- The SQLite read model: it is still a projection. Deleting `sqlite_readmodel.db` loses nothing.
- The AppImage glibc floor (`GLIBC_2.35` on Ubuntu 22.04).

### What you cannot do in 3.2

- Roll the library back to the v6 copy. Use OpenBox 2.1.0 if you still have `library.v6.backup.json` and need that restore.
- Start the Python fallback on Python 3.10.
- Load a plugin whose manifest is missing `api_version` or sets it to 1.

## Upgrading from 2.0 or 2.1

2.1 installs over 2.0 and makes the 2.0 contracts permanent: the public API is `/api/v2` only, the `/api/v1` bridge and unversioned `/api/*` aliases are gone, backups write format 2 only, and the media checksum toggle takes effect. 3.2.0 installs over 2.1 (and over 2.0, 3.0, and 3.1) with no library migration.

If you are coming from 2.0, note that 2.0's `/api/v1` bridge and 1.19-compatible backup export are not available in 2.1 or later. Format 1 backups still restore; new format 1 writes return `BACKUP_FORMAT_RETIRED`.

## Upgrading from 1.19.x

1.19.x uses schema 6. 2.0 and 2.1 migrated it on first start; 3.2 does not. Before installing 3.2, either:

- open the library once on OpenBox 2.1, or
- install 3.2 and run `openbox --migrate-library` before starting the app.

The migration keeps `library.v6.backup.json` and writes `migration-report.json`. The `migration-in-progress.json` marker exists only while the migration runs and is removed when it finishes, so its absence afterwards is normal. A schema 6 library opened by 3.2 without migration raises `STATE_SCHEMA_TOO_OLD` and is left unchanged.

## Upgrading from 1.18.x or earlier

1.19.0 and 1.19.1 install over any 1.18.x release. No v1 API route is removed or changed, and the library schema stays at version 6, so an existing library opens without a re-import. There is no data migration. The macOS app bundle is the one new install type.

Schema 1 through 5 libraries must be opened once on OpenBox 2.1, after which 3.2.0 installs directly. 3.2 migrates schema 6 only.

## Which installs get the built-in updater

| Installation | Update check | How to install the update |
| --- | --- | --- |
| AppImage | Built-in | Settings > Check for updates, then Install verified update |
| Windows portable | Built-in check | Extract the new release zip and re-run its `install.ps1` |
| macOS app bundle | Built-in check | Re-run the new release's `install-macos.sh --replace` |
| Flatpak | Built-in check | Install the new bundle or rebuild the manifest |
| Source | Built-in check | `git pull`, rebuild with `cargo build --release --locked -p openbox-cli`, then restart |
| System install (`sudo make install`) | Built-in check | `git pull`, `make build-rust`, then `sudo make install` again |

The Rust updater's install step runs only when `APPIMAGE` is set; the check itself works on every install type above. On Windows it returns "Automatic updates require an installed OpenBox copy."; on macOS it returns "Automatic updates require the OpenBox.app bundle." The check itself still reports the release channel on those platforms, and the manual installer path is the supported update route.

## How the AppImage update works

When you click **Check for updates** in Settings, OpenBoxGL queries the GitHub releases API for the latest release of `vindeckyy/OpenBoxGL` and compares versions:

1. **Version comparison.** The tag must be newer than the running version. Pre-release and build-suffixed tags (`-beta`, `+build`) are never offered as updates, even when their version number is higher.
2. **Asset verification.** The update is only offered when the release ships the AppImage asset matching the running architecture (`OpenBox-x86_64.AppImage` or `OpenBox-aarch64.AppImage`) from the trusted `https://github.com/vindeckyy/OpenBoxGL/releases/download/` prefix, a SHA-256 checksum is available, and an Ed25519 release signature (the `.sig` asset) is present. A release missing any of the three is rejected instead of downloaded.
3. **Signature verification.** Before anything is downloaded, the Ed25519 signature is verified against the production public key. An on-disk `openbox-release.pub` under the app root is used when present; the copy embedded in the Rust binary is the fallback. The `.sig` asset is a JSON contract (`{"algorithm": "ed25519", "digest_algorithm": "sha256", "digest": "<64 hex>", "signature": "<base64, 64 bytes>"}`) and any deviation rejects the update.
4. **Checksummed download.** The new AppImage downloads to a staging file beside the current one with a 512 MiB cap. The download fails if the computed SHA-256 does not match the release's checksum.
5. **Swap with rollback.** The install destination is resolved through symlinks first, so a symlinked AppImage path replaces the real file rather than the link. The staged file is made executable (mode `0755`), any existing rollback copy is removed, the current AppImage is renamed to `<stem>.previous.AppImage` beside it (for the standard name, `OpenBox-x86_64.previous.AppImage`), then the new file is renamed into place and the install directory is fsynced. If the rename fails, the previous file is restored and the update reports the error.

That is why the Settings dialog says "The current AppImage will be retained as a backup" before you confirm: the `<stem>.previous.AppImage` file is the rollback copy, not a leftover. Each update replaces the rollback copy from the update before it.

### What you see

- **Update status line** in Settings shows the running version and an install label: `· AppImage` for an AppImage, or `· source checkout` otherwise.
- After a successful install, the status line reports the installed version and the backup path. **You must restart OpenBoxGL to use the update**; the running process still executes the old file.
- The desktop entry does not change because it points at the same path; only the file contents at that path were replaced.

## Windows and macOS updates

Run the new release's installer:

- **Windows:** download `OpenBox-x86_64-windows.zip` or `OpenBox-arm64-windows.zip`, extract it, and run `powershell -ExecutionPolicy Bypass -File .\OpenBox\scripts\install.ps1 -Tag "v3.2.0"` from the extracted tree. The bare script path can fail under the default PowerShell execution policy, and the standalone `install.ps1` release asset cannot install on its own: it needs the verifier at `app\updates.py` in the extracted tree (or a source checkout) and never downloads it. The installer verifies the archive, keeps the previous runtime at `share\openbox.previous`, and updates the Start Menu shortcut and `openbox://` handler.
- **macOS:** download only `install-macos.sh` from the new release, then run `OPENBOX_RELEASE_TAG="v3.2.0" bash install-macos.sh --replace`. The installer fetches `OpenBox-macos.zip` and its checksum and signature itself, verifies the bundle, deletes the old `OpenBox.app`, and installs the new one in `~/Applications`. No previous copy is kept.

Both installers need Python 3.11 or newer to run the release verifier. The installed application does not need Python.

## Common failures and recovery

<Callout type="tip" title="The rollback file is your safety net">
Every successful AppImage update renames the current file to `<stem>.previous.AppImage` beside it before swapping in the new one, replacing any rollback copy from an earlier update. If the new build will not start, the previous version is sitting right next to it.
</Callout>

### "Automatic updates require the OpenBox AppImage"

The app is not running from an AppImage. This is expected for Flatpak, source, and system installs; update those through their own workflow above.

### "Automatic updates require an installed OpenBox copy" / "require the OpenBox.app bundle"

The verified install step is AppImage-only, and on macOS it returns that error even when the app bundle is present. Use the Windows installer from the extracted release zip, or `install-macos.sh --replace` on macOS.

### Windows: the installer cannot verify the release

Install Python 3.11+ (or set `OPENBOX_PYTHON`), and run the installer from the extracted release so the verifier is at `OpenBox\app\updates.py` (`..\app\updates.py` from the `scripts\` folder). The standalone `install.ps1` asset dies without that file, because the verifier is the trust anchor and is never downloaded.

### macOS: the installer cannot replace `OpenBox.app`

Quit OpenBox, make sure the destination folder is one you own and can write to (`~/Applications` by default, or the folder named by `OPENBOX_INSTALL_DIR`), then run `install-macos.sh --replace` again. There is no in-app install step on macOS to fall back to.

### "GitHub releases request failed (4xx) or Could not reach GitHub releases"

No network, GitHub unreachable, or the API rate limit was hit. The update check is read-only and never modifies anything, so retry later. If you run many installs from one IP, set `GITHUB_TOKEN`, `GH_TOKEN`, or `OPENBOX_GITHUB_TOKEN` in the process environment, or in a `.env` file in a discovered location (the data directory or its parent, your home folder, the OS config or data root for OpenBox, or the file named by `OPENBOX_ENV_FILE`), so the request authenticates against the higher API limit. On Linux and macOS the `.env` file must be owner-only (mode `0600`) or it is ignored. Restart OpenBox after editing `.env`; it is read once at startup. The token is used only for this request.

### "The release checksum is unavailable" / "The release is missing a SHA-256 checksum"

The latest release lacks a verified asset or checksum. Nothing is downloaded; report the release to the maintainers rather than bypassing the check.

### Update installed but the app still shows the old version

Restart OpenBoxGL. The new file only takes effect on the next launch. If it still shows old behavior after a restart, you are likely running a different file than the one that was updated.

### The new AppImage will not start

The previous version is intact at `<stem>.previous.AppImage` in the same directory. For the standard x86_64 name:

```bash
mv OpenBox-x86_64.previous.AppImage OpenBox-x86_64.AppImage
chmod +x OpenBox-x86_64.AppImage
```

Then report the failure with the diagnostic log (Settings > Advanced > Copy diagnostic log), which redacts tokens and passwords but can include game names and file paths.

## Data safety during updates

The updater and installers replace only the installed AppImage, Windows tree, or macOS app bundle. Your library, media, backups, themes, and settings live in the data directory (`~/.local/share/openbox-game-launcher` on Linux, `%LOCALAPPDATA%\openbox-game-launcher` on Windows, `~/Library/Application Support/openbox-game-launcher` on macOS, or `OPENBOX_DATA_DIR`) and are not part of the update, as long as `OPENBOX_DATA_DIR` does not point inside the install tree being replaced. With the default locations, moving, replacing, or deleting the installed app does not touch them.

Keep a library backup before major changes, and definitely before any rollback dance: [Library backups](/reference/library-backups/) and [Data and recovery](/reference/data-and-recovery/) cover both. Save Vault snapshots live under `<data-dir>/save-vault/` and Quick Resume checkpoints under `<data-dir>/resume_states/`; neither is part of a library backup, so copy those folders separately if you need them off-machine.

## Related pages

- [Installation](/install/)
- [Getting started](/getting-started/)
- [Interfaces and data](/interfaces-and-data/)
- [Troubleshooting](/guides/troubleshooting/)
