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
| 🐞 **Open issues + PRs** | [542](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.164](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.164) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 926.8 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.164](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.164) — Horizon launcher 0.2.164
<sub>2026-12-30 · today</sub>

> **New**
> - Players on vanilla Minecraft can join a shared world (#30574, fixes #25574)
> - Let a mod block or item name the vanilla one it becomes without its mod (#31361, fixes #30612)
> - Read, add and remove the player's saved servers (#31376, fixes #30929)
> **Fixed**
> - Escape Linux desktop entry arguments through both layers (#31366, fixes #31355)
> …

### [launcher@0.2.163](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.163) — Horizon launcher 0.2.163
<sub>2026-12-29 · today</sub>

> **New**
> - Support helpers, clock and options in terrain shadow files (#30981, fixes #30967)
> **Fixed**
> - Release a mod folder's lock at once (#31491)
> - Share startup reads and pause display polling while hidden (#31486, fixes #31476)
> **Contributors**
> …

### [launcher@0.2.162](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.162) — Horizon launcher 0.2.162
<sub>2026-12-29 · today</sub>

> **Fixed**
> - Compile Undergarden’s published dimension settings again (#31430, fixes #31425)
> - Keep mod update holds through reinstalls and show compatibility per mod (#31410, fixes #31401)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [launcher@0.2.161](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.161) — Horizon launcher 0.2.161
<sub>2026-12-29 · today</sub>

> **Fixed**
> - Preserve Unix game signals and avoid graphics fallback on SIGKILL (#31344)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.160](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.160) — Horizon launcher 0.2.160
<sub>2026-12-29 · today</sub>

> **Fixed**
> - Stop promising CurseForge downloads (#31292, fixes #31279)
> - refactor(registry): retire combined native build service (#31287, fixes #31281)
> - Make Latest follow Nightlies only (#31298, fixes #31282)
> - Launch instance shortcuts from percent paths (#31330, fixes #31320)
> - Roll back failed pack imports (#31311, fixes #31289)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [bug(input): keep Windows menus drawing during sustained mouse movemen…](https://github.com/horizon-rust/horizon/commit/9010432602442361035b4587320f04ccadffd749) | NikitaMGrimm |
| 2026-12-30 | [perf(streaming): drop a column's sections with one lookup (#31520)](https://github.com/horizon-rust/horizon/commit/2b709dca39c6773a630b03e8445a5d119c4867ea) | bangavi |
| 2026-12-30 | [bug(polytone): load dimension lightmaps from polytone/lightmaps (#31917)](https://github.com/horizon-rust/horizon/commit/09b9cd7ab3b73bb76a808e1922a62b57947b3832) | NikitaRTN |
| 2026-12-30 | [bug(polytone): load post-processing definitions from polytone/post_sh…](https://github.com/horizon-rust/horizon/commit/ed5b68adb0c4e8de68ed75e4a6e3d3eeb467c5e4) | NikitaRTN |
| 2026-12-30 | [bug(server): give a client from before a restart the new log lines (#…](https://github.com/horizon-rust/horizon/commit/48ed736da8288dfa338062a1ab5c0c3f23566033) | ThribhuwanR |
| 2026-12-30 | [tooling(bots): refuse numbers the bots' options can't use (#31907)](https://github.com/horizon-rust/horizon/commit/586005233c0905dec0da7f8116c9f53f45dd730d) | ThribhuwanR |
| 2026-12-30 | [bug(launcher): take MCP tool values that start with a dash (#31906)](https://github.com/horizon-rust/horizon/commit/4e24ca8301668fb538558969e03dfafa56152e36) | ThribhuwanR |
| 2026-12-30 | [bug(friends): read UPnP answers with an empty URLBase or an open conn…](https://github.com/horizon-rust/horizon/commit/7194c8ae63d5472c3b5c3e86571bfa755047df0c) | ThribhuwanR |
| 2026-12-30 | [bug(server): send management replies longer than 64 KiB over TLS (#31…](https://github.com/horizon-rust/horizon/commit/07416f4712a8b25bc3f1caeb207fcf017242864e) | ThribhuwanR |
| 2026-12-30 | [bug(server): read the control API's queries and bodies as the client …](https://github.com/horizon-rust/horizon/commit/c6776187e983f7adb14499c9c41e5a1219ec7e1b) | ThribhuwanR |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
