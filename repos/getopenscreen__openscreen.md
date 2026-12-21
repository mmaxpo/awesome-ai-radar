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
| ⭐ **Stars** | 9.8k |
| 🍴 **Forks** | 712 |
| 🐞 **Open issues + PRs** | [114](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 312.8 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.5.1-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.1-rc.1) _(pre-release)_
<sub>2026-12-12 · 9d ago</sub>

> **Changes since v2.5.0**
> - fix(linux): libva < 2.22 vaMapBuffer2 compatibility shim
> - fix(linux): make the vaMapBuffer2 shim's function pointers atomic
> - fix(linux): keep the caller's RTLD_NEXT origin through the dlsym shim
> - fix(linux): recover Wayland recording without cursor metadata
> - fix(macos): recover exited captures before starting another
> …

### [v2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0)
<sub>2026-12-11 · 10d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * chore(release): release v2.4.0 into main by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1662
> * chore(plugin): get the plugin ready for Claude's plugin directory by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1685
> * fix(plugin): read a mirror key pasted with CRLF line ends by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1686
> * feat(plugin): mirror a skills-only edition for Claude's plugin directory by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1687
> …

### [v2.5.0-rc.3](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.3) _(pre-release)_
<sub>2026-12-11 · 10d ago</sub>

> **Changes since v2.5.0-rc.2**
> - fix(macos): pass measured recording duration to Studio
> - fix(editor): accept media drags entering the timeline
> - fix(linux): show the recorder and Studio when Wayland loads
> - test: cover the Wayland Studio load event
> - fix(linux): wait for the Wayland countdown renderer
> …

### [v2.5.0-rc.2](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.2) _(pre-release)_
<sub>2026-12-10 · 10d ago</sub>

> **Changes since v2.5.0-rc.1**
> - fix(linux): libva < 2.22 vaMapBuffer2 compatibility shim
> - fix(linux): make the vaMapBuffer2 shim's function pointers atomic
> - fix(linux): keep the caller's RTLD_NEXT origin through the dlsym shim
> - fix(linux): recover Wayland recording without cursor metadata
> - fix(macos): recover exited captures before starting another
> …

### [v2.5.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0-rc.1) _(pre-release)_
<sub>2026-12-10 · 11d ago</sub>

> **Changes since v2.4.0**
> - chore(release): release v2.4.0 into main
> - chore(plugin): get the plugin ready for Claude's plugin directory
> - fix(plugin): publish the mirror from main only, and keep PR checks out of its queue
> - fix(plugin): queue only main's runs for publication, and publish main's tip
> - fix(plugin): read a mirror key pasted with CRLF line ends, and say when the key is unreadable
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(compositor): bound flat tap cache reuse and tighten edge check](https://github.com/getopenscreen/openscreen/commit/211cfab73c777d37fb39f1400e1170b10bd1cb71) | EtienneLescot |
| 2026-12-12 | [fix(compositor): address CodeRabbit cache safety and tap matching rev…](https://github.com/getopenscreen/openscreen/commit/5d9219eb530aa38094668c3c357e5b36638e0f54) | EtienneLescot |
| 2026-12-12 | [perf(compositor): cache 3D cursor & device frames and specialize Meta…](https://github.com/getopenscreen/openscreen/commit/768fdae3976cb1a8d5756656bcca3a85423ca1d2) | EtienneLescot |
| 2026-12-12 | [fix(export): make loudness cache wait cancellable and cancel audio jo…](https://github.com/getopenscreen/openscreen/commit/77c78f7206989a31b59450192bb2da1e526058c3) | EtienneLescot |
| 2026-12-12 | [fix(export): cancel audio jobs cooperatively and harden perf check sc…](https://github.com/getopenscreen/openscreen/commit/48eb243c2f3f3b0c888c5f1e74cf59fd387ee777) | EtienneLescot |
| 2026-12-12 | [perf(export): overlap clip audio jobs, skip quiet true-peak blocks, a…](https://github.com/getopenscreen/openscreen/commit/8b9d7493f03bf7c771cbbc7039ce8a3452b043e3) | EtienneLescot |
| 2026-12-11 | [chore(release): release v2.5.0 into main](https://github.com/getopenscreen/openscreen/commit/38e325f3de81d42e3ef1c0cb04e68d2165de91a3) | github-actions[bot] |
| 2026-12-11 | [docs(qa): document update-check skip reasons in RC3 rows](https://github.com/getopenscreen/openscreen/commit/ce1bc99ee472cbdd1f0d7beeeead58678fb3322d) | EtienneLescot |
| 2026-12-11 | [docs(qa): log v2.5.0-rc.3 cross-platform E2E qualification results](https://github.com/getopenscreen/openscreen/commit/e666566a855b32b10704252b385989fdc1981829) | EtienneLescot |
| 2026-12-10 | [fix(cursor): pass allow_edit_stand_in in edit replacement test](https://github.com/getopenscreen/openscreen/commit/b00c4a870b15d4a5ae80d74bcaa93e9dcf3ac7c5) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
