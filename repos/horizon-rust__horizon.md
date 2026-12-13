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
| ⭐ **Stars** | 12.2k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 86% · Python 11% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 751.9 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 2d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 19d ago</sub>

> **New**
> - Entity-context shapes for vanilla blocks (#19085, fixes #18622)
> - Dragon_change_phase hook, Paper's EnderDragonChangePhaseEvent (#18760)
> - Let client mods replace the closing save screen (#20272, fixes #18650)
> - Follow the machine's power state instead of reading it once at startup (#18485, fixes #18240)
> - Draw textured camera-relative celestial geometry (#20303)
> …

### [launcher@0.2.107](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.107) — Horizon launcher 0.2.107
<sub>2026-11-22 · 21d ago</sub>

> **Fixed**
> - Don't parse a Java instance's game command as Horizon arguments (#19911, fixes #19719)
> **Contributors**
> Thanks to @Juanpalai.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.106](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.106) — Horizon launcher 0.2.106
<sub>2026-11-22 · 21d ago</sub>

> **Fixed**
> - A mod made for a newer game says to update the instance (#19818)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-11-22 · f1bb66f _(pre-release)_
<sub>2026-11-22 · 20d ago</sub>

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
| 2026-12-13 | [fix(sdk): remove unchanged call/method IDs from mod-api change notes …](https://github.com/horizon-rust/horizon/commit/965d000ac4503cc66da7b9c21742418c492e382d) | NikitaMGrimm |
| 2026-12-13 | [perf(server): skip idle portal and sculk entity tick passes (#23351)](https://github.com/horizon-rust/horizon/commit/0948b37191564f2a6603a3dad8484b253c538247) | NikitaMGrimm |
| 2026-12-13 | [perf(explosions): a cell grid over the primed TNT list for box querie…](https://github.com/horizon-rust/horizon/commit/7a84646804dd5690fc1427e8718c62f66c445378) | LionSpacer |
| 2026-12-13 | [perf(explosions): read the join order and the leave check from the re…](https://github.com/horizon-rust/horizon/commit/cbf9414011fd5c4f2e138937586f5485ca38f0e8) | LionSpacer |
| 2026-12-13 | [perf(explosions): a cell grid over the primed TNT list for box querie…](https://github.com/horizon-rust/horizon/commit/15cc5faeded7e5861efefa3344ecee859e19cbb1) | LionSpacer |
| 2026-12-13 | [perf(explosions): no teams pass, an air table and an air fast path fo…](https://github.com/horizon-rust/horizon/commit/9a4c9b8a6efb989d6d2b821542a9681c589e8080) | LionSpacer |
| 2026-12-13 | [fix(blocks): defer suppressed mod block ticks and resend suppressed c…](https://github.com/horizon-rust/horizon/commit/9c3692d1f00fd1a40e5d72f0d46b022bf17fadf3) | glitchsnake |
| 2026-12-13 | [perf(build): preserve unchanged generated client outputs (#21772)](https://github.com/horizon-rust/horizon/commit/8833b3d82642ee8d274c322bc45d3d84f51b0088) | not-exist |
| 2026-12-13 | [perf(streaming): rerank chunk jobs without holding queue lock (#23285)](https://github.com/horizon-rust/horizon/commit/00907ef50779d148c426e71b1316d90adf52b126) | not-exist |
| 2026-12-13 | [perf(rendering): borrow player names for glowing outlines (#23287)](https://github.com/horizon-rust/horizon/commit/b779ae9925ef68641268beb6020eb397c325a4c9) | RLC248 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
