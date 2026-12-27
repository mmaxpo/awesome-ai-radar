# horizon-rust/horizon

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/horizon-rust/horizon)

> Minecraft 26.4 rewritten in Rust.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Minecraft Java Edition server rewritten in Rust |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 16.2k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [463](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.140](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.140) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 881.8 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.140](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.140) — Horizon launcher 0.2.140
<sub>2026-12-27 · today</sub>

> **Mac players:** the launcher asks you to sign in with Microsoft once more after this update. After that, macOS stops asking for your keychain password at every launcher update. If you use a Tailscale key, enter it once more too.
> **New**
> - Add individual instances and the launcher to Steam on Linux (#29795, fixes #29791)
> **Fixed**
> - An advancement waiting for a mod's own trigger stays outside (#29323, fixes #29322)
> - Keep the last working native build when an update fails (#29332, fixes #28998)
> …

### [launcher@0.2.139](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.139) — Horizon launcher 0.2.139
<sub>2026-12-26 · today</sub>

> **Fixed**
> - Name the patching steps on the mod build card (#29160, fixes #29146)
> **Contributors**
> Thanks to @ThribhuwanR.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.138](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.138) — Horizon launcher 0.2.138
<sub>2026-12-26 · today</sub>

> **Fixed**
> - Skip preparation files and reuse the Windows client on Play (#29117, fixes #29105)
> **Contributors**
> Thanks to @CocofireHD.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.137](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.137) — Horizon launcher 0.2.137
<sub>2026-12-26 · yesterday</sub>

> **Fixed**
> - A WebAssembly mod can turn a registry entry into a key (#29061, fixes #29055)
> **Contributors**
> Thanks to @Online5277.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.136](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.136) — Horizon launcher 0.2.136
<sub>2026-12-26 · yesterday</sub>

> **Fixed**
> - Translations from Crowdin (#28514)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [bug(ci): link SDL on macOS and compile the Windows SDK's C++ SDL sour…](https://github.com/horizon-rust/horizon/commit/d586e2fccfb674c6a275b197afe5a36ec8d92580) | rdbtCVS |
| 2026-12-27 | [test(launcher): turn the exit error into text in the Windows process …](https://github.com/horizon-rust/horizon/commit/77fdef92ba2350b3113eadf60330a56718239d7b) | NikitaMGrimm |
| 2026-12-27 | [bug(launcher): release the Steam profile lock when the edit ends (#29…](https://github.com/horizon-rust/horizon/commit/11a607afde1b6937671fa700d7f59b997d16c7f3) | reichshabeck |
| 2026-12-27 | [tooling(ci): build the Windows SDK's SDL with its own EGL definitions…](https://github.com/horizon-rust/horizon/commit/f7e14f6a545f8590450be38450859ef92eeb6a77) | rdbtCVS |
| 2026-12-27 | [bug(entities): tick projectiles when no ordered pass has set the wait…](https://github.com/horizon-rust/horizon/commit/f3ccbed8a74da516cb7b3d8941d1e643541cec67) | rdbtCVS |
| 2026-12-27 | [bug(saves): mark pickup-off only on cured villagers (#29837)](https://github.com/horizon-rust/horizon/commit/9d32655170358a1c0b7713331299213737e38f17) | rdbtCVS |
| 2026-12-27 | [tooling(build): split four large crates so release builds finish 1.4 …](https://github.com/horizon-rust/horizon/commit/dc8643a492c0580531acdc96b45fb7088b3210be) | kwent-theking |
| 2026-12-27 | [bug(modding): let the SDK build compile load_resources without an unf…](https://github.com/horizon-rust/horizon/commit/1fd8cab007619a18b75b108a09fea878247e04f3) | rdbtCVS |
| 2026-12-27 | [tooling(ci): install SDL3 build dependencies for Linux nightlies and …](https://github.com/horizon-rust/horizon/commit/8a310de7e5c4bf08ed2840957fccd520fd7d92cb) | rdbtCVS |
| 2026-12-27 | [perf(server): stagger routine region autosaves using checkpoint write…](https://github.com/horizon-rust/horizon/commit/e304f83d7bb4aeb2f9db9ee2c4583cf5fedd4559) | Thijs226 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
