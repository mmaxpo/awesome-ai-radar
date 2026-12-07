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
| ⭐ **Stars** | 102.7k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/localsend/localsend/issues) |
| 💻 **Languages** | Dart 79% · Rust 18% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `flutter` `file-sharing` `dart` `flutter-apps` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2022-12-16 |
| 📦 **Latest release** | [v1.19.0](https://github.com/localsend/localsend/releases/tag/v1.19.0) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 23.5 MB |
| 🌐 **Website** | https://localsend.org |

## 📦 Recent releases

### [v1.19.0](https://github.com/localsend/localsend/releases/tag/v1.19.0)
<sub>2026-11-24 · 13d ago</sub>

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
<sub>2026-08-12 · 3mo ago</sub>

> Android+iOS only hotfix update. See [1.18.0](https://github.com/localsend/localsend/releases/tag/v1.18.0) for the full release.
> - fix: revert button icon sizes to 24
> - fix: when sending a message that is accepted immediately, a ghost device list tile appears
> - fix(mobile): when sending a link message, the "Open" button overflows
> - fix(android): add missing ACCESS_LOCAL_NETWORK permission that is required for Android 17+
> - i18n: add Belarusian (@pavel-miniutka), Irish (@aindriu80)

### [v1.18.0](https://github.com/localsend/localsend/releases/tag/v1.18.0)
<sub>2026-08-10 · 3mo ago</sub>

> This release is also the first release of the CLI. It uses the same Rust library as the Flutter app.
> The Rust rewrite of the core networking and file I/O logic is complete. You should notice that in improved transfer speeds.
> Note: The Windows binaries have been updated to include a signature.
> **Summary**
> - feat(cli): initial CLI release
> - feat: receive via link
> …

### [v1.17.0](https://github.com/localsend/localsend/releases/tag/v1.17.0)
<sub>2025-02-20 · 1y ago</sub>

> **Summary**
> A small interim release before WebRTC is stable (https://github.com/localsend/localsend/pull/2204)
> - feat: add advanced setting to filter network interfaces (@Tienisto)
> - feat(mobile): swipe gesture to select multiple media files (@Tienisto)
> - feat(windows): when pasting an image, automatically convert it to PNG (@BrianMwit)
> - feat(android): add option to open gallery when image/video was automatically saved (@Tienisto)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [i18n: small fixes for Belarusian (#3765)](https://github.com/localsend/localsend/commit/2da80e7877490586e5352262a3d96b59279b2c2a) | pavel-miniutka |
| 2026-12-05 | [fix(multicast): tolerate missing SO_REUSEPORT on old kernels (#3784)](https://github.com/localsend/localsend/commit/7360699ae3799bd3d0cbb623bca1030b6a5de9e5) | k6G52m4Dz75W |
| 2026-12-05 | [Fix the Brazilian Portuguese device number label (#3792)](https://github.com/localsend/localsend/commit/399623b4333e5735be77cb81518d7fe3e61f552f) | jepharaujo |
| 2026-12-05 | [fix(linux): pin desktop_drop with portal transfer lifecycle fix (#3797)](https://github.com/localsend/localsend/commit/c758114b1794b32d476cf8772f494b89de8073b6) | mehmetbahadirgungor |
| 2026-12-05 | [fix: remove dead Ko-fi donate button (#3819)](https://github.com/localsend/localsend/commit/780f89cfde1b97a5d15078d36cd558e2a803f700) | Bittu-the-coder |
| 2026-12-05 | [feat: draw a focus ring around the focused control on TV (#3820)](https://github.com/localsend/localsend/commit/83bc65c2e850c679f7a9739818acd59a778f519d) | Tienisto |
| 2026-12-05 | [fix: let a TV remote reach and press the receive page buttons (#3818)](https://github.com/localsend/localsend/commit/d26b690e5fc3e119e814cb0ced47002364fd13fc) | Tienisto |
| 2026-12-02 | [fix(cli): remove the file of an upload that did not complete (#3801)](https://github.com/localsend/localsend/commit/0b4639adc39535ced99478feb5f634c5022332a8) | imeerkhurram |
| 2026-11-23 | [ci: build android with JDK 21 to match F-Droid (#3758)](https://github.com/localsend/localsend/commit/44f48f18a5503c43873570ff489d27ff1983e198) | Tienisto |
| 2026-11-23 | [docs: update changelog](https://github.com/localsend/localsend/commit/b3b5f647d73e734636014c1cf2b44a7cbafd1fb6) | Tienisto |

[See all commits ↗](https://github.com/localsend/localsend/commits)

## ⬇️ Get it

```bash
git clone https://github.com/localsend/localsend.git
```
