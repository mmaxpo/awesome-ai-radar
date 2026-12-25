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
| ⭐ **Stars** | 16.1k |
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [493](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.129](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.129) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 857.5 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.129](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.129) — Horizon launcher 0.2.129
<sub>2026-12-25 · today</sub>

> **New**
> - Add text and list settings to a mod's settings page (#28390, fixes #27539)
> **Fixed**
> - Keep a signed-out account signed out when two sign-outs overlap (#28572, fixes #28565)
> **Contributors**
> Thanks to @pittigs, @selfmonoraque5.
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-12-25 · 0342a42 _(pre-release)_
<sub>2026-12-25 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-12-25 · 0342a42: main (0342a42), built from `nightly/build-2026-12-25-2` (0342a42bd8279d6d5ba4b06ef6f3271b797f5667).
> Source: commit 0342a42bd8279d6d5ba4b06ef6f3271b797f5667, kept for good as the tag `nightly-source/2026-12-25-0342a42`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - A mob goal can deal its mob's melee blow (#27706, fixes #27600)
> …

### [sdk-0342a42bd8279d6d5ba4b06ef6f3271b797f5667](https://github.com/horizon-rust/horizon/releases/tag/sdk-0342a42bd8279d6d5ba4b06ef6f3271b797f5667) — Mod SDK 0342a42bd8 _(pre-release)_
<sub>2026-12-25 · today</sub>

> Exact-build SDK for 0342a42bd8279d6d5ba4b06ef6f3271b797f5667; sdk.json inventories every asset and SHA256SUMS is signed for sdk-0342a42bd8279d6d5ba4b06ef6f3271b797f5667.

### [launcher@0.2.128](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.128) — Horizon launcher 0.2.128
<sub>2026-12-25 · today</sub>

> **New**
> - Find one Modrinth project by #slug or #id, unlisted ones too (#28197, fixes #27826)
> **Fixed**
> - Try the next download source when a .mrpack file fails (#28430, fixes #28417)
> - Match complete PATH entries when installing the launcher CLI (#28456, fixes #28427)
> - Keep the Nightly SDK surface identical on case-insensitive disks (#28504, fixes #28502)
> …

### [launcher@0.2.127](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.127) — Horizon launcher 0.2.127
<sub>2026-12-24 · today</sub>

> **New**
> - A library's own capability trait crosses between native and wasm mods (#[mod_api::extension]) (#27889, fixes #27537)
> **Fixed**
> - Confirm settings that decide trust, mask sign-in tokens in shared logs, refuse local crates' build scripts (#28255)
> **Contributors**
> Thanks to @rdbtCVS, @thomasxd24.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Let spears hit End crystals and deliver hurt_enemy on mob stabs (#28675)](https://github.com/horizon-rust/horizon/commit/4f9cc3c3defd59e194cb144cc9af734b2cf990f9) | NikitaMGrimm |
| 2026-12-25 | [Resolve saved boat leashes against the integrated owner (#28676)](https://github.com/horizon-rust/horizon/commit/28aae0474565b9f161448f4f5407ab321b219d11) | NikitaMGrimm |
| 2026-12-25 | [Preserve stack IDs when saving plain mob equipment (#28669)](https://github.com/horizon-rust/horizon/commit/29dcfa100a7832c508734405b3dc65a099c5c14a) | NikitaMGrimm |
| 2026-12-25 | [Respect friendly fire when a guest hits the host with an ice ball (#2…](https://github.com/horizon-rust/horizon/commit/70d4696f967dedb5ba7f0bcd93df371b758c35a7) | NikitaMGrimm |
| 2026-12-25 | [Reject new Horizon build pins on Java instances (#28639)](https://github.com/horizon-rust/horizon/commit/91bac2f58b4c84791a7316bb3ea29b9e6806227b) | CocofireHD |
| 2026-12-25 | [bug(launcher,translations): French for 593 launcher strings still sho…](https://github.com/horizon-rust/horizon/commit/5189e93a45f937735efea7f7659a8b84988248e1) | fluxxy33 |
| 2026-12-25 | [feature(ui): the boot animation finishes in 1.5 seconds (#28616)](https://github.com/horizon-rust/horizon/commit/b3a5df80c253f4b16db1e28789f592d77c75dfac) | fluxxy33 |
| 2026-12-25 | [Keep CPU benchmark reports when a run status is invalid (#28602)](https://github.com/horizon-rust/horizon/commit/0e92fdd2a27d1069d5371b1733383e81936107cf) | CocofireHD |
| 2026-12-25 | [Require both execution orders for memory benchmark wins (#28600)](https://github.com/horizon-rust/horizon/commit/660be5436a939a673ddfa4e49a19e90514bd24e6) | CocofireHD |
| 2026-12-25 | [bug(mod-api): give the text settings the wire revision of the next SD…](https://github.com/horizon-rust/horizon/commit/b4ab7eaa4f3c826d9823cedcd576f3191bb09a20) | rdbtCVS |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
