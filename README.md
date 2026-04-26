# Dropik — Release Artifacts

Windows installers and auto-update metadata for **Dropik**, a Vinted listing automation tool for power resellers.

> Source code lives in a separate private repository. This repo only contains build artifacts published automatically by CI.

---

## Installation (Windows)

1. Open the [latest release](https://github.com/xvvcs/dropik-releases/releases/latest).
2. Download the installer for your CPU architecture:
   - **x64** (most machines): `Dropik-Setup-X.Y.Z-x64.exe`
   - **arm64** (Surface Pro X, Snapdragon laptops): `Dropik-Setup-X.Y.Z-arm64.exe`
3. Run the installer.
4. On first launch:
   - Sign in with the Google account that owns your Vinted-bound Drive folders.
   - Paste your **license key** when prompted.
   - Paste your **Gemini API key** in Settings → AI.

> ⚠️ Windows SmartScreen may flag the installer the first time because the build is not yet code-signed.
> Click **More info → Run anyway**. Code signing will be added before public release.

---

## Auto-updates

The app polls this repository at startup and in the background. When a new release is published here:

1. The new build downloads silently.
2. A toast appears in the bottom-left: *"Update ready — restart to apply."*
3. Restart Dropik to install. No manual download needed.

---

## System requirements

| | |
|---|---|
| OS | Windows 10 (build 1809+) or Windows 11 |
| Architecture | x64 or arm64 |
| Disk | ~500 MB free |
| RAM | 4 GB minimum, 8 GB recommended |
| Network | Internet access required (Google Drive + Gemini API) |
| Accounts | Google account with Drive access · Dropik license key · Gemini API key (BYOK) |

---

## Versioning

Releases follow [Semantic Versioning](https://semver.org/). Pre-1.0 builds are tagged as prereleases.

| Tag pattern | Meaning |
|---|---|
| `v0.x.y` | Pre-release / MVP. Expect breaking changes between minors. |
| `v1.x.y` | Public release. Backwards-compatible within a major. |

---

## Support

For bug reports, license key requests, or questions:

- **Direct contact** — reach out to the maintainer through your existing channel.
- **Do not file public issues here.** This repository is artifacts-only.

---

## For maintainers

**Do not commit anything here manually.** All artifacts are produced by GitHub Actions in the source repository and published via `electron-builder` + `electron-updater`. Hand-edited files in `releases/` will break auto-update integrity (`latest.yml` SHA-512 mismatch).

Releases are cut by pushing a `v*.*.*` tag to the source repository, which triggers `.github/workflows/release.yml` → builds → publishes here.
