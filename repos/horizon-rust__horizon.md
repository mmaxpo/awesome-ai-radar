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
| ⭐ **Stars** | 15.5k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [753](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 797.7 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — Horizon launcher 0.2.111
<sub>2026-12-20 · yesterday</sub>

> **New**
> - Fetch listed original jars on registry install and skip launch consent for registry-owned jars (#23116, fixes #23080)
> - EntityRef::is_sitting reads each mob's own sitting test (#22393, fixes #22365)
> - Show mod and shader targets and filter by the selected build (#23573, fixes #21609)
> - Expose damage tilt strength, entity main arm, and server published state (#22842, fixes #22806)
> - Read an entity's custom display name (#22525, fixes #22487)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-20 · c666da0 _(pre-release)_
<sub>2026-12-20 · yesterday</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-20 · c666da0: main (c666da0), built from `nightly/build-2026-12-20-1` (c666da0ce8ba97d5542e9d321d40f9df10455e29).
> Source: commit c666da0ce8ba97d5542e9d321d40f9df10455e29, kept for good as the tag `nightly-source/2026-12-20-c666da0`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Configure native biome mappers in level stems (#20273, fixes #20256)
> …

### [sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29](https://github.com/horizon-rust/horizon/releases/tag/sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29) — Mod SDK c666da0ce8 _(pre-release)_
<sub>2026-12-20 · yesterday</sub>

> Exact-build SDK for c666da0ce8ba97d5542e9d321d40f9df10455e29; sdk.json inventories every asset and SHA256SUMS is signed for sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29.

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 6d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly-2026-12-13](https://github.com/horizon-rust/horizon/releases/tag/nightly-2026-12-13) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 7d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-13 · 7ec3f5b: main (7ec3f5b), built from `nightly/build-2026-12-13-2` (7ec3f5b46c2cd06bff377e8080bffef3e7edff19).
> Source: commit 7ec3f5b46c2cd06bff377e8080bffef3e7edff19, kept for good as the tag `nightly-source/2026-12-13-7ec3f5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Block tags in the worldgen context (WorldgenHost::block_in_tag) (#19239, fixes #19197)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [tooling: remove unused benchmark and parity helpers (#25736)](https://github.com/horizon-rust/horizon/commit/7081b952ab7a5e61549e7848367a1191cd4bde29) | TheApple05 |
| 2026-12-21 | [tooling(net): synchronize bundle lookahead with an unbundled reply (#…](https://github.com/horizon-rust/horizon/commit/c1711365161a728ecd2fb426d363b3e50e87b239) | TheApple05 |
| 2026-12-21 | [tooling(sdk): build the native mod SDK for Intel Macs (#25387)](https://github.com/horizon-rust/horizon/commit/0e03053ad7d826c752348e500e40c039beeb28fc) | Hedgeh09 |
| 2026-12-21 | [parity(blocks): a lily pad places on the water above kelp, and a boat…](https://github.com/horizon-rust/horizon/commit/38700e090f5d41d610182105102e805524684e30) | ilguerro |
| 2026-12-21 | [refactor(client): move the pad code into horizon-controllers (#15398)…](https://github.com/horizon-rust/horizon/commit/1d07120dc67257f69e4cf11cff33faf3104596d1) | angel2rider |
| 2026-12-21 | [bug(cargo-horizon-mod): refresh releases list once on missing SDK tag…](https://github.com/horizon-rust/horizon/commit/941e3cef65a8e3574a624816c52657c45206a4d2) | selfmonoraque5 |
| 2026-12-21 | [fix(landing): emit block fall sound using contact state when landing …](https://github.com/horizon-rust/horizon/commit/65b2e2a7c5411bb32a08dce71de4be484f5f0193) | liqttt |
| 2026-12-21 | [bug(world): lightning cleans a mod oxidation chain named by neoforge:…](https://github.com/horizon-rust/horizon/commit/1284b03bed889b631107524bfc07691008679e2c) | samyost1 |
| 2026-12-21 | [fix(client): open a content block menu on use whatever its template (…](https://github.com/horizon-rust/horizon/commit/12a718f0954f0fbc4b411fc2dd47831078bc0d42) | Poisonsting |
| 2026-12-21 | [A closed shulker box, farmland, dirt paths, soul sand and mud suffoca…](https://github.com/horizon-rust/horizon/commit/9bbca8978d0d0b3378203814e8130a545b337128) | Ultra0Magnus |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
