---
title: Enterprise
description: License, signing, and verification for production use.
---

# Enterprise

Use this page when you need to verify what you are running.

## License

OpenBox Game Launcher is released under GNU Affero General Public License v3.0. Source is at [vindeckyy/OpenBoxGL](https://github.com/vindeckyy/OpenBoxGL) and the full text is at [LICENSE](https://github.com/vindeckyy/OpenBoxGL/blob/master/LICENSE). Trademark references to LaunchBox, Steam, Heroic, Lutris, RetroArch, and other third party products are used for compatibility description only. See [Legal and trademarks](/policies/legal-and-trademarks/) and [Disclaimer](https://github.com/vindeckyy/OpenBoxGL/blob/master/docs/DISCLAIMER.md).

## Signed releases

Every release is signed with Ed25519. On Linux the installer selects the matching AppImage architecture and verifies the release against a pinned public key and a published SHA-256 checksum. On Windows `install.ps1` runs the same trust ladder: it fetches `openbox-release.pub` and checks its SHA-256 against a pinned bootstrap anchor (unless `-PublicKeyPath` is given), then verifies the archive's `.sha256` sidecar and its Ed25519 `.sig` before extracting. The standalone `install.ps1` release asset cannot do this on its own: it must run from the extracted release zip or a source checkout, because the Ed25519 verifier at `app\updates.py` is its trust anchor and is never downloaded, and that verifier needs Python 3.11 or newer. Windows installs land under `%LOCALAPPDATA%\OpenBox` by default (`-InstallDir` or `OPENBOX_INSTALL_DIR` overrides it), with the previous tree kept at `<InstallDir>\share\openbox.previous` for rollback.

On macOS, the signed universal app bundle is verified by `install-macos.sh` against the same pinned key, SHA-256 checksum, and Ed25519 signature, before anything is installed. There is no in-app install step on macOS; upgrading means re-running `install-macos.sh --replace`, which deletes the old bundle and keeps no previous copy. The bundle is ad-hoc signed and not notarized, so macOS asks you to allow it on first launch.

| Artifact | What it is | Where to find it |
| --- | --- | --- |
| `OpenBox-x86_64.AppImage` | x86_64 release binary | [Releases](https://github.com/vindeckyy/OpenBoxGL/releases/latest) |
| `OpenBox-x86_64.AppImage.sig` | x86_64 Ed25519 signature | Same release assets |
| `OpenBox-aarch64.AppImage` | aarch64 release binary | Same release assets |
| `OpenBox-aarch64.AppImage.sig` | aarch64 Ed25519 signature | Same release assets |
| `OpenBox-x86_64-windows.zip` | x86_64 Windows portable source tree under one `OpenBox/` folder | [Releases](https://github.com/vindeckyy/OpenBoxGL/releases/latest) |
| `OpenBox-x86_64-windows.zip.sig` | Windows archive Ed25519 signature | Same release assets |
| `OpenBox-x86_64-windows.zip.sha256` | Windows archive SHA-256 checksum | Same release assets |
| `OpenBox-x86_64-windows-native-host.exe` | x86_64 WebView2 window host, the same binary the zip carries (with `.sha256` and `.sig`) | Same release assets |
| `OpenBox-arm64-windows.zip` | ARM64 Windows portable source tree under one `OpenBox/` folder | Same release assets |
| `OpenBox-arm64-windows.zip.sig` | ARM64 Windows archive Ed25519 signature | Same release assets |
| `OpenBox-arm64-windows.zip.sha256` | ARM64 Windows archive SHA-256 checksum | Same release assets |
| `OpenBox-arm64-windows-native-host.exe` | ARM64 WebView2 window host, the same binary the ARM64 zip carries (with `.sha256` and `.sig`) | Same release assets |
| `OpenBox-x86_64.AppImage.zsync` and `OpenBox-aarch64.AppImage.zsync` | zsync delta-update metadata for the AppImages | Same release assets |
| `OpenBox-macos.zip` | Universal macOS app bundle (arm64 and x86_64), ad-hoc signed | [Releases](https://github.com/vindeckyy/OpenBoxGL/releases/latest) |
| `OpenBox-macos.zip.sha256` | macOS bundle SHA-256 checksum | Same release assets |
| `OpenBox-macos.zip.sig` | macOS bundle Ed25519 signature | Same release assets |
| `openbox-release.pub` | Pinned public key | Same release assets and the application repository; pinned by SHA-256 in `scripts/install.sh` and in the bootstrap anchor of `scripts/install.ps1` |
| `OpenBox-x86_64.AppImage.sha256` and `OpenBox-aarch64.AppImage.sha256` | Architecture-specific SHA-256 checksums | Same release assets |
| `OpenBox-<version>-sbom.json`, the arch-suffixed SBOMs (including `-arm64-windows`), and `OpenBox-<version>-macos-sbom.json` | CycloneDX 1.4 SBOMs | Same release assets |
| `OpenBox-x86_64.flatpak` | x86_64 Flatpak bundle | Same release assets |
| `install.sh` | Cryptographically verified Linux installer | Same release assets |
| `install.ps1` | Windows installer (PowerShell 5.1). Verifies the release through `app\updates.py`, so it only runs from the extracted release zip or a source checkout and needs Python 3.11 or newer | Same release assets |
| `install-macos.sh` | Cryptographically verified macOS installer (bash) | Same release assets |
| `verify_release.py` | Standard-library release signature verifier that `install-macos.sh` runs | Same release assets |

Verify path: on Linux, download the AppImage matching your architecture, its `.sig` and `.sha256`, and the `openbox-release.pub` you pin, then run the installer with `OPENBOX_RELEASE_TAG="v3.2.0"` as shown in [Downloads](/downloads/). The installer refuses a release when the key, checksum, or signature does not match. On Windows, download the archive for your architecture (`OpenBox-x86_64-windows.zip` or `OpenBox-arm64-windows.zip`), extract it, and run `powershell -ExecutionPolicy Bypass -File .\OpenBox\scripts\install.ps1 -Tag "v3.2.0"` from the extracted tree, which applies the same key-pin, checksum, and signature checks before extracting; the standalone `install.ps1` asset alone cannot install, because it needs `app\updates.py` from the extracted tree and Python 3.11 or newer to run it. On macOS, download `install-macos.sh` and run it with the tag pinned (`OPENBOX_RELEASE_TAG="v3.2.0" bash install-macos.sh --replace` to upgrade); it fetches `OpenBox-macos.zip` and applies the same checks before it installs. The uninstaller is not a standalone release asset: it ships **inside** the zip and the installed tree, so it is run from the install at `scripts\uninstall.ps1` (for a default install, `%LOCALAPPDATA%\OpenBox\share\openbox\scripts\uninstall.ps1`); it removes exactly what the installer created and never touches your library. See [Updating](/updating/) for architecture-matched rollback, [Windows](/windows/) for the platform guide, and [macOS](/macos/) for the app bundle.

## Build and CI

| Signal | Where to check |
| --- | --- |
| CI on push, pull request, and weekly | [Actions](https://github.com/vindeckyy/OpenBoxGL/actions) (Linux jobs, `windows-latest`, the informational `windows-11-arm` job, and the `macos-15`/`macos-15-intel` matrix) |
| Lint, type, and test gates | `make check` and `scripts/check_tests.py` |
| Release verification | `tests/test_release_signing.py` |

The shipped application is the Rust `openbox-server` with a pinned Cargo lockfile and no bundled Python runtime. The Python fallback (`OPENBOX_BACKEND=python`) uses only the standard library and Python 3.11+. Build tooling is described in [Project and policies](/project/contributing/).

## Data and privacy

Library data is local JSON at `~/.local/share/openbox-game-launcher/library.json` on Linux, `%LOCALAPPDATA%\openbox-game-launcher\library.json` on Windows, or `~/Library/Application Support/openbox-game-launcher/library.json` on macOS. Set `OPENBOX_DATA_DIR` before launch to relocate it on any platform. The server binds to `127.0.0.1` on a random port, requires a per launch token on every API request, and never listens on the network. No account, no vendor-hosted cloud, no telemetry. Local mounted-folder statistics and catalog synchronization remain opt-in. See [Interfaces and data](/interfaces-and-data/), [Data and recovery](/reference/data-and-recovery/), and [Privacy](/policies/privacy/).

## Support and notices

- Bug report: [Bug report template](https://github.com/vindeckyy/OpenBoxGL/issues/new?template=bug_report.yml)
- Feature request: [Feature request template](https://github.com/vindeckyy/OpenBoxGL/issues/new?template=feature_request.yml)
- Security: see [Security](/policies/security/), do not file public issues for sensitive reports.
- Copyright or trademark: see [DMCA](/policies/dmca/) and [Legal and trademarks](/policies/legal-and-trademarks/). Do not post notices in public issues.

## Related pages

- [Downloads](/downloads/): every install method and its verify step.
- [Compare](/compare/): how OpenBox lines up against LaunchBox.
- [Showcase](/showcase/): what the interface looks like in use.
