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
| ⭐ **Stars** | 16.2k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [438](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.148](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.148) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 896.9 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.148](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.148) — Horizon launcher 0.2.148
<sub>2026-12-28 · today</sub>

> **New**
> - Carry Tectonic world pack with config and overlays (#30563, fixes #12432)
> **Fixed**
> - Check native mods after older source archives expire (#30569)
> - The Wardrobe sends a change made while another is on its way (#30487, fixes #30424)
> - Signing out the account that plays selects the next one (#30491)
> …

### [launcher@0.2.147](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.147) — Horizon launcher 0.2.147
<sub>2026-12-28 · today</sub>

> **New**
> - Apply Tectonic snow and monument offsets (#29834)
> **Fixed**
> - Recover from a failed native patch start (#30461, fixes #30421)
> - Read a test rerun from its own statements only (#30103, fixes #29997)
> - Explain native mod trials and keep update choices through retries (#30502)
> …

### [launcher@0.2.146](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.146) — Horizon launcher 0.2.146
<sub>2026-12-28 · today</sub>

> **Fixed**
> - Avoid black windows on X11 without a compositor (#30390, fixes #30272)
> - Check native patch targets across Nightlies (#30438)
> **Contributors**
> Thanks to @NikitaMGrimm, @rdbtCVS.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-28 · a397cae _(pre-release)_
<sub>2026-12-28 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-28 · a397cae: main (a397cae), built from `nightly/build-2026-12-28-2` (a397caeaceaf33013856fcc42e439022effa5edb).
> Source: commit a397caeaceaf33013856fcc42e439022effa5edb, kept for good as the tag `nightly-source/2026-12-28-a397cae`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **Fixed**
> - Keep published revision 6 special model parts readable (#30306, fixes #30248)
> …

### [sdk-a397caeaceaf33013856fcc42e439022effa5edb](https://github.com/horizon-rust/horizon/releases/tag/sdk-a397caeaceaf33013856fcc42e439022effa5edb) — Mod SDK a397caeace _(pre-release)_
<sub>2026-12-28 · today</sub>

> Exact-build SDK for a397caeaceaf33013856fcc42e439022effa5edb; sdk.json inventories every asset and SHA256SUMS is signed for sdk-a397caeaceaf33013856fcc42e439022effa5edb.
> **Changes since `sdk-0ee5716f88bfaa425dfff7755b64244b5e99f17d`**
> No change notes for this comparison.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feature(ui): PvP & HUD settings get pages, a search and descriptions …](https://github.com/horizon-rust/horizon/commit/380ca7fd56f43f2b07c1a39011245de1366b4b6a) | fluxxy33 |
| 2026-12-28 | [tooling(ci): pr_ready --merge counts only each part's own result file…](https://github.com/horizon-rust/horizon/commit/7f53f1828211de2f62bad98ea1c4c7eb6b2051b5) | Thijs226 |
| 2026-12-28 | [perf(settings): migrate old block entity cache off values to the curr…](https://github.com/horizon-rust/horizon/commit/7af0aa1439ffe1acc32ca5b8cc4fe379c779eb68) | veroes21 |
| 2026-12-28 | [perf(items): cache unchanged dynamic item model states (#29554)](https://github.com/horizon-rust/horizon/commit/3c0619c168355b2aaf46e6903a0c61e70a5140a2) | veroes21 |
| 2026-12-28 | [tooling: a quoted marker is no boundary of a port issue's generated p…](https://github.com/horizon-rust/horizon/commit/a6fc99d68caa808e9a809e14874c39f495dd5361) | ThribhuwanR |
| 2026-12-28 | [bug(mods): use the water registry id for declared waterlogged blocks …](https://github.com/horizon-rust/horizon/commit/d3eca735547347030afc4da02772bbe82428acec) | sshyamg |
| 2026-12-28 | [bug(ctl): refuse line breaks in MCP values and control-socket lines (…](https://github.com/horizon-rust/horizon/commit/b01614c56ec9a3b6f92a24ba8575bccc8c594eae) | Thijs226 |
| 2026-12-28 | [bug(polytone): stop reading an expression where it passes its token l…](https://github.com/horizon-rust/horizon/commit/4718ab3490d9a18701fbfe7fb6a3b88fe03c2dc6) | ThribhuwanR |
| 2026-12-28 | [tooling: fail world checks when server shutdown fails or times out (#…](https://github.com/horizon-rust/horizon/commit/526ee534d7db5f19f1a31c575c7304b0e0d09fba) | sshyamg |
| 2026-12-28 | [perf(startup): check block tables' states without building them (#30669)](https://github.com/horizon-rust/horizon/commit/d68555415837611199fdfdda0d5fa5f5ff849fc0) | kwent-theking |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
