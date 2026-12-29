# horizon-rust/horizon

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/horizon-rust/horizon)

> Minecraft 26.4 rewritten in Rust.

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
| ⭐ **Stars** | 16.3k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [355](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.157](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.157) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 916.7 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.157](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.157) — Horizon launcher 0.2.157
<sub>2026-12-29 · today</sub>

> **Fixed**
> - Read the player count from its own address (#30899)
> - Prefer exact screenshot filenames before stem matches (#31192, fixes #31183)
> - Avoid case-folded duplicate default instance names (#31193, fixes #31184)
> - Honor fish XDG configuration home when installing the CLI (#31144, fixes #31132)
> - No telemetry batch leaves under an ID the player deleted (#31135)
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-29 · fbf1ec3 _(pre-release)_
<sub>2026-12-29 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-29 · fbf1ec3: main (fbf1ec3), built from `nightly/build-2026-12-29-1` (fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6).
> Source: commit fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6, kept for good as the tag `nightly-source/2026-12-29-fbf1ec3`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Apply Tectonic snow and monument offsets (#29834)
> …

### [sdk-fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6](https://github.com/horizon-rust/horizon/releases/tag/sdk-fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6) — Mod SDK fbf1ec3bd1 _(pre-release)_
<sub>2026-12-29 · today</sub>

> Exact-build SDK for fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6; sdk.json inventories every asset and SHA256SUMS is signed for sdk-fbf1ec3bd1fa6b7749fb4e9c66f58f94a2e6c5b6.
> **Changes since `sdk-a397caeaceaf33013856fcc42e439022effa5edb`**
>     Items: call:Backend::level_mod_forced_chunks, call:BackendMut::chunk_set_mod_forced, call:BackendMut::chunk_set_transient_forced, call:BackendMut::chunk_set_transient_loader, call:BackendMut::level_request_chunk, call:ClientHost::instance_group_destroy, call:ClientHost::instance_group_set_len, call:ClientHost::instance_group_set_transform, call:ClientHost::instance_group_write, call:Host::item_default_attribute_modifiers, call:Host::item_stack_attribute_modifiers, call:Registrar::register_ticket_controller, call:Registrar::register_ticket_controller_with_footprint, method:BlockEntityPart::block_entity_on_load, method:BlockEntityPart::can_place_item, method:Hooks::apply_effect_tick, method:Hooks::arm_pose_transform, method:Hooks::get_arm_pose, method:Hooks::item_attribute_modifier, method:Hooks::living_breathe, method:Hooks::panel_event, method:Hooks::server_list_ping, method:Hooks::validate_tickets, method:InstanceGroups::create_group, method:ItemPart::use_animation, method:SpecialModelRenderer::extract, method:WorldDrawContext::draw_instance_group, method:WorldDrawContext::draw_model_instances
>     Why: The game now sends and reads the calls as the SDKs of f1bb66f3, 11cd4438 and 7ec3f5b4 defined them. Their complete compiled call tables match wire revisions 0, 1 and 2 again. This lets Wasm mods load even when the package has no list of used calls and the game checks the whole table.
>     Migrate: No source change or rebuild is needed for published SDKs. To receive newer events such as panel clicks without an item, rebuild with a newer SDK.
>     Items: type:DrawnTextKind
> …

### [launcher@0.2.156](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.156) — Horizon launcher 0.2.156
<sub>2026-12-29 · today</sub>

> **Fixed**
> - Run agent input and frame capture without a game window (#30763, fixes #30760)
> - Read the complete Wasm call tables from three older SDKs (#31068, fixes #27646)
> - Supervise isolated mod tests through horizon-ctl and MCP (#30764, fixes #30761)
> **Contributors**
> Thanks to @TheApple05, @levzzz5154.
> …

### [launcher@0.2.155](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.155) — Horizon launcher 0.2.155
<sub>2026-12-29 · today</sub>

> **New**
> - Choose what friends may do, kick them, renew the code (#30573)
> - Apply step-on block parts before inside effects (#30872, fixes #30301)
> - Notify the owner when an attachment changes (#31037, fixes #30877)
> - Let client mods cancel a join before connecting (#31091, fixes #30808)
> **Fixed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [feature(mods): expose saved objectives, scores and team settings to m…](https://github.com/horizon-rust/horizon/commit/786858c8eee49f85387fe763335e967118e2090c) | levzzz5154 |
| 2026-12-29 | [parity(items): place lily pads and frogspawn on the item’s source-flu…](https://github.com/horizon-rust/horizon/commit/01899057276af0560af2d868c92edba92d5a2890) | levzzz5154 |
| 2026-12-29 | [bug(mods): an aborted biome write puts back every block of the cell (…](https://github.com/horizon-rust/horizon/commit/e87d4a83f976bf8552c562ddb86919aa526a15eb) | liqttt |
| 2026-12-29 | [extra(rendering): options to style the F3+B hitboxes (#30898)](https://github.com/horizon-rust/horizon/commit/808c95ee5f98830e2c7287d9ed42135e975f4df8) | bangavi |
| 2026-12-29 | [perf(audio): decode streamed sounds into a short window while they pl…](https://github.com/horizon-rust/horizon/commit/ddc0023fb66f88778005eb042611df0492aba0f3) | WavJaby |
| 2026-12-29 | [perf(saves): shorten server ticks when a chest rolls an explorer map …](https://github.com/horizon-rust/horizon/commit/97a1560e5f00191bc8ce8d6919e1dd82993a61d7) | NikitaMGrimm |
| 2026-12-29 | [perf(rendering): reuse shop item geometry across light levels and bil…](https://github.com/horizon-rust/horizon/commit/a6562cde155a36600158f5a6c221bbe3e4914474) | NikitaMGrimm |
| 2026-12-29 | [bug(rendering): report resolved DXGI status in F3 (#30881)](https://github.com/horizon-rust/horizon/commit/1b9e1aca6166be0037472bcd272a518e11119f6e) | lux-perpetua |
| 2026-12-29 | [feature(mods): hide or replace a single vanilla block entity draw (#3…](https://github.com/horizon-rust/horizon/commit/37beab79c7d3956d9b0b7f0b13012136f14e0a99) | levzzz5154 |
| 2026-12-29 | [bug(ctl): wait for the isolated game to save without racing its last …](https://github.com/horizon-rust/horizon/commit/a00fb42705fe484e096537f263283ca98b24f352) | TheApple05 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
