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
| ⭐ **Stars** | 15.2k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [739](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 793.2 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 3d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 4d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

### [sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19](https://github.com/horizon-rust/horizon/releases/tag/sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19) — Mod SDK 7ec3f5b46c _(pre-release)_
<sub>2026-12-14 · 4d ago</sub>

> Exact-build SDK for 7ec3f5b46c2cd06bff377e8080bffef3e7edff19; sdk.json inventories every asset and SHA256SUMS is signed for sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19.

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 7d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 24d ago</sub>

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
| 2026-12-18 | [feat(anticheat): add log-only PvP reach check and performance/accurac…](https://github.com/horizon-rust/horizon/commit/7da7e25c748039625d5e870caa77112e8feba167) | liqttt |
| 2026-12-18 | [refactor(client): move splitscreen into horizon-splitscreen (#15403) …](https://github.com/horizon-rust/horizon/commit/e68bc5c016df9b7b08f4afedd51a6f829d213ad1) | angel2rider |
| 2026-12-18 | [feature(multiplayer): PvP combat rules and client filters (#15382) (#…](https://github.com/horizon-rust/horizon/commit/738a21724807e80039234645fd31caf3cc179bcb) | angel2rider |
| 2026-12-18 | [feature(protocol,server): carry the head rotation in the entity sync …](https://github.com/horizon-rust/horizon/commit/cefaeb04a31b021d385a780bc24287cf6c9c083b) | angel2rider |
| 2026-12-18 | [perf(save): cut compression-pool per-record overhead (claim-block ste…](https://github.com/horizon-rust/horizon/commit/caef28c2ca3e27a5648ab9eab194187c907695a2) | angel2rider |
| 2026-12-18 | [fix(launcher): warn once per world about the mods saved into it (#243…](https://github.com/horizon-rust/horizon/commit/d14d26b494afd308a1c22d43992c7af7f8b65bc7) | CocofireHD |
| 2026-12-18 | [fix(mod-api): read rain and thunder on both sides like level_weather …](https://github.com/horizon-rust/horizon/commit/e8885836282aeaae45273e385f535c071ddea633) | CocofireHD |
| 2026-12-18 | [fix(game): walk piglins and hoglins toward what they look at (#23537)…](https://github.com/horizon-rust/horizon/commit/753b81b644779b10b2156d4ae3b5cf67912617c7) | CocofireHD |
| 2026-12-18 | [fix(protocol): write registry-entry text as JSON strings for <=1.21.4…](https://github.com/horizon-rust/horizon/commit/cddd1ef96ad570575ea26052dc6f9ea6632ae6e1) | CocofireHD |
| 2026-12-18 | [perf(worldgen): stable chunk hash + repeats/small modes in chunkgen_b…](https://github.com/horizon-rust/horizon/commit/5644de937ee22931706e310b1cd5f53f8d664b6d) | rdbtCVS |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
