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
| ⭐ **Stars** | 14.0k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 779.4 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · yesterday</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 2d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

### [sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19](https://github.com/horizon-rust/horizon/releases/tag/sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19) — Mod SDK 7ec3f5b46c _(pre-release)_
<sub>2026-12-14 · 2d ago</sub>

> Exact-build SDK for 7ec3f5b46c2cd06bff377e8080bffef3e7edff19; sdk.json inventories every asset and SHA256SUMS is signed for sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19.

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 5d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 21d ago</sub>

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
| 2026-12-16 | [fix(regions): bind block_state TLS on workers, send break corrections…](https://github.com/horizon-rust/horizon/commit/41910cbe622dada96236c790a96dca3d90d07517) | NikitaMGrimm |
| 2026-12-15 | [bug(regions): run missing world tick phases in worker regions (#24849)](https://github.com/horizon-rust/horizon/commit/4144feeb17aaaf9a5742971a947c66c193ae5dbb) | NikitaMGrimm |
| 2026-12-15 | [perf(render): cache region_opaque prefix sums and deduplicate model r…](https://github.com/horizon-rust/horizon/commit/a61d580756e2fde7b2965c44c1da8fecc6889ce6) | Zerotonintik |
| 2026-12-15 | [extra(mod-api): replaceable gameplay knobs for food difficulty, peace…](https://github.com/horizon-rust/horizon/commit/0ec504dbd7314f4f362e4bdf5e5c63ed0e963ca0) | samyost1 |
| 2026-12-15 | [fix(regions): route cross-region chat, broadcasts, mod replies, HTTP,…](https://github.com/horizon-rust/horizon/commit/b9bf9a7502c8b0dc9f205b369917e1cc56a8f866) | NikitaMGrimm |
| 2026-12-15 | [fix(regions): fix cross-dim respawn stranding, multi-day night skip, …](https://github.com/horizon-rust/horizon/commit/8a8e3d402c6a77c12b075f4ab9046d2128506ea4) | NikitaMGrimm |
| 2026-12-15 | [docs(modding): name the hooks that announce a chunk or level attachme…](https://github.com/horizon-rust/horizon/commit/75c72c0d4ed8c8d786a9d32594984556ca3a2106) | Poisonsting |
| 2026-12-15 | [perf(launcher): read the native mods again only when they change (#24…](https://github.com/horizon-rust/horizon/commit/c2b1b13a7e093bf5a4ac51538f92abb3a890fc96) | gutirodrii |
| 2026-12-15 | [bug(launcher): native mixin builds on a developer install read the in…](https://github.com/horizon-rust/horizon/commit/f30f8b201a7e6d04615b0f15b54c90d64dec5086) | samyost1 |
| 2026-12-15 | [extra(mod-api): entity_footstep client hook before the local player's…](https://github.com/horizon-rust/horizon/commit/dbec047e3747d30e69775e28e5391dd12e49ac87) | samyost1 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
