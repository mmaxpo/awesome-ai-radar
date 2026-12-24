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
| ⭐ **Stars** | 16.0k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [481](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.123](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.123) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 824.4 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.123](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.123) — Horizon launcher 0.2.123
<sub>2026-12-24 · today</sub>

> **New**
> - Link installed mods on Home to their mod listing / description page (#27735, fixes #27050)
> **Fixed**
> - Track the published screen slot codec without changing existing call hashes (#27739, fixes #27638)
> - Mods with their own crates build again after the game updates one of them (#27787, fixes #27745)
> - A mod with unknown mod tools no longer stops the other mods (#27853, fixes #27851)
> …

### [launcher@0.2.122](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.122) — Horizon launcher 0.2.122
<sub>2026-12-24 · today</sub>

> **New**
> - Config set changes the view and simulation distance of a running server (#27633)
> - Let native and wasm mods depend on each other through the game (#27614)
> - Configure the backup folder and restore across filesystems (#27598, fixes #27595)
> **Fixed**
> - Prevent idle Windows writes from cutting Xbox rumble and start hurt feedback on impact (#27723, fixes #27719)
> …

### [launcher@0.2.121](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.121) — Horizon launcher 0.2.121
<sub>2026-12-24 · today</sub>

> **Fixed**
> - Repair five daily tests of horizon-mod-api-gen (#27651, fixes #27635)
> - A mod's broken registry file no longer stops the world (#27715, fixes #27675)
> **Contributors**
> Thanks to @NikitaMGrimm, @liqttt.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-24 · ee172b7 _(pre-release)_
<sub>2026-12-24 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-24 · ee172b7: main (ee172b7), built from `nightly/build-2026-12-24-1` (ee172b7b26ebc080a62d0914363e5e3c4de68c84).
> Source: commit ee172b7b26ebc080a62d0914363e5e3c4de68c84, kept for good as the tag `nightly-source/2026-12-24-ee172b7`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Compute_hand_fov, change the first-person hand's field of view (#27690, fixes #27542)
> …

### [sdk-ee172b7b26ebc080a62d0914363e5e3c4de68c84](https://github.com/horizon-rust/horizon/releases/tag/sdk-ee172b7b26ebc080a62d0914363e5e3c4de68c84) — Mod SDK ee172b7b26 _(pre-release)_
<sub>2026-12-24 · today</sub>

> Exact-build SDK for ee172b7b26ebc080a62d0914363e5e3c4de68c84; sdk.json inventories every asset and SHA256SUMS is signed for sdk-ee172b7b26ebc080a62d0914363e5e3c4de68c84.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [bug(regions): a portal's chunk hold follows its ground when regions m…](https://github.com/horizon-rust/horizon/commit/23f0a20629692a6792e9888ddd54365dddf8aead) | NikitaMGrimm |
| 2026-12-24 | [test: read expected translations from the lang files (#27863)](https://github.com/horizon-rust/horizon/commit/51df06f2253a82833530cf4df6145e7db444d2b3) | NikitaMGrimm |
| 2026-12-24 | [bug(controllers): a stalled audio driver no longer freezes the game, …](https://github.com/horizon-rust/horizon/commit/7cfde5c5d791d2c4135617a71bb7aba390f8214b) | NikitaMGrimm |
| 2026-12-24 | [bug(network): the client waits for the player's section to be compile…](https://github.com/horizon-rust/horizon/commit/0b960b3e1db5ae4fe033051c04e0bc142025820e) | jetzalel |
| 2026-12-24 | [fix(launcher): a certificate change can't be overwritten half-way (#2…](https://github.com/horizon-rust/horizon/commit/dd3004682e3744762dbecba23a8517de5d95e08c) | NikitaMGrimm |
| 2026-12-24 | [fix(mods): a shulker-like box keeps the outline it declares (#27855)](https://github.com/horizon-rust/horizon/commit/56e701fd5030bd58d005982d843160c87cca79bc) | NikitaMGrimm |
| 2026-12-24 | [bug(mods): a native mod without its library is left out and the game …](https://github.com/horizon-rust/horizon/commit/f141fcc32aff596c6c022ed2a843d874ea84abf4) | NikitaMGrimm |
| 2026-12-24 | [perf(rendering): terrain with a shader pack takes the 12-byte records…](https://github.com/horizon-rust/horizon/commit/46162e6d5c10e187c8c4957e82d9ae9383ad1677) | rdbtCVS |
| 2026-12-24 | [bug(launcher): a mod with unknown mod tools no longer stops the other…](https://github.com/horizon-rust/horizon/commit/b0aa61708c6c9aabbc648cb2cff478cf1be7aec6) | NikitaMGrimm |
| 2026-12-24 | [bug(network): joining through a limbo proxy no longer fails on its re…](https://github.com/horizon-rust/horizon/commit/1a5d67c79e0d74688257fe4f30b78b577bb60a72) | NikitaMGrimm |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
