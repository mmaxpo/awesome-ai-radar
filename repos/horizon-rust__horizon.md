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
| ⭐ **Stars** | 16.5k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [447](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 11% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.188](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.188) — 2027-01-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 947.9 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.188](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.188) — Horizon launcher 0.2.188
<sub>2027-01-02 · today</sub>

> **New**
> - Open Settings with Cmd+, / Ctrl+, (#32889)
> **Contributors**
> Thanks to @suwupnil.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.187](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.187) — Horizon launcher 0.2.187
<sub>2027-01-02 · today</sub>

> **Fixed**
> - Keep the API build key independent of engine slices (#32978, fixes #32976)
> - Skip unused guest glue in native-only builds (#32983, fixes #32974)
> **Contributors**
> Thanks to @kwent1.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [launcher@0.2.186](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.186) — Horizon launcher 0.2.186
<sub>2027-01-01 · today</sub>

> **Fixed**
> - Let Horizon modpacks ship files for a mod's data folder (#32882, fixes #32865)
> **Contributors**
> Thanks to @thomasxd24.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.185](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.185) — Horizon launcher 0.2.185
<sub>2027-01-01 · today</sub>

> **New**
> - Name sliders, steppers, dropdown triggers and disclosure toggles (#31931)
> **Contributors**
> Thanks to @veroes21.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [launcher@0.2.184](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.184) — Horizon launcher 0.2.184
<sub>2027-01-01 · today</sub>

> **Fixed**
> - Rebuild native mods and patches when embedded files change or disappear (#32827, fixes #31390, fixes #32823)
> **Contributors**
> Thanks to @Online5277.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [parity(rendering): jab the empty hand and held maps on a stab swing (…](https://github.com/horizon-rust/horizon/commit/7f3d9d3c67d55b1f2cb6a699385c518edce47dd1) | NikitaMGrimm |
| 2027-01-02 | [bug(mods): key_mapping_pre hears control socket input without an agen…](https://github.com/horizon-rust/horizon/commit/cc01fd150d3fb2af4dbad7fbb368e75ae7b89173) | DrDth |
| 2027-01-02 | [bug(mods): a click a mod's block took does not go on to the held item…](https://github.com/horizon-rust/horizon/commit/d9fb7337623fdf40721c8f8bcb9df1773a967962) | DrDth |
| 2027-01-02 | [parity(mobs): a mannequin draws the elytra it wears (#33043)](https://github.com/horizon-rust/horizon/commit/f68ff47758b0af383711a9bed5e0a134e779b596) | fluxxy33 |
| 2027-01-02 | [parity(tooltips): a component a stack removes has no tooltip line (#3…](https://github.com/horizon-rust/horizon/commit/cb316982afef79e67ed0b99a1d56a0586a9adda2) | fluxxy33 |
| 2027-01-02 | [parity(ui): space the lines of a tooltip that isn't an item's evenly …](https://github.com/horizon-rust/horizon/commit/c3d6b8375d96e5e849c2e6df81971922ba44f193) | bangavi |
| 2027-01-02 | [parity(combat): thrown and shot projectiles hit players as they do in…](https://github.com/horizon-rust/horizon/commit/c91ad0697db60236a36d45b1177f1aeb09492dfe) | bangavi |
| 2027-01-02 | [parity(client): pausing cancels the item in use (#32903) (#33094)](https://github.com/horizon-rust/horizon/commit/a99816a3ad0327526baedbd0b681854db7a45dba) | bangavi |
| 2027-01-02 | [bug(launcher): a waiting mod update stays shown while its site cannot…](https://github.com/horizon-rust/horizon/commit/38e7ce9c4ad0f0907444953b50be1271a11bc38a) | fluxxy33 |
| 2027-01-02 | [parity(trading): Repeat Recipe/Trade repeats the clicked offer, and w…](https://github.com/horizon-rust/horizon/commit/ba02b7d30ee8b78383ce46649d099c7007f9f84d) | fluxxy33 |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
