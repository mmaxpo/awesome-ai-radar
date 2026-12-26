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
| ⭐ **Stars** | 16.1k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [350](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.137](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.137) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 866.8 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.137](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.137) — Horizon launcher 0.2.137
<sub>2026-12-26 · today</sub>

> **Fixed**
> - A WebAssembly mod can turn a registry entry into a key (#29061, fixes #29055)
> **Contributors**
> Thanks to @Online5277.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.136](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.136) — Horizon launcher 0.2.136
<sub>2026-12-26 · today</sub>

> **Fixed**
> - Translations from Crowdin (#28514)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.135](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.135) — Horizon launcher 0.2.135
<sub>2026-12-26 · today</sub>

> **Fixed**
> - Batch FileStore account reads and coalesce handover (#28792, fixes #28773)
> - Fail closed on unreadable or linked export paths (#28606, fixes #28566)
> - Preserve preference files on failed writes (#28646, fixes #28570)
> - Try another backend after consecutive device losses on Auto (#28963, fixes #19206)
> - Write CF_DIB to Windows clipboard when copying screenshots (#29017, fixes #29016)
> …

### [launcher@0.2.134](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.134) — Horizon launcher 0.2.134
<sub>2026-12-26 · today</sub>

> **Fixed**
> - Mod API: ITEM_STORAGE, by-kind storage for an item place (#28745, fixes #28540)
> - Preserve launcher settings across independent edits (#28607, fixes #28568, fixes #28590)
> **Contributors**
> Thanks to @CocofireHD, @SkyeSlav.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [launcher@0.2.133](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.133) — Horizon launcher 0.2.133
<sub>2026-12-25 · today</sub>

> **Fixed**
> - Release file slots during retry waits and retry dropped connections promptly (#28788, fixes #28774)
> - Refuse imports of open worlds and report unreadable game folders (#28588, fixes #28567)
> **Contributors**
> Thanks to @cakePhone, @sshyamg.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [parity(loot): copy_components takes a mob's variant and custom data (…](https://github.com/horizon-rust/horizon/commit/2facc4fd886bd37a864578c03a695d742453d7e0) | fluxxy33 |
| 2026-12-26 | [tooling(ci): keep URL query delimiters out of userinfo (#29134)](https://github.com/horizon-rust/horizon/commit/077273502fd247e1af8306bfeb6ca6b0297cfe7e) | Thijs226 |
| 2026-12-26 | [perf(mobs): avoid live set allocation when no mob dies (#29079)](https://github.com/horizon-rust/horizon/commit/3255d4e8223599211d8a413f363e8dc0038d0f87) | Thijs226 |
| 2026-12-26 | [parity(enchantments): the exponential value effect scales its value (…](https://github.com/horizon-rust/horizon/commit/0d4cacbae0a14e9c0043aa145ae5a7be2c2707d5) | fluxxy33 |
| 2026-12-26 | [refactor(world): share level and worldgen test imports (#29123)](https://github.com/horizon-rust/horizon/commit/4a030670adbca28d2d0e7e3ee702201e75a8df8e) | TheApple05 |
| 2026-12-26 | [perf(server): random ticks load their next chunks ahead (#29119)](https://github.com/horizon-rust/horizon/commit/25c15b0fffc587b0373fb7c8ff943444aac0259e) | rdbtCVS |
| 2026-12-26 | [tooling(ci): require pr_ready Python worker completion (#29093)](https://github.com/horizon-rust/horizon/commit/a73a82d254342ae0394c84ea272816a5331ebb32) | Thijs226 |
| 2026-12-26 | [tooling(ci): require unittest worker completion (#29086)](https://github.com/horizon-rust/horizon/commit/ec357c573493d34aa1101b5d4f80d7dcaa1be8f5) | Thijs226 |
| 2026-12-26 | [tooling(bench): preserve scheduled wall pair identities (#29087)](https://github.com/horizon-rust/horizon/commit/4fe6cc4327bd8f389f03b4e8b43f992957678ba5) | Thijs226 |
| 2026-12-26 | [tooling(bench): reject wall runs without measurements (#29082)](https://github.com/horizon-rust/horizon/commit/b11ccac9d76fc5d85865ec5c8661c27a19ba2c8a) | Thijs226 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
