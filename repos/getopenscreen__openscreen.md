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
| 🍴 **Forks** | 602 |
| 🐞 **Open issues + PRs** | [87](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 19% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cross-platform` `electron` `ffmpeg` `open-source` `product-demo` `rust` `screen-capture` `screen-recorder` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 297.5 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 10d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 10d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 16d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

### [v2.3.0-rc.7](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.7) _(pre-release)_
<sub>2026-11-17 · 16d ago</sub>

> **Changes since v2.3.0-rc.6**
> - fix(preview): keep scrubs playing while a new source loads
> - fix(preview): wait for metadata before resuming queued seeks
> **Full Changelog**: https://github.com/getopenscreen/openscreen/compare/v2.3.0-rc.6...v2.3.0-rc.7

### [v2.3.0-rc.6](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.6) _(pre-release)_
<sub>2026-11-17 · 16d ago</sub>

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
| 2026-11-23 | [chore(compositor): write the developer log lines in English](https://github.com/getopenscreen/openscreen/commit/dcc56c7146358910b16f09a2d71a6f06309acbc0) | EtienneLescot |
| 2026-11-23 | [fix(cli): print one plain line when captions fail](https://github.com/getopenscreen/openscreen/commit/d819e0dcffa32f5c44166a8910aa89db0a3d9330) | EtienneLescot |
| 2026-11-23 | [fix(captions): name the Show captions switch for screen readers](https://github.com/getopenscreen/openscreen/commit/fdabe21dac2b56b31a209f7b250f9e9d4218a127) | EtienneLescot |
| 2026-11-23 | [fix(editor): hide the regenerate advice on a still clip's transcript](https://github.com/getopenscreen/openscreen/commit/8694f719cc5cab893e791fc3fc8a7e0a5e52bb2c) | EtienneLescot |
| 2026-12-01 | [fix(store): keep the live document when a live edit lands during the import duration save](https://github.com/getopenscreen/openscreen/commit/21039ff6609095872a57ae9935adc99dafc8872d) | EtienneLescot |
| 2026-11-29 | [fix(editor): skip the import duration save while an asset removal is in flight](https://github.com/getopenscreen/openscreen/commit/3793720d2fc4ee2cb2731e3612fa1cdf9e71a3b6) | EtienneLescot |
| 2026-11-29 | [fix(editor): install an imported asset before its duration probe](https://github.com/getopenscreen/openscreen/commit/3dd4b29fc4333906851664936ad99c8c1d6f9945) | EtienneLescot |
| 2026-11-29 | [fix(editor): keep a live edit made while the import duration save is pending](https://github.com/getopenscreen/openscreen/commit/22594c6581ba949a7f1c2a5acf43868284c9efea) | EtienneLescot |
| 2026-11-28 | [fix(editor): keep dirty and a deleted asset across the import duration probe](https://github.com/getopenscreen/openscreen/commit/f36256ae6a91cda12e37188503884518f77f18e5) | EtienneLescot |
| 2026-11-25 | [fix(editor): keep edits saved while the import duration probe runs](https://github.com/getopenscreen/openscreen/commit/ef369c9c70f6191237ef16eb011acaf30dfdb596) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## 👥 Top contributors

[EtienneLescot](https://github.com/EtienneLescot) (2673) · [siddharthvaddem](https://github.com/siddharthvaddem) (504) · [My-Denia](https://github.com/My-Denia) (96) · [github-actions[bot]](https://github.com/github-actions[bot]) (64) · [Beetix](https://github.com/Beetix) (58)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
