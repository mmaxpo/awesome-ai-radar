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
| ⭐ **Stars** | 12.0k |
| 🍴 **Forks** | 2.3k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 86% · Python 11% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 744.3 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 16d ago</sub>

> **New**
> - Entity-context shapes for vanilla blocks (#19085, fixes #18622)
> - Dragon_change_phase hook, Paper's EnderDragonChangePhaseEvent (#18760)
> - Let client mods replace the closing save screen (#20272, fixes #18650)
> - Follow the machine's power state instead of reading it once at startup (#18485, fixes #18240)
> - Draw textured camera-relative celestial geometry (#20303)
> …

### [launcher@0.2.107](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.107) — Horizon launcher 0.2.107
<sub>2026-11-22 · 18d ago</sub>

> **Fixed**
> - Don't parse a Java instance's game command as Horizon arguments (#19911, fixes #19719)
> **Contributors**
> Thanks to @Juanpalai.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.106](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.106) — Horizon launcher 0.2.106
<sub>2026-11-22 · 18d ago</sub>

> **Fixed**
> - A mod made for a newer game says to update the instance (#19818)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-11-22 · f1bb66f _(pre-release)_
<sub>2026-11-22 · 17d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-11-22 · f1bb66f: main (f1bb66f), built from `nightly/build-2026-11-22-2` (f1bb66f353cf67f2aa4665293fc75c8d91186fc7).
> Source: commit f1bb66f353cf67f2aa4665293fc75c8d91186fc7, kept for good as the tag `nightly-source/2026-11-22-f1bb66f`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Let native mods record named profiling scopes (#18678, fixes #18672)
> …

### [sdk-f1bb66f353cf67f2aa4665293fc75c8d91186fc7](https://github.com/horizon-rust/horizon/releases/tag/sdk-f1bb66f353cf67f2aa4665293fc75c8d91186fc7) — Mod SDK f1bb66f353 _(pre-release)_
<sub>2026-11-22 · 17d ago</sub>

> Exact-build SDK for f1bb66f353cf67f2aa4665293fc75c8d91186fc7; sdk.json inventories every asset and SHA256SUMS is signed for sdk-f1bb66f353cf67f2aa4665293fc75c8d91186fc7.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [extra(server): take /tempban out of the engine, for the punishments m…](https://github.com/horizon-rust/horizon/commit/f3464f7cd116a414e6f7905c5c05b7dd86594de9) | NikitaMGrimm |
| 2026-12-10 | [fix(world): a chunk's inhabited time leaves world.inhabited when the …](https://github.com/horizon-rust/horizon/commit/223c80613ff94276843f32d971aa2eaf6383ec66) | lavoide |
| 2026-12-10 | [extra(server): take mutes out of the engine, for the punishments mod …](https://github.com/horizon-rust/horizon/commit/a2010f33429a7efaec7597098925b241f58b0302) | rdbtCVS |
| 2026-12-10 | [tooling(parity): accept the republished 26.3 manifest a49f7d61 (#21579)](https://github.com/horizon-rust/horizon/commit/855d4ada7798b04b36cec7b44c1ea1c596d4ae2e) | NikitaMGrimm |
| 2026-12-10 | [bug(rendering): a Horizon pack's targets without video memory no long…](https://github.com/horizon-rust/horizon/commit/1b1ed6df16e00faa163477d6538d6d9e8d2d1e1c) | vVKamiVv |
| 2026-12-10 | [parity(ui): the cartography preview requires an extendable map (#21537)](https://github.com/horizon-rust/horizon/commit/3e8e5bc8831036f303cb28bb96fa6ad60e4ddd7f) | angel2rider |
| 2026-12-10 | [Mod API: block_changed_by names who changed a block; armor stand and …](https://github.com/horizon-rust/horizon/commit/fc3bd8d7da8b4a346688588606ed11107b271408) | rdbtCVS |
| 2026-12-10 | [feat(anticheat): blatant and recorder settings, combat and level fixe…](https://github.com/horizon-rust/horizon/commit/c1b78a387ea97cc34bdf04afbc65e7b689b1b2ab) | NikitaMGrimm |
| 2026-12-10 | [extra(lan): connection-flood defence from the Season 3 server line (#…](https://github.com/horizon-rust/horizon/commit/9a4a03e85c6ed6da3299a6b7a69fe59a674a5b4d) | NikitaMGrimm |
| 2026-12-10 | [Mod API: dedicated-server mods take over vanilla commands, ban lists …](https://github.com/horizon-rust/horizon/commit/837363119aaa4a2339ccb5f75549fe33b47916e9) | rdbtCVS |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
