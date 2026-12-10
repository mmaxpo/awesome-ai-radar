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
| 🍴 **Forks** | 658 |
| 🐞 **Open issues + PRs** | [98](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 302.7 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.5.0-rc.2](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.2) _(pre-release)_
<sub>2026-12-10 · today</sub>

> **Changes since v2.5.0-rc.1**
> - fix(linux): libva < 2.22 vaMapBuffer2 compatibility shim
> - fix(linux): make the vaMapBuffer2 shim's function pointers atomic
> - fix(linux): keep the caller's RTLD_NEXT origin through the dlsym shim
> - fix(linux): recover Wayland recording without cursor metadata
> - fix(macos): recover exited captures before starting another
> …

### [v2.5.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.1) _(pre-release)_
<sub>2026-12-10 · today</sub>

> **Changes since v2.4.0**
> - chore(release): release v2.4.0 into main
> - chore(plugin): get the plugin ready for Claude's plugin directory
> - fix(plugin): publish the mirror from main only, and keep PR checks out of its queue
> - fix(plugin): queue only main's runs for publication, and publish main's tip
> - fix(plugin): read a mirror key pasted with CRLF line ends, and say when the key is unreadable
> …

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 16d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 17d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 23d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(editor): accept media drags entering the timeline](https://github.com/getopenscreen/openscreen/commit/6865780f481b529e2fb93c7ec66e03efbd14a929) | EtienneLescot |
| 2026-12-10 | [docs: record Mac legacy and Vivo MCP checks](https://github.com/getopenscreen/openscreen/commit/5813ce5483867806f6944179f8c684ed1f97f53f) | EtienneLescot |
| 2026-12-10 | [docs: record Windows and Mac RC2 incoming updates](https://github.com/getopenscreen/openscreen/commit/8c529e7bf67cfc62f6157667b7bf361abded9813) | EtienneLescot |
| 2026-12-10 | [docs: log three-platform RC2 desktop qualification](https://github.com/getopenscreen/openscreen/commit/92abc8493ec960e88ed8ca34130c338fbeb849a3) | EtienneLescot |
| 2026-12-10 | [fix(macos): pass measured recording duration to Studio](https://github.com/getopenscreen/openscreen/commit/2f0fca2c65299d23e33cb3743348bdea726f156f) | EtienneLescot |
| 2026-12-10 | [fix(windows): prefer software encoders when rendering with WARP](https://github.com/getopenscreen/openscreen/commit/0d0aa7bb26fa32882c486c3e2c078706388ff8f9) | EtienneLescot |
| 2026-12-10 | [test(windows): preflight D3D11 video interfaces](https://github.com/getopenscreen/openscreen/commit/7b3a31b79b8f1f7db1512fcb3cdd015f1d8dd672) | EtienneLescot |
| 2026-12-10 | [fix(windows): require video interfaces before using D3D11VA](https://github.com/getopenscreen/openscreen/commit/79931f596104c52d19237293f0cdcb5c029f9c09) | EtienneLescot |
| 2026-12-10 | [fix(editor): report failed recording timeline saves](https://github.com/getopenscreen/openscreen/commit/eea21cc0acbfebf22acce9911ee28fc3a6ca3587) | EtienneLescot |
| 2026-12-10 | [fix(editor): defer provisional duration during native recording handoff](https://github.com/getopenscreen/openscreen/commit/27751d69f7e6c0063cedd78be91714fc145f032c) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
