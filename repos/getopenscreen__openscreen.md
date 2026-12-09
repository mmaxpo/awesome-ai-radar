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
| ⭐ **Stars** | 9.2k |
| 🍴 **Forks** | 653 |
| 🐞 **Open issues + PRs** | [92](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 297.5 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 15d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 16d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 22d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

### [v2.3.0-rc.7](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.7) _(pre-release)_
<sub>2026-11-17 · 22d ago</sub>

> **Changes since v2.3.0-rc.6**
> - fix(preview): keep scrubs playing while a new source loads
> - fix(preview): wait for metadata before resuming queued seeks
> **Full Changelog**: https://github.com/getopenscreen/openscreen/compare/v2.3.0-rc.6...v2.3.0-rc.7

### [v2.3.0-rc.6](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.6) _(pre-release)_
<sub>2026-11-17 · 22d ago</sub>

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
| 2026-12-09 | [fix(a11y): associate the MCP port label with its input](https://github.com/getopenscreen/openscreen/commit/95d5ca520f6fa4c4151f31eac1cca87a85554a54) | ofri-peretz |
| 2026-12-09 | [fix(compositor): discard replaced cursor tracks](https://github.com/getopenscreen/openscreen/commit/5a3cbd5331b4d552b2d674145ee09a4d5765a1fd) | EtienneLescot |
| 2026-12-09 | [test: protect teardown from a failing toast lookup](https://github.com/getopenscreen/openscreen/commit/77f2b2c3f2a6a03509ae4b87646c5a41085a5faf) | EtienneLescot |
| 2026-12-09 | [test: await HUD toast removal before teardown](https://github.com/getopenscreen/openscreen/commit/c0797439ed38ad3cb3c9d38a3fa0b5b70b1e0059) | EtienneLescot |
| 2026-12-09 | [fix(capture): track document navigation during storyboard capture](https://github.com/getopenscreen/openscreen/commit/8fd7d74d9eb1f53c2fedf6182cf193837c86d0c8) | EtienneLescot |
| 2026-12-09 | [test(capture): wait for a rendered destination before stalling](https://github.com/getopenscreen/openscreen/commit/9a86917271c72c1940c5981910605bc1f96e7fae) | EtienneLescot |
| 2026-12-09 | [fix(capture): hold the destination through frame resampling](https://github.com/getopenscreen/openscreen/commit/666f216c9fd54fdc9a10321f23b1724f3c597cb3) | EtienneLescot |
| 2026-12-09 | [fix(capture): coordinate storyboard clicks with captured frames](https://github.com/getopenscreen/openscreen/commit/470f9e5ca4a6ea3f17b5b6e0b1f70530567edd48) | EtienneLescot |
| 2026-12-09 | [fix(capture): recover stalled storyboard sessions promptly](https://github.com/getopenscreen/openscreen/commit/22c9340a1f0bf021356f7a5475dd7263d21e7bd1) | EtienneLescot |
| 2026-12-09 | [test(capture): keep the headless fixture out of the shipped plugin](https://github.com/getopenscreen/openscreen/commit/a8d44bcc3245411dec55b9eb7701d606ee3bc276) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
