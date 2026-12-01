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
| ⭐ **Stars** | 8.6k |
| 🍴 **Forks** | 583 |
| 🐞 **Open issues + PRs** | [80](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 49% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 297.0 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [v2.4.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0)
<sub>2026-11-23 · 8d ago</sub>

> If OpenScreen saves you time, a star on the repo helps others find it.
> **What's Changed**
> * fix(linux): record through a version 1 ScreenCast portal by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1538
> * feat(timeline): show each speed region's output duration by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1557
> * feat(editor): add pixel X / Y / Width / Height fields to the crop by @0xmyst3ry in https://github.com/getopenscreen/openscreen/pull/1389
> * docs(testing): log the v2.3.0-rc.1 e2e passes on Windows, macOS and Linux by @EtienneLescot in https://github.com/getopenscreen/openscreen/pull/1565
> …

### [v2.4.0-rc.1](https://github.com/getopenscreen/openscreen/releases/tag/v2.4.0-rc.1) _(pre-release)_
<sub>2026-11-23 · 8d ago</sub>

> **Changes since v2.3.0**
> - fix(linux): record through a version 1 ScreenCast portal
> - fix(linux): take the v1 path on an empty cursor-mode mask
> - feat(timeline): show each speed region's output duration on its pill
> - fix(timeline): show a speed pill's full label on hover when it is cut off
> - feat(editor): add pixel X / Y / Width / Height fields to the crop
> …

### [v2.3.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0)
<sub>2026-11-17 · 14d ago</sub>

> <p align="center">
>   <img src="https://raw.githubusercontent.com/getopenscreen/openscreen/v2.3.0/public/openscreen.png" alt="OpenScreen" width="64" />
> </p>
> **OpenScreen 2.3 gives you more control while recording and a clearer view of every AI edit.** Keep a floating camera preview nearby, pause your narration without ending the take, and follow the agent's work step by step. This release also adds per-clip rotation, Dutch and Polish, and native X11 recording.
> **[Download for Windows, macOS and Linux](https://getopenscreen.com/download/)** · [Full changelog](https://github.com/getopenscreen/openscreen/compare/v2.2.2...v2.3.0)
> Free and open source. MIT licensed. No features behind a paywall.
> …

### [v2.3.0-rc.7](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.7) _(pre-release)_
<sub>2026-11-17 · 14d ago</sub>

> **Changes since v2.3.0-rc.6**
> - fix(preview): keep scrubs playing while a new source loads
> - fix(preview): wait for metadata before resuming queued seeks
> **Full Changelog**: https://github.com/getopenscreen/openscreen/compare/v2.3.0-rc.6...v2.3.0-rc.7

### [v2.3.0-rc.6](https://github.com/getopenscreen/openscreen/releases/tag/v2.3.0-rc.6) _(pre-release)_
<sub>2026-11-17 · 14d ago</sub>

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
| 2026-12-01 | [fix(diagnostics): own the Save Diagnostics panel by the requesting wi…](https://github.com/getopenscreen/openscreen/commit/e0a5f4b0f9fe431ea83f8525f558777e2134a034) | EtienneLescot |
| 2026-12-01 | [fix(i18n): add the Persian strings for managing recordings](https://github.com/getopenscreen/openscreen/commit/71429489b1a4cc10bc8cfa52f47c8d266337d226) | EtienneLescot |
| 2026-12-01 | [docs(recordings): keep the English anchor and clarify two checklist s…](https://github.com/getopenscreen/openscreen/commit/4faee5bd764a6605e11df03a1bb51b8dfcf41ff4) | EtienneLescot |
| 2026-12-01 | [fix(recordings): key takes by their real folder and re-check the open…](https://github.com/getopenscreen/openscreen/commit/3695c89d4a5bdeb842f7e88b317ae0b5c367a09c) | EtienneLescot |
| 2026-12-01 | [fix(recordings): drop stale delete results and listings in the manage…](https://github.com/getopenscreen/openscreen/commit/7392ddff50a0c7b4f608e1d1ec54d62c6b9cfd68) | EtienneLescot |
| 2026-12-01 | [fix(ui): grey out a disabled danger button](https://github.com/getopenscreen/openscreen/commit/91dcc84991c3c402bc01bce627e95cdb5ee47eba) | marcgabe15 |
| 2026-12-01 | [fix(i18n): add the Dutch and Polish strings for managing recordings](https://github.com/getopenscreen/openscreen/commit/7b0f83ba47b60d3f2ab5b398a43027243d525208) | marcgabe15 |
| 2026-12-01 | [fix(recordings): keep the open project's takes out of a delete](https://github.com/getopenscreen/openscreen/commit/33317d70922481b369302f98489501c1be0f3d43) | marcgabe15 |
| 2026-12-01 | [fix(recordings): validate the delete payload at the IPC boundary](https://github.com/getopenscreen/openscreen/commit/a1fe6002cd056cdab41609ba6fa7b55728ecd2f1) | EtienneLescot |
| 2026-12-01 | [feat(recordings): list every recording and delete several at once](https://github.com/getopenscreen/openscreen/commit/71d90db06a09632504dd5eef396288bdd5c0dbc6) | marcgabe15 |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
