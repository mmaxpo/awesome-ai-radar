# horizon-rust/horizon

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/horizon-rust/horizon)

> Minecraft 26.4.1 rewritten in Rust.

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
| ⭐ **Stars** | 16.4k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [469](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.170](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.170) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 938.6 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.170](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.170) — Horizon launcher 0.2.170
<sub>2026-12-31 · today</sub>

> **New**
> - Check cross-release compatibility before install (#32159)
> **Contributors**
> Thanks to @TheApple05.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.169](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.169) — Horizon launcher 0.2.169
<sub>2026-12-31 · today</sub>

> **New**
> - Show library ranges and explain incompatible installs (#30538, fixes #30269)
> - Let Horizon modpacks ship config defaults for listed mods (#32083, fixes #32079)
> - Prepare a compatible game build before switching an instance (#30442, fixes #30235)
> - Assemble standard jigsaws in registered structure types (#31536, fixes #30540)
> - Add custom raiders to selected raid waves (#31544, fixes #31436)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-31 · b7fad5b _(pre-release)_
<sub>2026-12-31 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-31 · b7fad5b: main (b7fad5b), built from `nightly/build-2026-12-31-1` (b7fad5b4222906033b3a3621924169e9256b1eee).
> Source: commit b7fad5b4222906033b3a3621924169e9256b1eee, kept for good as the tag `nightly-source/2026-12-31-b7fad5b`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Show library ranges and explain incompatible installs (#30538, fixes #30269)
> …

### [sdk-b7fad5b4222906033b3a3621924169e9256b1eee](https://github.com/horizon-rust/horizon/releases/tag/sdk-b7fad5b4222906033b3a3621924169e9256b1eee) — Mod SDK b7fad5b422 _(pre-release)_
<sub>2026-12-31 · today</sub>

> Exact-build SDK for b7fad5b4222906033b3a3621924169e9256b1eee; sdk.json inventories every asset and SHA256SUMS is signed for sdk-b7fad5b4222906033b3a3621924169e9256b1eee.
> **Changes since `sdk-66610a21ef0f07dd79a9c333f58d96a10c3b4186`**
>     Items: behaviour:crafted_map_handouts
>     Why: A crafted filled map handed to a player now applies its scale or lock instruction once, to the accepted stack, and credits that player. A refused write or aborted transaction no longer consumes the instruction or an id. A result preview and an ordinary move of the finished map do not craft it again.
>     Migrate: Pass the source map id and minecraft:map_post_processing on the result. Do not separately make a copy or award the crafted statistic. No signature or wire format changed.
>     Items: handle:Registrar::register_pool_element_type, method:GenerationContext::add_pool_piece, method:GenerationContext::assemble_jigsaw, method:GenerationContext::template_pool, method:PieceContext::place_feature, trait:PoolElementType, type:JigsawSettings, type:PoolElement, type:TemplatePool
> …

### [nightly-2026-12-30](https://github.com/horizon-rust/horizon/releases/tag/nightly-2026-12-30) — Nightly 2026-12-30 · 66610a2 _(pre-release)_
<sub>2026-12-30 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-30 · 66610a2: main (66610a2), built from `nightly/build-2026-12-30-2` (66610a21ef0f07dd79a9c333f58d96a10c3b4186).
> Source: commit 66610a21ef0f07dd79a9c333f58d96a10c3b4186, kept for good as the tag `nightly-source/2026-12-30-66610a2`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Draw the vanilla hurt flash on custom entity models (#31089, fixes #30984, fixes #30997)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [perf(saves): shorten autosave pauses for player statistics and advanc…](https://github.com/horizon-rust/horizon/commit/be6640c2bbde1c7b1791a5e1823f04be64f3f2f8) | NikitaMGrimm |
| 2026-12-31 | [bug(rendering): keep the Windows loading surface at the current windo…](https://github.com/horizon-rust/horizon/commit/8a72d0a47aa5f4ae0855f69c723e9a83530b0138) | NikitaMGrimm |
| 2026-12-31 | [perf(server): shorten pauses when opening chests with exploration map…](https://github.com/horizon-rust/horizon/commit/400ddf10ce758bc05d42cbf7420c419048c18c85) | NikitaMGrimm |
| 2026-12-31 | [feature(mods): check cross-release compatibility before install (#32159)](https://github.com/horizon-rust/horizon/commit/301d1374b9e8fadcbcb90d97a246bc114d16096b) | TheApple05 |
| 2026-12-31 | [bug(multiplayer): stop flagging delayed landings on piston lifts (#32…](https://github.com/horizon-rust/horizon/commit/7365a2a9f07967bdc460ddd595806a8130a167a0) | NikitaMGrimm |
| 2026-12-31 | [bug(launcher): allow modpacks to pin shaders and resource packs (#32374)](https://github.com/horizon-rust/horizon/commit/6b5ad9ce5361c8fb5255c530d0223312d156c5ad) | NikitaMGrimm |
| 2026-12-31 | [tooling(ci): check the staged native mod SDK before merging (#32330)](https://github.com/horizon-rust/horizon/commit/480e361470ab66448efc3bdc88307715a607fbdd) | NikitaMGrimm |
| 2026-12-31 | [tooling(mods): preserve conditional declarations during SDK staging (…](https://github.com/horizon-rust/horizon/commit/38a47f0949af43bd857b8e5a1c7ce6a6fc96ef10) | NikitaMGrimm |
| 2026-12-31 | [tooling(nightly): build the native mod SDK across source splits (#32304)](https://github.com/horizon-rust/horizon/commit/b7fad5b4222906033b3a3621924169e9256b1eee) | NikitaMGrimm |
| 2026-12-31 | [parity(maps): process creative copies of crafting results (#32322)](https://github.com/horizon-rust/horizon/commit/71c18e254a428407972f2bb93de190c42fbabc5a) | NikitaMGrimm |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
