# getopenscreen/openscreen

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/getopenscreen/openscreen)

> Record your screen, ship a demo. Free and open-source, GPU-accelerated, no watermarks, no subscriptions. Windows, macOS, Linux. Actively maintained.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Screen recorder that turns recordings into demo videos |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 8.8k |
| 🍴 **Forks** | 611 |
| 🐞 **Open issues + PRs** | [88](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 297.9 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 11d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 11d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 17d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

### [v2.3.0-rc.7](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.7) _(pre-release)_
<sub>2026-11-17 · 18d ago</sub>

> **Changes since v2.3.0-rc.6**
> - fix(preview): keep scrubs playing while a new source loads
> - fix(preview): wait for metadata before resuming queued seeks
> **Full Changelog**: https://github.com/getopenscreen/openscreen/compare/v2.3.0-rc.6...v2.3.0-rc.7

### [v2.3.0-rc.6](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.6) _(pre-release)_
<sub>2026-11-17 · 18d ago</sub>

> **Changes since v2.3.0-rc.5**
> - fix(recording): drop a saved display whose stable id is gone
> - fix(stt): keep whisper decoding from starving the machine
> - fix(voiceover): reject empty takes and failed saves
> - fix(preview): keep playback across a manual source seek
> - fix(updater): close idle macOS MCP sessions before installing
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix(capture): keep a window's translucent parts out of its shadow crop](https://github.com/getopenscreen/openscreen/commit/7949d409335c207508ea3abea48cd03183f4a9b3) | EtienneLescot |
| 2026-12-05 | [fix(capture): crop the GNOME window shadow off Linux window takes](https://github.com/getopenscreen/openscreen/commit/403eab81ada0b4c9cf4d092a4c8ba28e1870c993) | EtienneLescot |
| 2026-12-05 | [perf(preview): an edit costs the render thread no copy and no free](https://github.com/getopenscreen/openscreen/commit/7147e8227d0b15cf716b6bdcd2e1056dc5973c42) | EtienneLescot |
| 2026-12-05 | [fix(cursor): no shared restart inside a chain, one export track per file](https://github.com/getopenscreen/openscreen/commit/3914457a755ba496b03921a55685b639cb645ba6) | EtienneLescot |
| 2026-12-05 | [perf(preview): build an edited chain's track off the render thread](https://github.com/getopenscreen/openscreen/commit/9ff28241c96034f49601a11f2a1205fa42fc5e0f) | EtienneLescot |
| 2026-12-05 | [fix(cursor): keep the auto-focus camera on the unbroken track](https://github.com/getopenscreen/openscreen/commit/82b56dd778beefcdd4ab589c3b957ce8ac8990b3) | EtienneLescot |
| 2026-12-05 | [fix(cursor): prebuild shared cursor tracks, restart moving at a cut](https://github.com/getopenscreen/openscreen/commit/0655464ad7fb41dc455796bf4ff682b8187e75e7) | EtienneLescot |
| 2026-12-05 | [perf(preview): keep the smoothed cursor tracks across cuts](https://github.com/getopenscreen/openscreen/commit/2f6f8d0ef412e27897f21453ef57524b7317c2fb) | alexeylovchikov |
| 2026-12-05 | [docs(testing): log the Windows partial pass for the cursor restart](https://github.com/getopenscreen/openscreen/commit/aab068ec38bc519aa6532bcff09d634d3d4902ce) | alexeylovchikov |
| 2026-12-05 | [fix(cursor): keep a chain's restart across plain splits](https://github.com/getopenscreen/openscreen/commit/852d889715cf146330e83b266f5dfed97acb48fd) | alexeylovchikov |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
