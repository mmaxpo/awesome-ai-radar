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
| ⭐ **Stars** | 8.4k |
| 🍴 **Forks** | 575 |
| 🐞 **Open issues + PRs** | [82](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 290.2 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 6d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 6d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 13d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

### [v2.3.0-rc.7](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.7) _(pre-release)_
<sub>2026-11-17 · 13d ago</sub>

> **Changes since v2.3.0-rc.6**
> - fix(preview): keep scrubs playing while a new source loads
> - fix(preview): wait for metadata before resuming queued seeks
> **Full Changelog**: https://github.com/getopenscreen/openscreen/compare/v2.3.0-rc.6...v2.3.0-rc.7

### [v2.3.0-rc.6](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.6) _(pre-release)_
<sub>2026-11-17 · 13d ago</sub>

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
| 2026-11-30 | [fix(compositor): set DirectWrite RTL reading direction, align Linux R…](https://github.com/getopenscreen/openscreen/commit/c2471fd10a5d2c734535f90e629bf400469bd51f) | mlubbad |
| 2026-11-30 | [fix(compositor): resolve reveal direction by Unicode bidi class](https://github.com/getopenscreen/openscreen/commit/02cb6fdb21e94847aecf0e0dc4f3ee38f20d2b59) | mlubbad |
| 2026-11-30 | [test(compositor): verify left-aligned LTR prefix pixels stay anchored…](https://github.com/getopenscreen/openscreen/commit/572c58068d4f6f6f954b15cb90260c5eac747a4e) | mlubbad |
| 2026-11-30 | [fix(compositor): use first-strong BiDi detection, fix RTL UV endpoint…](https://github.com/getopenscreen/openscreen/commit/0ae6483511f1a1531947b0f996c39679bbafc89d) | mlubbad |
| 2026-11-30 | [fix(compositor): set CoreText RTL base writing direction and right-to…](https://github.com/getopenscreen/openscreen/commit/37061f5e50bbb17a3ff3d470abe80d9c2d437843) | mlubbad |
| 2026-11-29 | [fix(i18n): drop the two fa dialog keys en renamed](https://github.com/getopenscreen/openscreen/commit/5349148cb422bc7e18e96152bbcc96ed68f9d251) | EtienneLescot |
| 2026-11-29 | [fix(i18n): add the Persian keys missing from the fa locale](https://github.com/getopenscreen/openscreen/commit/9f53cc7c3a0307855c310d985f6df2b06311a6a5) | EtienneLescot |
| 2026-11-29 | [test(audio): accept any loudness raise in the clipped-voice fixture](https://github.com/getopenscreen/openscreen/commit/ccc46bf4096ba7033440f32a29c2da7d6d49d737) | EtienneLescot |
| 2026-11-28 | [feat(i18n): add Persian (fa) locale](https://github.com/getopenscreen/openscreen/commit/d1711a01dee82eb6b53395de906fdb2293e101f6) | danialshirali16 |
| 2026-11-28 | [fix(linux): clear the pipewire helper's compiler warnings](https://github.com/getopenscreen/openscreen/commit/f0bbc2396fa14604731fa7b97139be3eec610f55) | marcgabe15 |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
