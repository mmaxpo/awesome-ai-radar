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
| ⭐ **Stars** | 9.3k |
| 🍴 **Forks** | 667 |
| 🐞 **Open issues + PRs** | [90](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 303.0 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0)
<sub>2026-12-11 · today</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * chore(release): release v2.4.0 into main by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1662
> * chore(plugin): get the plugin ready for Claude's plugin directory by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1685
> * fix(plugin): read a mirror key pasted with CRLF line ends by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1686
> * feat(plugin): mirror a skills-only edition for Claude's plugin directory by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1687
> …

### [v2.5.0-rc.3](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.3) _(pre-release)_
<sub>2026-12-11 · today</sub>

> **Changes since v2.5.0-rc.2**
> - fix(macos): pass measured recording duration to Studio
> - fix(editor): accept media drags entering the timeline
> - fix(linux): show the recorder and Studio when Wayland loads
> - test: cover the Wayland Studio load event
> - fix(linux): wait for the Wayland countdown renderer
> …

### [v2.5.0-rc.2](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.2) _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> **Changes since v2.5.0-rc.1**
> - fix(linux): libva < 2.22 vaMapBuffer2 compatibility shim
> - fix(linux): make the vaMapBuffer2 shim's function pointers atomic
> - fix(linux): keep the caller's RTLD_NEXT origin through the dlsym shim
> - fix(linux): recover Wayland recording without cursor metadata
> - fix(macos): recover exited captures before starting another
> …

### [v2.5.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.1) _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> **Changes since v2.4.0**
> - chore(release): release v2.4.0 into main
> - chore(plugin): get the plugin ready for Claude's plugin directory
> - fix(plugin): publish the mirror from main only, and keep PR checks out of its queue
> - fix(plugin): queue only main's runs for publication, and publish main's tip
> - fix(plugin): read a mirror key pasted with CRLF line ends, and say when the key is unreadable
> …

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 17d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [chore(release): release v2.5.0 into main](https://github.com/getopenscreen/openscreen/commit/38e325f3de81d42e3ef1c0cb04e68d2165de91a3) | github-actions[bot] |
| 2026-12-11 | [docs(qa): document update-check skip reasons in RC3 rows](https://github.com/getopenscreen/openscreen/commit/ce1bc99ee472cbdd1f0d7beeeead58678fb3322d) | EtienneLescot |
| 2026-12-11 | [docs(qa): log v2.5.0-rc.3 cross-platform E2E qualification results](https://github.com/getopenscreen/openscreen/commit/e666566a855b32b10704252b385989fdc1981829) | EtienneLescot |
| 2026-12-10 | [fix(cursor): pass allow_edit_stand_in in edit replacement test](https://github.com/getopenscreen/openscreen/commit/b00c4a870b15d4a5ae80d74bcaa93e9dcf3ac7c5) | EtienneLescot |
| 2026-12-10 | [fix(cursor): preserve telemetry through sidecar rewrites](https://github.com/getopenscreen/openscreen/commit/4f78006ae0ba12a9355b277147136162d7205fc6) | EtienneLescot |
| 2026-12-10 | [fix(cursor): refresh telemetry changed after clip prefetch](https://github.com/getopenscreen/openscreen/commit/48919fd8fff23e324c3fd88d4b1b8547b4392de4) | EtienneLescot |
| 2026-12-10 | [fix(cursor): preserve the outgoing spring and defer rapid trim builds](https://github.com/getopenscreen/openscreen/commit/f0f7a09e9db206bcd50456d7553634a97f472e5a) | EtienneLescot |
| 2026-12-10 | [fix(cursor): bound smoothing variants and invalidate stale telemetry](https://github.com/getopenscreen/openscreen/commit/97be5f8be5a7115e94a68ce4ac144261239d654a) | EtienneLescot |
| 2026-12-10 | [fix(macos): use panel windows for overlays over full-screen Spaces](https://github.com/getopenscreen/openscreen/commit/67d615d64b2208ae37a229054ac4760d342830ab) | EtienneLescot |
| 2026-12-10 | [fix(chat): bind queued auto-enhance prompt to its project](https://github.com/getopenscreen/openscreen/commit/5d4f52ed697edaa7e60aaf2c3df1d0d0891a7e21) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
