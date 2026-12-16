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
| ⭐ **Stars** | 14.6k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 783.0 MB |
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
<sub>2026-11-24 · 22d ago</sub>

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
| 2026-12-16 | [docs(readme): showcase the official Horizon SMP (#24972)](https://github.com/horizon-rust/horizon/commit/87f37a793e5d08fbce702adf80f12c1f943157de) | NikitaMGrimm |
| 2026-12-16 | [bug(entities): a player who boards a boat in mid-air gets out unhurt …](https://github.com/horizon-rust/horizon/commit/2497ecf6bd85987158f9f8ad5b50031e638e04ed) | selfmonoraque5 |
| 2026-12-16 | [bug(launcher): show preparation steps while a native mod build waits …](https://github.com/horizon-rust/horizon/commit/4a0c7c4e96a801954600cce870cc2bfb1c9810d2) | levzzz5154 |
| 2026-12-16 | [parity(combat,boats): spare the attacker's team from mace smash knock…](https://github.com/horizon-rust/horizon/commit/833d2362a0a739f1bba7ecaf82326f39e6f4547d) | rdbtCVS |
| 2026-12-16 | [tooling(parity): unseal the sealed cache in a single decompress pass …](https://github.com/horizon-rust/horizon/commit/e2f1215a3cc391e64470d9387e1cd5ab34d09537) | rdbtCVS |
| 2026-12-16 | [refactor(client): route pad OSK text through one text-entry entry poi…](https://github.com/horizon-rust/horizon/commit/a08d904d66c462de84be436715c96ac790e31dcc) | SkyeSlav |
| 2026-12-16 | [ci: split the daily-rows leg over two jobs (#24482) (#24484)](https://github.com/horizon-rust/horizon/commit/bc6a49d3bf922a6a4eb3746bb320dc47d10412e6) | CocofireHD |
| 2026-12-16 | [fix(antidupe): prevent mod-held retirement, same-chunk entity collisi…](https://github.com/horizon-rust/horizon/commit/177c8adb530cafcf31af4154ab0dd9c8fc6d1d33) | NikitaMGrimm |
| 2026-12-16 | [fix(mobs): revalidate copper golem double-chest halves and pair live …](https://github.com/horizon-rust/horizon/commit/04a4fe9220049d4293fa26645e588728d3e66705) | NikitaMGrimm |
| 2026-12-16 | [feature(shaders): [shadow] entities_option turns entities in a pack's…](https://github.com/horizon-rust/horizon/commit/e22b154c86279dd8c4c995c95d4ce93775d666a3) | SupremeTitan48 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
