# localsend/localsend

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/localsend/localsend)

> An open-source cross-platform alternative to AirDrop

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Open-source AirDrop alternative for every platform |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 104.3k |
| 🍴 **Forks** | 6.1k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/localsend/localsend/issues) |
| 💻 **Languages** | Dart 79% · Rust 18% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `flutter` `file-sharing` `dart` `flutter-apps` |
| 🕒 **Last activity** | 2026-12-14 (yesterday) |
| 📅 **Created** | 2022-12-16 |
| 📦 **Latest release** | [v1.19.1](https://github.com/localsend/localsend/releases/tag/v1.19.1) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 23.6 MB |
| 🌐 **Website** | https://localsend.org |

## 📦 Recent releases

### [v1.19.1](https://github.com/localsend/localsend/releases/tag/v1.19.1)
<sub>2026-12-12 · 4d ago</sub>

> Contains crucial bug fixes and QoL changes for Android TV.
> - feat: show a banner in the receive tab instead of a popup for what's new after an update (@Tienisto)
> - feat(android): draw a focus ring around the focused control on TV (@Tienisto)
> - security: verify the saved fingerprint when sending to a favorite device (@Tienisto)
> - security: limit the size of JSON request bodies to prevent memory exhaustion (@Tienisto)
> - perf: stop the rotating logo animation when idle, covered or in background (@juanjomurillo12)
> …

### [v1.19.0](https://github.com/localsend/localsend/releases/tag/v1.19.0)
<sub>2026-11-24 · 22d ago</sub>

> This release also added the rpm package for the first time (e.g. for Fedora users).
> Please note a breaking change in the CLI when sending files.
> - feat: make sending checksums opt-in (@Tienisto)
> - feat: format timestamps using system date and time settings (@ShlomoCode)
> - feat: add keyboard shortcuts to accept or decline incoming transfers (@Tienisto)
> - feat: restore hashtag codes for connecting to devices (@Tienisto)
> …

### [v1.18.2](https://github.com/localsend/localsend/releases/tag/v1.18.2)
<sub>2026-08-21 · 3mo ago</sub>

> This release fixes compatibility issues with 1.17.0 and earlier.
> Note: The Windows binaries have been updated to include a signature.
> - feat: drag and drop files into the "Receive via link" browser page
> - feat(desktop): allow customizing the web share pages by placing HTML files in a `web` folder next to the executable
> - feat(cli): add version info to the Windows executable
> - feat(linux): set actual version in the AppImage
> …

### [v1.18.1](https://github.com/localsend/localsend/releases/tag/v1.18.1)
<sub>2026-08-12 · 4mo ago</sub>

> Android+iOS only hotfix update. See [1.18.0](https://github.com/localsend/localsend/releases/tag/v1.18.0) for the full release.
> - fix: revert button icon sizes to 24
> - fix: when sending a message that is accepted immediately, a ghost device list tile appears
> - fix(mobile): when sending a link message, the "Open" button overflows
> - fix(android): add missing ACCESS_LOCAL_NETWORK permission that is required for Android 17+
> - i18n: add Belarusian (@pavel-miniutka), Irish (@aindriu80)

### [v1.18.0](https://github.com/localsend/localsend/releases/tag/v1.18.0)
<sub>2026-08-10 · 4mo ago</sub>

> This release is also the first release of the CLI. It uses the same Rust library as the Flutter app.
> The Rust rewrite of the core networking and file I/O logic is complete. You should notice that in improved transfer speeds.
> Note: The Windows binaries have been updated to include a signature.
> **Summary**
> - feat(cli): initial CLI release
> - feat: receive via link
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [docs: remove BrowserStack mention](https://github.com/localsend/localsend/commit/c9c3e3fc01fbf96a835838b067a30f51787344bc) | Tienisto |
| 2026-12-14 | [ci: use packaging environment for android signing and winget secrets](https://github.com/localsend/localsend/commit/bbb831df0efb7fc92363fdafcfabd57892665ecd) | Tienisto |
| 2026-12-14 | [release: 1.19.2+67](https://github.com/localsend/localsend/commit/423195c6ff944d13c6536d66fcf3812b51f89411) | Tienisto |
| 2026-12-14 | [refactor: macos remove app group (#3861)](https://github.com/localsend/localsend/commit/a5c9946e9882bf1487cee9dd2da602fbc40078c6) | Tienisto |
| 2026-12-12 | [chore: rename Tien Do Nam to Tien Nam Do](https://github.com/localsend/localsend/commit/5f952040f8c769db70fa915415248a3e95fdd71c) | Tienisto |
| 2026-12-12 | [docs: remove Weblate references](https://github.com/localsend/localsend/commit/f85f6bd81f4ee3f5c871cf75c2a9ce61ec9c1726) | Tienisto |
| 2026-12-12 | [docs: remove code signing, unofficial MSIX preview](https://github.com/localsend/localsend/commit/e4794c9b2eded0202d9b1650d5d076de23b003b7) | Tienisto |
| 2026-12-11 | [Update uk.json (#3852)](https://github.com/localsend/localsend/commit/6220ad62af652cb72d4cac0b466ef505230877f2) | sergd88 |
| 2026-12-11 | [release: 1.19.1+66 (#3847)](https://github.com/localsend/localsend/commit/e81861cbb444a423a86262b2731c917ba7ed2eaf) | Tienisto |
| 2026-12-11 | [ci: install unzip on Windows runners before setting up Flutter](https://github.com/localsend/localsend/commit/f3dc15a2b915af901bca13634898b8464577214e) | Tienisto |

[See all commits ↗](https://github.com/localsend/localsend/commits)

## ⬇️ Get it

```bash
git clone https://github.com/localsend/localsend.git
```
