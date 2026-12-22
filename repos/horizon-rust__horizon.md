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
| ⭐ **Stars** | 15.7k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [522](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.112](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.112) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 816.6 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.112](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.112) — Horizon launcher 0.2.112
<sub>2026-12-22 · today</sub>

> **New**
> - Filter incompatible Wasm mods via registry index metadata (#25669)
> - Add TicketFootprint for compact 1x1 and 3x3 chunk-loader controllers (#25532)
> - Graphics benchmark with cached world and Performance / Balanced / Quality presets (#25542, fixes #25540)
> - UDP datagram socket for client mods (#24937, fixes #24931)
> - Check registry mod fit locally and show release verdicts (#24083, fixes #24021)
> …

### [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — Horizon launcher 0.2.111
<sub>2026-12-20 · 2d ago</sub>

> **New**
> - Fetch listed original jars on registry install and skip launch consent for registry-owned jars (#23116, fixes #23080)
> - EntityRef::is_sitting reads each mob's own sitting test (#22393, fixes #22365)
> - Show mod and shader targets and filter by the selected build (#23573, fixes #21609)
> - Expose damage tilt strength, entity main arm, and server published state (#22842, fixes #22806)
> - Read an entity's custom display name (#22525, fixes #22487)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-20 · c666da0 _(pre-release)_
<sub>2026-12-20 · 2d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-20 · c666da0: main (c666da0), built from `nightly/build-2026-12-20-1` (c666da0ce8ba97d5542e9d321d40f9df10455e29).
> Source: commit c666da0ce8ba97d5542e9d321d40f9df10455e29, kept for good as the tag `nightly-source/2026-12-20-c666da0`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Configure native biome mappers in level stems (#20273, fixes #20256)
> …

### [sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29](https://github.com/horizon-rust/horizon/releases/tag/sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29) — Mod SDK c666da0ce8 _(pre-release)_
<sub>2026-12-20 · 2d ago</sub>

> Exact-build SDK for c666da0ce8ba97d5542e9d321d40f9df10455e29; sdk.json inventories every asset and SHA256SUMS is signed for sdk-c666da0ce8ba97d5542e9d321d40f9df10455e29.

### [launcher@0.2.110](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.110) — Horizon launcher 0.2.110
<sub>2026-12-14 · 7d ago</sub>

> **New**
> - Mod API: dedicated-server mods take over vanilla commands, ban lists for mods, the ban screen (#21266)
> - Register_skin_processors lets a client mod show skins vanilla refuses (#19924, fixes #19917)
> - Evaluate declared game-code fingerprints in uses.json (#20624)
> - Add timestamp-free dynamic resolution fallback and --gpu-diag (#21324)
> - A template-declared mob type hears general_entity_tick (#21365, fixes #20596)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [perf(density): sample a context-bound field's fallback without clonin…](https://github.com/horizon-rust/horizon/commit/360f622f4212e8a54fca0e974a5b9cc7e2036825) | rdbtCVS |
| 2026-12-22 | [test(remote vehicles): reuse the loaded game fixture (#26757)](https://github.com/horizon-rust/horizon/commit/07f0e6f7fde04667d3ae24643e842cd9ef8bce61) | TheApple05 |
| 2026-12-22 | [test(item use): reuse the loaded game fixture (#26756)](https://github.com/horizon-rust/horizon/commit/4f6c2e2d59193046ce018a72d9a8f352aa54d08b) | TheApple05 |
| 2026-12-22 | [test(native menus): extract both menu hook test modules (#26753)](https://github.com/horizon-rust/horizon/commit/fae5171edaa140ad26a1a6d8cdb4d5f38c92773b) | TheApple05 |
| 2026-12-22 | [test(mobs): separate living attribute tests (#26752)](https://github.com/horizon-rust/horizon/commit/aaedce589a251c565aad2ceaad9a549ce977cc2d) | TheApple05 |
| 2026-12-22 | [test(maps): reuse the loaded game fixture (#26748)](https://github.com/horizon-rust/horizon/commit/47fc804e72cbe39ff42817e69a9bc0b1a4549aad) | TheApple05 |
| 2026-12-22 | [test(server travel): reuse the loaded game fixture (#26747)](https://github.com/horizon-rust/horizon/commit/d2184f0452abac47f2334f3b1b358d0885b5955a) | TheApple05 |
| 2026-12-22 | [test(renderer): move settings tests to settings/tests.rs (#26742)](https://github.com/horizon-rust/horizon/commit/de51c5fb4208b899d5f19ed0824c325fd7b5770f) | TheApple05 |
| 2026-12-22 | [test(worldgen): extract material condition rule tests (#26741)](https://github.com/horizon-rust/horizon/commit/d7877c0d546378e6eeb2cb0d5dfd5e9c0490a09e) | TheApple05 |
| 2026-12-22 | [test(pathfinding): split route tests from mob navigation (#26740)](https://github.com/horizon-rust/horizon/commit/38462be6fdf1345a3da689853b255a8174dbfe01) | TheApple05 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
