# horizon-rust/horizon

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/horizon-rust/horizon)

> Minecraft 26.3 rewritten in Rust.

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
| ⭐ **Stars** | 12.1k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 86% · Python 11% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 756.3 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · yesterday</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 18d ago</sub>

> **New**
> - Entity-context shapes for vanilla blocks (#19085, fixes #18622)
> - Dragon_change_phase hook, Paper's EnderDragonChangePhaseEvent (#18760)
> - Let client mods replace the closing save screen (#20272, fixes #18650)
> - Follow the machine's power state instead of reading it once at startup (#18485, fixes #18240)
> - Draw textured camera-relative celestial geometry (#20303)
> …

### [launcher@0.2.107](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.107) — Horizon launcher 0.2.107
<sub>2026-11-22 · 20d ago</sub>

> **Fixed**
> - Don't parse a Java instance's game command as Horizon arguments (#19911, fixes #19719)
> **Contributors**
> Thanks to @Juanpalai.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.106](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.106) — Horizon launcher 0.2.106
<sub>2026-11-22 · 20d ago</sub>

> **Fixed**
> - A mod made for a newer game says to update the instance (#19818)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-11-22 · f1bb66f _(pre-release)_
<sub>2026-11-22 · 19d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-11-22 · f1bb66f: main (f1bb66f), built from `nightly/build-2026-11-22-2` (f1bb66f353cf67f2aa4665293fc75c8d91186fc7).
> Source: commit f1bb66f353cf67f2aa4665293fc75c8d91186fc7, kept for good as the tag `nightly-source/2026-11-22-f1bb66f`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Let native mods record named profiling scopes (#18678, fixes #18672)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(simd,sdk): drop popcnt target feature and set Linux rpath on serv…](https://github.com/horizon-rust/horizon/commit/0b0888a907fdae16183e8bef8a5539a8d2e42cdd) | NikitaMGrimm |
| 2026-12-12 | [tooling(sdk): keep Nightly SDK selection output machine-readable (#21…](https://github.com/horizon-rust/horizon/commit/e42f66f356a06d2217c9468870bc92a8418a9282) | NikitaMGrimm |
| 2026-12-12 | [fix(shaders): banner patterns write no depth under a pack's own block…](https://github.com/horizon-rust/horizon/commit/7b5a79d98ed1abfe4391b6b2f6097dfdbb54f453) | NikitaMGrimm |
| 2026-12-12 | [fix(mods): draw mod world primitives over a shader pack's picture (#2…](https://github.com/horizon-rust/horizon/commit/bb5ee6bc98f7dbb86ad0e8649c4a11f1aeda0f02) | NikitaMGrimm |
| 2026-12-12 | [fix(shaders): blend banner patterns under a pack's gbuffers_block (#2…](https://github.com/horizon-rust/horizon/commit/a964a08c9074a325cf97e047f356de2fae6eae3c) | NikitaMGrimm |
| 2026-12-12 | [Send completed saved chunks before the dedicated server scans the ent…](https://github.com/horizon-rust/horizon/commit/05cc0c736d4d740d0e6b99864644c8b2016cdd8f) | rdbtCVS |
| 2026-12-12 | [perf(antidupe): share zero watched totals, index them in the snapshot…](https://github.com/horizon-rust/horizon/commit/bc65af709bd6a05734f4d4a56e8a2f2cffe48c59) | rdbtCVS |
| 2026-12-12 | [fix(protocol): the 1.21.4 click and hover spelling in boss bars, scor…](https://github.com/horizon-rust/horizon/commit/8e1dd4400312fe507c9e9dc9ccc429f1666aac2a) | LionSpacer |
| 2026-12-12 | [perf(rendering): eliminate per-frame heap allocations in terrain and …](https://github.com/horizon-rust/horizon/commit/de36497ef8fb6d462ecf5d14c069d1c22ebd1341) | ExecuteOrd66 |
| 2026-12-12 | [Job pool: start workers on demand, wake the warmest, cap concurrent j…](https://github.com/horizon-rust/horizon/commit/956ca05065cd3d4e83248890578e20c458874959) | rdbtCVS |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
