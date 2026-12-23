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
| ⭐ **Stars** | 15.9k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [364](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.115](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.115) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 827.1 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.115](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.115) — Horizon launcher 0.2.115
<sub>2026-12-23 · today</sub>

> **Fixes**
> - On Home, the field for a friend's invite code is back next to the Play button when there is room.
> **New**
> - Declare a content mod's own potion (#27205, fixes #26980)
> **Fixed**
> - Show water currents, bubble columns and snowball crumbs from older servers (#27206)
> …

### [launcher@0.2.114](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.114) — Horizon launcher 0.2.114
<sub>2026-12-23 · today</sub>

> **Mods**
> - When you update an instance with native mods, the launcher now gets the mod versions that fit the new Horizon update. It asks before it installs them, and tells you which mods would be left out.
> - A mod the launcher can't check against your Horizon update now says "Unchecked" instead of "Ready".
> **Fixes**
> - On Windows, building native mods no longer fails with "Access is denied" while your antivirus is still scanning the new files. The launcher waits for it.
> - Pressing Tab now scrolls the list to the button or field you're on.
> …

### [launcher@0.2.113](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.113) — Horizon launcher 0.2.113
<sub>2026-12-22 · today</sub>

> **Your mods come first when Horizon updates**
> - If a new Horizon update doesn't work with some of your mods yet, the launcher tells you which ones and asks. Your instance stays on the update it has, and stays playable, until you decide.
> - Mods that have a version for the new update are updated along with it.
> - If you update anyway, the worlds that used the left-out mods are backed up first.
> **Instances**
> - You can now remove the default "Horizon" instance. Its worlds stay on disk, and you can bring it back.
> …

### [launcher@0.2.112](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.112) — Horizon launcher 0.2.112
<sub>2026-12-22 · yesterday</sub>

> **New**
> - Filter incompatible Wasm mods via registry index metadata (#25669)
> - Add TicketFootprint for compact 1x1 and 3x3 chunk-loader controllers (#25532)
> - Graphics benchmark with cached world and Performance / Balanced / Quality presets (#25542, fixes #25540)
> - UDP datagram socket for client mods (#24937, fixes #24931)
> - Check registry mod fit locally and show release verdicts (#24083, fixes #24021)
> …

### [launcher@0.2.111](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.111) — Horizon launcher 0.2.111
<sub>2026-12-20 · 3d ago</sub>

> **New**
> - Fetch listed original jars on registry install and skip launch consent for registry-owned jars (#23116, fixes #23080)
> - EntityRef::is_sitting reads each mob's own sitting test (#22393, fixes #22365)
> - Show mod and shader targets and filter by the selected build (#23573, fixes #21609)
> - Expose damage tilt strength, entity main arm, and server published state (#22842, fixes #22806)
> - Read an entity's custom display name (#22525, fixes #22487)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [bug(mods): recipe panel draws only the slots a recipe has (#27281)](https://github.com/horizon-rust/horizon/commit/1b68d79046bb03266b0d7fe8d5f04ce54483938a) | NikitaMGrimm |
| 2026-12-23 | [tooling(tests): install the phase backend before the contained-refusa…](https://github.com/horizon-rust/horizon/commit/8772e88c9cb27206678c5aa9026d31bda37e9ef3) | NikitaMGrimm |
| 2026-12-23 | [Component variant stacks in creative tab content files (#27268)](https://github.com/horizon-rust/horizon/commit/ab5ddef9963670813d3473d7eead31e3183a2f42) | SkyeSlav |
| 2026-12-23 | [bug(mods): let a mod's lava swim start in flowing lava (#27279)](https://github.com/horizon-rust/horizon/commit/6ef166c326a276e2a29eb78cf6d530049142624f) | NikitaMGrimm |
| 2026-12-23 | [bug(server): hold a teleport until the credits return's Respawn (#27278)](https://github.com/horizon-rust/horizon/commit/5707102e6f7168186dc562ae06250f844c0419be) | NikitaMGrimm |
| 2026-12-23 | [perf(rendering): draw rain and snow as their visible streaks (#27284)](https://github.com/horizon-rust/horizon/commit/e1851c5f3194306212e38eb2e3b5a56f727d70d8) | rdbtCVS |
| 2026-12-23 | [fix(optifine): keep CEM entries when a part file cannot be read (#27282)](https://github.com/horizon-rust/horizon/commit/8334e9ce43b1f005e05b7360f351f1b4ebb5966c) | Thijs226 |
| 2026-12-23 | [perf(render): prefetch the sections a frame's loops visit (#27271)](https://github.com/horizon-rust/horizon/commit/62e7e68d5f9a641dc883f6fc8be49f0df2da79b2) | rdbtCVS |
| 2026-12-23 | [Recipe panel grids larger than 3 by 3 and 27 slots (#27266)](https://github.com/horizon-rust/horizon/commit/cbc4b8fd7cfdc80e64f00fdfdf588060e38f64e7) | SkyeSlav |
| 2026-12-23 | [bug(launcher): Windows setup installs in the exact folder you pick (#…](https://github.com/horizon-rust/horizon/commit/fa0c7ef17a2c50f53dad90aa24c6cb63b7d53f85) | Ultra0Magnus |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
