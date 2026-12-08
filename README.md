# YouTube Music Pro — Official Releases

Official release distribution repository for **YouTube Music Pro** (native Tauri v2 + Rust clients for **Windows x64** and **Android**).

Every release tag (`vX.Y.Z`) publishes three canonical assets plus a verified `SHA256SUMS.txt` manifest:

| Platform | Asset | Notes |
| --- | --- | --- |
| Windows (x64) | `YouTubeMusicPro-windows-x64-setup.exe` | NSIS installer (~2.3 MB) — used by the in-app Windows Auto-Updater |
| Android (Phones — `arm64-v8a`) | `YouTubeMusicPro-android-arm64.apk` | Lean single-ABI signed release APK (~8.6 MB, recommended for Moto G / modern 64-bit phones) |
| Android (Universal) | `YouTubeMusicPro-android-universal.apk` | Dual-ABI (`arm64-v8a` + `x86_64`) signed release APK for emulators & x86_64 devices |
| Integrity Manifest | `SHA256SUMS.txt` | Standard lowercase SHA-256 checksums verified automatically before Windows updates run |

---

## Windows Auto-Update

YouTube Music Pro for Windows includes a built-in GitHub Releases updater:

1. Open **Settings** (gear icon) -> **App Updates**.
2. Click **Check for Updates** (or let the automatic startup check notify you when a new version is live).
3. Click **Download & Install** — the app streams the installer from `TristarLinux/ytm-pro-releases`, verifies its SHA-256 digest against `SHA256SUMS.txt` before execution, launches the NSIS updater, and exits cleanly so the upgrade installs in place.

---

## Android Auto-Update via Obtainium (3-Step Setup)

Keep the lean `arm64-v8a` Android build up to date automatically with [Obtainium](https://obtainium.imranr.dev/):

1. **Install Obtainium** on your Android phone (from GitHub or F-Droid).
2. **Import YouTube Music Pro** using either method:
   - **One-tap JSON import:** Download [`OBTAINIUM_CONFIG.json`](./OBTAINIUM_CONFIG.json) from this repository, open Obtainium -> **Import/Export** -> **Obtainium Import**, and select `OBTAINIUM_CONFIG.json`.
   - **Manual add:** Tap **Add App**, paste `https://github.com/TristarLinux/ytm-pro-releases`, open **Filter APKs by Regular Expression**, set `android-arm64\.apk$`, and tap **Add**.
3. **Update with one tap:** Whenever a new release is published, Obtainium notifies you and downloads only `YouTubeMusicPro-android-arm64.apk`.

---

## Maintainer Workflow (`publish-release.cmd`)

From the build machine (`C:\Users\User\.gemini\antigravity\scratch\ytm-releases\`):

```bat
:: First-time GitHub authentication (one time only)
gh auth login

:: Full build (bumps version in PC & Android Cargo.toml + tauri.conf.json, builds bundles,
:: builds NSIS installer + dual APKs, stages SHA256SUMS.txt, and publishes to GitHub Releases)
publish-release.cmd 1.0.0 "Initial release"

:: Publish already-built artifacts without rebuilding
publish-release.cmd 1.0.0 "Initial release" --skip-build

:: Local dry-run (stages assets + SHA256SUMS.txt without touching GitHub)
publish-release.cmd 1.0.0 "Initial release" --skip-build --dry-run
```

If `TristarLinux/ytm-pro-releases` does not exist yet on GitHub, `publish-release.cmd` creates the public releases repository automatically and initializes it with `README.md` and `OBTAINIUM_CONFIG.json` before creating the release.
