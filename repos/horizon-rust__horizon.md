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
| 🐞 **Open issues + PRs** | [346](https://github.com/horizon-rust/horizon/issues) |
| 💻 **Languages** | Rust 87% · Python 10% · Java 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `game-engine` `linux` `minecraft` `reimplementation` `rust` `vulkan` `wgpu` `gamedev` `minecraft-java` `voxel` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-10-03 |
| 📦 **Latest release** | [launcher@0.2.181](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.181) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 942.9 MB |
| 🌐 **Website** | https://playhorizon.dev |

## 📦 Recent releases

### [launcher@0.2.181](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.181) — Horizon launcher 0.2.181
<sub>2027-01-01 · today</sub>

> **Fixed**
> - Free the run lock at once after a storage clean-up, and wait for it in its test (#32719)
> - Unlock the clean-up and prepare locks before closing them (#32722)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> …

### [launcher@0.2.180](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.180) — Horizon launcher 0.2.180
<sub>2027-01-01 · today</sub>

> **Fixed**
> - Put a copied screenshot on the clipboard on Linux (#32644, fixes #32643)
> **Contributors**
> Thanks to @NikitaMGrimm.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

### [nightly](https://github.com/horizon-rust/horizon/releases/tag/nightly) — Nightly 2027-01-01 · 0632bb9 _(pre-release)_
<sub>2027-01-01 · today</sub>

> <h1>Want to play? Download the <a href="https://playhorizon.dev">Horizon launcher</a>.</h1><h1>Do NOT run the files below. They will not work on their own.</h1><p>The launcher installs this version and keeps it up to date. You need your own copy of Minecraft: Java Edition. The files below are what the launcher installs, and the dedicated server for people who host one.</p>
> Nightly 2027-01-01 · 0632bb9: main (0632bb9), built from `nightly/build-2027-01-01-2` (0632bb989214233e82dcd837950a521c15d97d02).
> Source: commit 0632bb989214233e82dcd837950a521c15d97d02, kept for good as the tag `nightly-source/2027-01-01-0632bb9`; horizon-source.tar.gz is its tree. Native mods built for this Nightly pin that commit.
> The launcher installs it by itself; your worlds stay as they are. A Nightly can include pull requests the Team picked before they are merged (below). Report bugs with the version the game shows ("Nightly <date> · <commit>").
> **New**
> - Check cross-release compatibility before install (#32159)
> …

### [sdk-0632bb989214233e82dcd837950a521c15d97d02](https://github.com/horizon-rust/horizon/releases/tag/sdk-0632bb989214233e82dcd837950a521c15d97d02) — Mod SDK 0632bb9892 _(pre-release)_
<sub>2027-01-01 · today</sub>

> Exact-build SDK for 0632bb989214233e82dcd837950a521c15d97d02; sdk.json inventories every asset and SHA256SUMS is signed for sdk-0632bb989214233e82dcd837950a521c15d97d02.
> **Changes since `sdk-b7fad5b4222906033b3a3621924169e9256b1eee`**
> No change notes for this comparison.

### [launcher@0.2.179](https://github.com/horizon-rust/horizon/releases/tag/launcher%400.2.179) — Horizon launcher 0.2.179
<sub>2027-01-01 · today</sub>

> **Fixed**
> - Keep the update card while a switched mod is checked (#32583, fixes #32563)
> **Contributors**
> Thanks to @zakoten.
> Your launcher updates itself. New here? On Linux take the .AppImage below, make it executable and run it; on Windows and macOS download the archive, extract it and run `horizon-launcher` (Horizon.app on macOS). Website: https://playhorizon.dev
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [bug(rendering): draw every cloud side wall the camera can see from ab…](https://github.com/horizon-rust/horizon/commit/6376b3730c841e3e898e56d7072ca3f8f763972a) | NikitaMGrimm |
| 2027-01-01 | [bug(launcher): ask the network again on Try again (#32773)](https://github.com/horizon-rust/horizon/commit/625ef4ffed6ef06c9b9c439359fde1059c1e3e5d) | NikitaMGrimm |
| 2027-01-01 | [bug(datapacks): leave out packs with links that aren't allowed when c…](https://github.com/horizon-rust/horizon/commit/836039f95e7738a50929954afd7c5721b4b72104) | ThribhuwanR |
| 2027-01-01 | [parity(mobs): untying a mob no longer uses the item in the hand (#32760)](https://github.com/horizon-rust/horizon/commit/33e652feaffd8d970412db59d8679e5fd61d47a1) | Aplite36 |
| 2027-01-01 | [parity(mobs,entities): a changed scale changes the hitbox of mobs and…](https://github.com/horizon-rust/horizon/commit/fd9b19f52d0fdffe6cd75c4a311de42f2f4cd124) | Aplite36 |
| 2027-01-01 | [parity(items): dropped items burn in every lava or fire block they pa…](https://github.com/horizon-rust/horizon/commit/6fb9713acedadc2549c0fbce8976d24930356537) | Aplite36 |
| 2027-01-01 | [parity(mobs): an untamed nautilus no longer eats cod and breeds (#32752)](https://github.com/horizon-rust/horizon/commit/034476db28b50bf2fef580f2d9e0e52167fbed12) | Aplite36 |
| 2027-01-01 | [parity(entities): powder snow slows minecarts and stops carts, boats …](https://github.com/horizon-rust/horizon/commit/a3c9e35b9cc53d7ac33cb36f0dabd23da5b4e72b) | Aplite36 |
| 2027-01-01 | [docs(modding): clarify dynamic texture upload timing (#32749)](https://github.com/horizon-rust/horizon/commit/6867997048df85bd2761a399ed03b487ac22900a) | not-exist |
| 2027-01-01 | [tooling(ci): run Rust checks for documented test inputs (#32772)](https://github.com/horizon-rust/horizon/commit/69e4ce7ce717042910ff6c2eca359753d18fa2a2) | not-exist |

[See all commits ↗](https://github.com/horizon-rust/horizon/commits)

## ⬇️ Get it

```bash
git clone https://github.com/horizon-rust/horizon.git
```
