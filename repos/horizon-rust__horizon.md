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
| ⭐ **Stars** | 12.0k |
| 🍴 **Forks** | 2.3k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 86% · Python 11% · Java 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 744.2 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.109](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.109) — Horizon launcher 0.2.109
<sub>2026-12-10 · yesterday</sub>

> **New**
> - A `[[jar]]` take list layers part of a jar, and a jar taking no `data/` is client-only (#18337, fixes #18336)
> - A native mod's local crates may depend on the mod API (#18487, fixes #18484)
> - Route apply_effect_tick to declaring mod and expose has_effect (#20548)
> - Require target function fingerprint pin on OVERWRITE rows (#20554)
> - Benchmark graphics profiles and show crash-safe local recommendations (#20253, fixes #20205)
> …

### [launcher@0.2.108](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.108) — Horizon launcher 0.2.108
<sub>2026-11-24 · 17d ago</sub>

> **New**
> - Entity-context shapes for vanilla blocks (#19085, fixes #18622)
> - Dragon_change_phase hook, Paper's EnderDragonChangePhaseEvent (#18760)
> - Let client mods replace the closing save screen (#20272, fixes #18650)
> - Follow the machine's power state instead of reading it once at startup (#18485, fixes #18240)
> - Draw textured camera-relative celestial geometry (#20303)
> …

### [launcher@0.2.107](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.107) — Horizon launcher 0.2.107
<sub>2026-11-22 · 19d ago</sub>

> **Fixed**
> - Don't parse a Java instance's game command as Horizon arguments (#19911, fixes #19719)
> **Contributors**
> Thanks to @Juanpalai.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.106](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.106) — Horizon launcher 0.2.106
<sub>2026-11-22 · 19d ago</sub>

> **Fixed**
> - A mod made for a newer game says to update the instance (#19818)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2026-11-22 · f1bb66f _(pre-release)_
<sub>2026-11-22 · 19d ago</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2026-11-22 · f1bb66f: main (f1bb66f), built from `nightly/build-2026-11-22-2` (f1bb66f353cf67f2aa4665293fc75c8d91186fc7).
> Source: commit f1bb66f353cf67f2aa4665293fc75c8d91186fc7, kept for good as the tag `nightly-source/2026-11-22-f1bb66f`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Let native mods record named profiling scopes (#18678, fixes #18672)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(tooltip): container loot and disabled-item tooltip lines (#21769)](https://github.com/horizon-rust/horizon/commit/f1826e88a50892987d1d36fbbd5fe28baa23cf63) | rdbtCVS |
| 2026-12-11 | [feature(mods): packet hooks, ban and whitelist access, and plain text…](https://github.com/horizon-rust/horizon/commit/dc5cd69fdd163acb9aaa0058c80683ce3069bd1b) | LionSpacer |
| 2026-12-11 | [fix(launcher): complete Chinese (zh) translations and add completenes…](https://github.com/horizon-rust/horizon/commit/b3ecbe9ad32e430bd111954d5db1a980df1d6612) | echo-ilovech3ss |
| 2026-12-11 | [bug(launcher): use OpenType tabular figures for live numbers (#19360)](https://github.com/horizon-rust/horizon/commit/b984d700237d1e61fa66bba5282b2bee6181548f) | FitchWorks |
| 2026-12-11 | [feature(shaders): add frame.day_count, [sky] sun_path_rotation_option…](https://github.com/horizon-rust/horizon/commit/b4dc10ec79d59d3bbe336c559c947cf248a29973) | vVKamiVv |
| 2026-12-11 | [bug(worldgen): no empty chunk from a failed generation, and a panic s…](https://github.com/horizon-rust/horizon/commit/a23d1d97713eb0efb5f0c4006ca5746f4c965dfd) | Keel0n |
| 2026-12-11 | [perf(mobs): hand a projectile only the boxes within its reach (#21471)](https://github.com/horizon-rust/horizon/commit/a99099ff48af8feab1c2874e22af95aa4fbce558) | NikitaMGrimm |
| 2026-12-11 | [perf(tickets): clip the random-tick scan to the ticket bounds (#21791)](https://github.com/horizon-rust/horizon/commit/46ef6126666f4b5bf066ea80b071b4d7c7380b35) | cakePhone |
| 2026-12-11 | [fix(export): test take-claim publishing deterministically without pro…](https://github.com/horizon-rust/horizon/commit/7b74c1df1ea3979b3be2bca756b02f1a5c902f6b) | echo-ilovech3ss |
| 2026-12-11 | [perf(lan): equipment patches rewrite a kept conversion, removed compo…](https://github.com/horizon-rust/horizon/commit/def4edc9d873a5357e003c4aef368f35f9cf3262) | LionSpacer |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
