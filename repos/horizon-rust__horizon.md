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
| ⭐ **Stars** | 15.3k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [736](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 796.7 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 4d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 5d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

### [sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19](https://github.com/horizon-rust/horizon/releases/tag/sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19) — Mod SDK 7ec3f5b46c _(pre-release)_
<sub>2026-12-14 · 5d ago</sub>

> Exact-build SDK for 7ec3f5b46c2cd06bff377e8080bffef3e7edff19; sdk.json inventories every asset and SHA256SUMS is signed for sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19.

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 8d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 25d ago</sub>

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
| 2026-12-19 | [bug(server): keep the game running when a restart would reject server…](https://github.com/horizon-rust/horizon/commit/d444f57319ce08ac0815483dfddde7a757b6688e) | NikitaMGrimm |
| 2026-12-19 | [feature(mods): expose the priming player UUID on explosion_detonate (…](https://github.com/horizon-rust/horizon/commit/7a59e1bb02b5fcfbf4e396f7016aa311c3d5eb1b) | NikitaMGrimm |
| 2026-12-19 | [Cache interleaved watched maps and reject stale checkpoint timings (#…](https://github.com/horizon-rust/horizon/commit/c467df9c0434be46698be7fe69296381a04d432c) | rdbtCVS |
| 2026-12-19 | [perf(saves): wait only for the columns in a provenance census (#25376)](https://github.com/horizon-rust/horizon/commit/0fe4a95b2ba6b7a28e3eee0433f5ce67716d0aaa) | NikitaMGrimm |
| 2026-12-19 | [bug(mobs): keep the End fight with its owning region (#25378)](https://github.com/horizon-rust/horizon/commit/30fa2740bba7f70ef8e3e8fa9ac645eb808cc692) | NikitaMGrimm |
| 2026-12-19 | [parity(mobs): stop a block update from restarting a chase after the g…](https://github.com/horizon-rust/horizon/commit/13045e2d6a028c3943f266a96e915b3065496ad2) | NikitaMGrimm |
| 2026-12-19 | [tooling(server): count resident regions in performance reports and me…](https://github.com/horizon-rust/horizon/commit/67dacef5ae8187a215d76e5c980609f40274cc17) | NikitaMGrimm |
| 2026-12-19 | [extra(server,chunks): let operators load travel destinations without …](https://github.com/horizon-rust/horizon/commit/8a151b15bc591a8b74984d90784c3d23ce587521) | NikitaMGrimm |
| 2026-12-19 | [tooling(anticheat): test nearest-point reach across player poses (#25…](https://github.com/horizon-rust/horizon/commit/65c9beaf993eddadcd1374c259def3690a4907d7) | NikitaMGrimm |
| 2026-12-19 | [tooling(registry): serve the verified catalogue to the website (#25242)](https://github.com/horizon-rust/horizon/commit/29c9756abe81edda9df2fb3e26dfa2cab0a08fe5) | NikitaMGrimm |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
