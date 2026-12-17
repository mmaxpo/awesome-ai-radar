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
| ⭐ **Stars** | 15.1k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 787.2 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 2d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 3d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

### [sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19](https://github.com/horizon-rust/horizon/releases/tag/sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19) — Mod SDK 7ec3f5b46c _(pre-release)_
<sub>2026-12-14 · 3d ago</sub>

> Exact-build SDK for 7ec3f5b46c2cd06bff377e8080bffef3e7edff19; sdk.json inventories every asset and SHA256SUMS is signed for sdk-7ec3f5b46c2cd06bff377e8080bffef3e7edff19.

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · 6d ago</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 23d ago</sub>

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
| 2026-12-17 | [feat(mod-api): dispatch ItemPart::item_stacked_on_other during menu c…](https://github.com/horizon-rust/horizon/commit/2da1c007d805b4090fc10812762944a3d1a59667) | levzzz5154 |
| 2026-12-17 | [Restore strict server resource-pack parity without hiding other paylo…](https://github.com/horizon-rust/horizon/commit/9486230abafa7389d5e3f357cd0a55f21652a047) | levzzz5154 |
| 2026-12-17 | [feat(mods): verify referenced original jars during package and regist…](https://github.com/horizon-rust/horizon/commit/249a6f5153168b83e394dace1c02abe1a6656bad) | levzzz5154 |
| 2026-12-17 | [Renderer shutdown waits for in-flight shader pack builds (#23104)](https://github.com/horizon-rust/horizon/commit/416f85366686767fc6aaeb1dee7685f1e62cbb34) | levzzz5154 |
| 2026-12-17 | [feat(audio,mod-api): per-sound filters and shared reverb sends (#22966)](https://github.com/horizon-rust/horizon/commit/c2888bd0e10b198031fbd41a3c8be50e0ee725fa) | levzzz5154 |
| 2026-12-17 | [feature(mods): expose data_fix on both sides and support DataKind::It…](https://github.com/horizon-rust/horizon/commit/3756f33ee1b13fd67e3af324a378d82fbeb0fcda) | levzzz5154 |
| 2026-12-17 | [feat(mod-api): run mod sprite sources for blocks and items atlases wi…](https://github.com/horizon-rust/horizon/commit/bc38182dac4402e42b2b0a1b601f53eff09f0fba) | levzzz5154 |
| 2026-12-17 | [feature(mods): choose random-spread structure candidates per generato…](https://github.com/horizon-rust/horizon/commit/22103d8f55379fdaa473b6dbf3fbfa85abe85609) | levzzz5154 |
| 2026-12-17 | [parity(combat): expose the last living target and attacker tick (#24078)](https://github.com/horizon-rust/horizon/commit/2dc28e8534748a08a0e31d9e205a355a4b2c55dc) | levzzz5154 |
| 2026-12-17 | [parity(client): project GUI pointer input against the window size (#2…](https://github.com/horizon-rust/horizon/commit/e7c5e8e76f20be8dd0736be53ae79f5dd59f6efd) | levzzz5154 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
