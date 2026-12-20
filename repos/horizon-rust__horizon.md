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
| ⭐ **Stars** | 15.4k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [813](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 795.1 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — Horizon launcher 0.2.111
<sub>2026-12-20 · today</sub>

> **New**
> - Fetch listed original jars on registry install and skip launch consent for registry-owned jars (#23116, fixes #23080)
> - EntityRef::is_sitting reads each mob's own sitting test (#22393, fixes #22365)
> - Show mod and shader targets and filter by the selected build (#23573, fixes #21609)
> - Expose damage tilt strength, entity main arm, and server published state (#22842, fixes #22806)
> - Read an entity's custom display name (#22525, fixes #22487)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-20 · c666da0 _(pre-release)_
<sub>2026-12-20 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-20 · c666da0: main (c666da0), built from `nightly/build-2026-12-20-1` (c666da0ce8ba97d5542e9d321d40f9df10455e29).
> Source: commit c666da0ce8ba97d5542e9d321d40f9df10455e29, kept for good as the tag `nightly-source/2026-12-20-c666da0`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Configure native biome mappers in level stems (#20273, fixes #20256)
> …

### [sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29](https://github.com/horizon-rust/horizon/releases/tag/sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29) — Mod SDK c666da0ce8 _(pre-release)_
<sub>2026-12-20 · today</sub>

> Exact-build SDK for c666da0ce8ba97d5542e9d321d40f9df10455e29; sdk.json inventories every asset and SHA256SUMS is signed for sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29.

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 5d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

### [nightly-2026-12-13](https://github.com/horizon-rust/horizon/releases/tag/nightly-2026-12-13) — Nightly 2026-12-13 · 7ec3f5b _(pre-release)_
<sub>2026-12-14 · 6d ago</sub>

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
| 2026-12-20 | [docs: say 26.4.1 in server help, launch error, bots, nix module and a…](https://github.com/horizon-rust/horizon/commit/c2fa48c53ba54f2202b08cdba0fbcaf7ced29711) | rdbtCVS |
| 2026-12-20 | [Minecraft 26.4.1: protocol 779, DataVersion 5141 (#25282) (#25407)](https://github.com/horizon-rust/horizon/commit/c79112827764d3f24d0cad6f8c599ddd94981b5c) | rdbtCVS |
| 2026-12-20 | [Minecraft 26.4 (#22313)](https://github.com/horizon-rust/horizon/commit/fdbb47cf967baeb810516332a19c79716f27cc39) | rdbtCVS |
| 2026-12-19 | [docs: monitor PRs until CI passes and initial CodeRabbit comments are…](https://github.com/horizon-rust/horizon/commit/aa3b2806e9b0b857774d1360fae760c90649a315) | rdbtCVS |
| 2026-12-19 | [feature(mod-api): find variable-size hollow cuboid multiblocks from o…](https://github.com/horizon-rust/horizon/commit/ac652f55d354b5b9a05a9d9493ea47e72e1df59f) | kwent-theking |
| 2026-12-19 | [feat(mod-api): title replacement policy and identity stage C (#25079)](https://github.com/horizon-rust/horizon/commit/6186d927b699f6370f2f194913b73995f931128c) | SkyeSlav |
| 2026-12-19 | [tooling(saves): reproduce interrupted dimension saves and player hand…](https://github.com/horizon-rust/horizon/commit/0742e2a4ff04cd7b38d3474f3f3b1ffd68794ed8) | NikitaMGrimm |
| 2026-12-19 | [bug(shaders): reorder forward-declared GLSL functions and strip GUI F…](https://github.com/horizon-rust/horizon/commit/9e68066bc721e073a365087bd4426b6dd39c35d7) | echo-ilovech3ss |
| 2026-12-19 | [tooling(server): profile region worker costs and compare matched bot …](https://github.com/horizon-rust/horizon/commit/566f6b74410f42ae776bbd0744087939e044e0df) | rdbtCVS |
| 2026-12-19 | [feature(rendering): add [reflection] scale for the water mirror in Sh…](https://github.com/horizon-rust/horizon/commit/ec9131119ba90aceabe7e92f535634bc36dfd78e) | echo-ilovech3ss |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
