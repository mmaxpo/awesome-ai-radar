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
| ⭐ **Stars** | 9.9k |
| 🍴 **Forks** | 726 |
| 🐞 **Open issues + PRs** | [112](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [0.0.0-native.3.0.0.rc.6](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.6) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 334.6 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [0.0.0-native.3.0.0.rc.6](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.6) — OpenScreen 3.0.0-rc.6 (Native Preview) _(pre-release)_
<sub>2026-12-23 · today</sub>

> **OpenScreen 3.0.0-rc.6**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Voice and transcript**
> - The transcript of a new recording now only reads your microphone. System sound and imported audio tracks stay out of it. Older recordings hold both sounds in one track, so their transcript can still contain system sound.
> - Passages are now sent for voice generation together instead of one after the other.
> - A single regenerated word is no longer read too fast.
> …

### [0.0.0-native.3.0.0.rc.5](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.5) — OpenScreen 3.0.0-rc.5 (Native Preview) _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> **OpenScreen 3.0.0-rc.5**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Update if you use RC4**
> In RC4, deleting a project could also offer to delete videos you had imported into it. RC5 only offers recordings that OpenScreen made and that no other project uses. Deleted recordings go to the trash, and OpenScreen tells you if that fails.
> **New Transcript panel**
> - The transcript is now one continuous text on all three systems. Cuts appear struck through, and each one can be restored.
> …

### [0.0.0-native.3.0.0.rc.4](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.4) — OpenScreen 3.0.0-rc.4 (Native Preview) _(pre-release)_
<sub>2026-12-22 · yesterday</sub>

> **OpenScreen 3.0.0-rc.4**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Windows camera fix**
> - If you choose OBS Virtual Camera, OpenScreen uses it for the floating preview and recording. The preview now opens OBS through DirectShow, including when you restart OpenScreen with OBS saved as your camera.
> - When your saved camera is unavailable, the recording bar prompts you to select another camera or turn the camera off. This prevents a different camera from opening unexpectedly.
> This change covers camera selection on Windows. The macOS and Linux packages include the same version update.
> …

### [0.0.0-native.3.0.0.rc.3](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.3) — OpenScreen 3.0.0-rc.3 (Native Preview) _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.3**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Changes since RC2**
> - When a camera clip replaces only part of a recording, the Windows and Mac previews now keep the last screen frame on the correct side of the cut. This addresses a mismatch seen while seeking in the editor.
> - On macOS, the recording bar hides while you select a source in Apple’s picker. Studio also fits above the Dock on smaller displays and uses its window size when laying out the timeline.
> - The recording bar and editor can share a verified update download. This fixes a race that could send Linux users to a browser instead of offering installation.
> …

### [0.0.0-native.3.0.0.rc.2](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.2) — OpenScreen 3.0.0-rc.2 (Native Preview) _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.2**
> This native preview is for people testing OpenScreen 3 on Windows x64, Apple silicon and Linux x86-64. **Keep a backup of your projects and recordings.** The stable release remains [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0).
> **What changed since RC1**
> - Recording a second take can add it to the current project or start a new one. On GNOME Wayland, the recording controls and floating camera preview hide during capture.
> - Windows now keeps the dragged media card visible over the timeline. Linux shows thumbnails for imported images and preserves later camera layouts when you delete an earlier change.
> - The Mac editor handles fragmented Windows recordings and keeps inserted captions aligned during frame holds.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(qa): migrate RC pilot unit tests to Vitest and apply Biome format…](https://github.com/getopenscreen/openscreen/commit/5c8f9994deadc598c2ec29df1e49f9d485088b33) | EtienneLescot |
| 2026-12-23 | [fix(qa): initialize deriveSha256Checks seen tracking for expectedSha256](https://github.com/getopenscreen/openscreen/commit/a7d4cb0023527458e55fa5999be03671ca6fb483) | EtienneLescot |
| 2026-12-23 | [fix(qa): align Rusuban Cloud schemas and webcam FFmpeg filtergraph](https://github.com/getopenscreen/openscreen/commit/f723c228d4ea5f5aea74adbbc0ed45b15f9b78f0) | EtienneLescot |
| 2026-12-23 | [feat(qa): add Refract v2 SSOT starter pack, golden timecode fixture g…](https://github.com/getopenscreen/openscreen/commit/4114c673c83ed5116925ca28986dfd816ccfdabc) | EtienneLescot |
| 2026-12-23 | [ci(discord): tag a pull request by each reviewer's latest verdict](https://github.com/getopenscreen/openscreen/commit/cf871774d381544c569b263acb9597519bbad91f) | EtienneLescot |
| 2026-12-23 | [ci(discord): post each review once, including on closed pull requests](https://github.com/getopenscreen/openscreen/commit/b5f9d13448b2875c54819d4a85ae38da7deee367) | EtienneLescot |
| 2026-12-23 | [ci(release): control who starts a release instead of approving each job](https://github.com/getopenscreen/openscreen/commit/856c176c536ece36c62b20a03e92aef65c208754) | EtienneLescot |
| 2026-12-23 | [ci(discord): poll pull request reviews instead of receiving fork events](https://github.com/getopenscreen/openscreen/commit/736e57cbc83b8008854970341b5cd58f86720365) | EtienneLescot |
| 2026-12-12 | [fix(compositor): bound flat tap cache reuse and tighten edge check](https://github.com/getopenscreen/openscreen/commit/211cfab73c777d37fb39f1400e1170b10bd1cb71) | EtienneLescot |
| 2026-12-12 | [fix(compositor): address CodeRabbit cache safety and tap matching rev…](https://github.com/getopenscreen/openscreen/commit/5d9219eb530aa38094668c3c357e5b36638e0f54) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
