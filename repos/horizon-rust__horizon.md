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
| ⭐ **Stars** | 12.8k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 86% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 757.4 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · today</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

### [sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19](https://github.com/horizon-rust/horizon/releases/tag/sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19) — Mod SDK 7ec3f5b46c _(pre-release)_
<sub>2026-12-14 · today</sub>

> Exact-build SDK for 7ec3f5b46c2cd06bff377e8080bffef3e7edff19; sdk.json inventories every asset and SHA256SUMS is signed for sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19.

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 4d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 20d ago</sub>

> **New**
> - Entity-context shapes for vanilla blocks (#19085, fixes #18622)
> - Dragon_change_phase hook, Paper's EnderDragonChangePhaseEvent (#18760)
> - Let client mods replace the closing save screen (#20272, fixes #18650)
> - Follow the machine's power state instead of reading it once at startup (#18485, fixes #18240)
> - Draw textured camera-relative celestial geometry (#20303)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(launcher): remove the Play offline button that played online as t…](https://github.com/horizon-rust/horizon/commit/0e83be024f6e44dc83ef86eb53c0f97baada063b) | CocofireHD |
| 2026-12-14 | [fix(server): let a stop typed during a restart win over the restart (…](https://github.com/horizon-rust/horizon/commit/ac5726843ef0202895ba4360531ef71ce17fb3cc) | CocofireHD |
| 2026-12-14 | [fix(antidupe): alert once for a repeated unknown StackId (#23828)](https://github.com/horizon-rust/horizon/commit/0e628e8d8d9b27c29dec54d66e3b39b294859b03) | NikitaMGrimm |
| 2026-12-14 | [fix(antidupe): refuse an alert_level above 4 (#23841)](https://github.com/horizon-rust/horizon/commit/29ef6d24c2a99ba0901888d907206bb8ae871a65) | NikitaMGrimm |
| 2026-12-14 | [fix(launcher): use atomic renamex_np on macOS and clean up failed cla…](https://github.com/horizon-rust/horizon/commit/8ac3dd0a8323ec54f484df08bb8affe2a60e5b4c) | NikitaMGrimm |
| 2026-12-14 | [test(audio): seed cached sounds so mod-sound tests attach synchronous…](https://github.com/horizon-rust/horizon/commit/c66200df3a3cedc1986f897923a0c7ee3b91e2c2) | NikitaMGrimm |
| 2026-12-14 | [fix(anticheat): capture flight at teleport accept for replay restarts…](https://github.com/horizon-rust/horizon/commit/a9d1e19e90d688109ed1ddab23bb63e265e7710c) | NikitaMGrimm |
| 2026-12-14 | [feature(shaders): expose frame.boss_battle for Shader API 0.2 (#23603)](https://github.com/horizon-rust/horizon/commit/9fdce810131c1109359a1acdf2fb2013ca4cae30) | febarut |
| 2026-12-14 | [feature(shaders): draw particles through a Horizon pack's [entity] st…](https://github.com/horizon-rust/horizon/commit/560a46359c43d8b078d43da509fe63f3b659e894) | vVKamiVv |
| 2026-12-14 | [fix(protocol): start the synthesized chat index at 0 after a reconfig…](https://github.com/horizon-rust/horizon/commit/1913cc4496ba1c0aa6211a4585b85ce52e343a49) | TheApple05 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
