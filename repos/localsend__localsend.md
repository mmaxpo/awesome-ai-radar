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
| ⭐ **Stars** | 103.2k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/localsend/localsend/issues) |
| 💻 **Languages** | Dart 79% · Rust 18% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `flutter` `file-sharing` `dart` `flutter-apps` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2022-12-16 |
| 📦 **Latest release** | [v1.19.0](https://github.com/localsend/localsend/releases/tag/v1.19.0) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 23.5 MB |
| 🌐 **Website** | https://localsend.org |

## 📦 Recent releases

### [v1.19.0](https://github.com/localsend/localsend/releases/tag/v1.19.0)
<sub>2026-11-24 · 16d ago</sub>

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
| 2026-12-10 | [Clarify the Brazilian Portuguese setting for link downloads (#3821)](https://github.com/localsend/localsend/commit/f52c48fabfc5547757223fec11d32c82029e10c9) | jepharaujo |
| 2026-12-10 | [fix(signaling): group IPv4-mapped peers by their IPv4 address (#3831)](https://github.com/localsend/localsend/commit/89aacaac3e56040424a6e0ca40c1d50c2094c11e) | irfankarabacak |
| 2026-12-10 | [Update it.json (#3840)](https://github.com/localsend/localsend/commit/300ece5cead0b6529046bb73ccb5b9eac104593b) | IZ1IVA |
| 2026-12-10 | [Tv navigation fixes (#3842)](https://github.com/localsend/localsend/commit/a51ba400ef2eb2e46d43e28a0d99eccf332e8919) | Tienisto |
| 2026-12-05 | [i18n: small fixes for Belarusian (#3765)](https://github.com/localsend/localsend/commit/2da80e7877490586e5352262a3d96b59279b2c2a) | pavel-miniutka |
| 2026-12-05 | [fix(multicast): tolerate missing SO_REUSEPORT on old kernels (#3784)](https://github.com/localsend/localsend/commit/7360699ae3799bd3d0cbb623bca1030b6a5de9e5) | k6G52m4Dz75W |
| 2026-12-05 | [Fix the Brazilian Portuguese device number label (#3792)](https://github.com/localsend/localsend/commit/399623b4333e5735be77cb81518d7fe3e61f552f) | jepharaujo |
| 2026-12-05 | [fix(linux): pin desktop_drop with portal transfer lifecycle fix (#3797)](https://github.com/localsend/localsend/commit/c758114b1794b32d476cf8772f494b89de8073b6) | mehmetbahadirgungor |
| 2026-12-05 | [fix: remove dead Ko-fi donate button (#3819)](https://github.com/localsend/localsend/commit/780f89cfde1b97a5d15078d36cd558e2a803f700) | Bittu-the-coder |
| 2026-12-05 | [feat: draw a focus ring around the focused control on TV (#3820)](https://github.com/localsend/localsend/commit/83bc65c2e850c679f7a9739818acd59a778f519d) | Tienisto |

[See all commits ↗](https://github.com/localsend/localsend/commits)

## ⬇️ Get it

```bash
git clone https://github.com/localsend/localsend.git
```
