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
| ⭐ **Stars** | 10.3k |
| 🍴 **Forks** | 762 |
| 🐞 **Open issues + PRs** | [32](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [0.0.0-native.3.0.0.rc.19](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.19) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 346.7 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [0.0.0-native.3.0.0.rc.19](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.19) — OpenScreen 3.0.0-rc.19 (Native V3) _(pre-release)_
<sub>2026-12-31 · today</sub>

> ﻿# OpenScreen 3.0.0-rc.19 (Native V3 Pre-Release)
> Signed & Apple-notarized Native V3 release candidate built from commit `4c48c5fb4696f495ed744e7043a2f003887b3862` via [release-native.yml run #52879537691](https://github.com/getopenscreen/openscreen/actions/runs/52879537691).
> **Highlights Since 3.0.0-rc.18**
> - **Windows Flat Primary CTAs (#1889):** Removed offset green glow rectangles and specular rims from active `Export` and `Start Recording` buttons, matching macOS/Linux flat `brand` / `brand_lo` pills with homogeneous dark `accent_on` ink on both icon/dot and label (preserving `1.5px` high-contrast borders when `prefers_opaque()` and muted `surface_2` + `1px` border when export is disabled).
> - **Windows Sober Borders (#1889):** Replaced directional specular rims on inline header controls (`Media | Edit | Record` mode switcher and `Presets`) with clean uniform `1.0px` `tokens.border` (`1.5px` high-contrast when `prefers_opaque()`), and toned down Dark-mode elevated floating surface top highlights from `0.16`/`0.12` to `0.06` (`elevated`) / `tokens.border` (`!elevated`) with a gentler `(0.0, 0.35, 1.0)` gradient stop.
> - **Windows Centered Caption Buttons (#1889):** Replaced `46×57` full-height hit rects with balanced `40×30` vertically centered pills (`4px` gap, `10px` edge inset, preserving `138px` reserve in LTR & RTL), crisp rounded hover/pressed pills, and exact geometric glyph centering (`—`, `□`/`❐`, `×`) while keeping surrounding titlebar space draggable (`HTCAPTION`).
> …

### [0.0.0-native.3.0.0.rc.18](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.18) — OpenScreen 3.0.0-rc.18 (Native V3) _(pre-release)_
<sub>2026-12-30 · today</sub>

> ﻿# OpenScreen 3.0.0-rc.18 (Native V3 Pre-Release)
> Signed & Apple-notarized Native V3 release candidate built from commit `1d3835bbf833508965ce50576a5981850ef630a8` via [release-native.yml run #52757499741](https://github.com/getopenscreen/openscreen/actions/runs/52757499741).
> **Highlights Since 3.0.0-rc.17**
> - **Windows Multi-Line HUD Tooltips (#1887):** Wrapped long HUD button tooltips (e.g. Cursor, Open Studio, Hide recording bar) cleanly onto multiple lines inside HUD bounds in both horizontal and vertical modes with zero left/right clipping.
> - **OS Taskbar & Dock Persistence on HUD Hide (#1887):** Preserved a single OpenScreen Taskbar/Dock icon when hiding or minimizing the HUD across Windows, macOS, and Linux, with clean restoration on Taskbar/Dock/Tray click, macOS startup Dock registration and HUD visibility on deactivate, Windows preview camera handoff guard across capture startup, and Linux unminimize() cleanup before remap.
> - **Standalone Foreground Tray About & Diagnostics (#1887):** Opening About OpenScreen from the system tray while in HUD mode now opens a standalone themed foreground About window without launching the Editor or unhiding/closing the HUD, including standalone Diagnostics-saved confirmation on Linux when the HUD is hidden or minimized.
> …

### [0.0.0-native.3.0.0.rc.17](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.17) — OpenScreen 3.0.0-rc.17 (Native V3) _(pre-release)_
<sub>2026-12-30 · yesterday</sub>

> **OpenScreen 3.0.0-rc.17 (Native V3 Pre-Release)**
> Signed & Apple-notarized Native V3 release candidate built from commit `2e180b45d1c2eccabc16a6a8037ce35da35f8cf4` via [release-native.yml run #52661388347](https://github.com/getopenscreen/openscreen/actions/runs/52661388347).
> **Highlights Since 3.0.0-rc.16**
> - **Purple Freeze-Hold Clip Scrub Performance (#1883):** Pinned static `is_synth_speech()` screen decode to frame 0 (bucket 0) on Windows & Linux live preview bridges while keeping real camera, L1 GOP cache, programme time, captions, cursor, and animations advancing; switched freeze-frame holds (`settings_store`) and MCP image stills (`mcp_runtime`) to scrub-friendly short GOPs (`-g 12`, no B-frames) across all 3 OSes; propagated `WebcamDecodeResp.real_fps` into stream caches; decoupled `cam_fast_keyframe`; and deferred intermediate `present_committed()` calls in `timeline_walk::decode_seek_forward`.
> - **Linux GTK4 Timeline Marker Crash Fix (#1883):** Fixed P0 `RefCell already borrowed` panic on Delete/BackSpace/Escape for selected timeline markers (`widgets/timeline.rs`) plus sibling `RefMut` fixes in `widgets/hud.rs` and `gpu_surface.rs`.
> - **Linux PangoCairo RTL Shaping & Fallback (#1883):** Migrated timeline text rendering to `pangocairo` for full HarfBuzz Persian (`fa`) RTL shaping and Latin/symbol fallback (zero tofu boxes), plus localized `Audio` prompt and cold-boot `Output` badge.
> …

### [0.0.0-native.3.0.0.rc.16](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.16) — OpenScreen 3.0.0-rc.16 (Native Preview) _(pre-release)_
<sub>2026-12-29 · yesterday</sub>

> **OpenScreen 3.0.0-rc.16 (Native Preview)**
> Native V3 preview release for **Windows x64**, **macOS Apple Silicon (Developer ID signed & notarized)**, and **Linux x86_64** built from `697cbb203` (`codex/rc3-native-integration`).
> **Highlights**
> - **Mix Stereo → Mono (`#1868`):** Non-destructive Audio Inspector toggle (`aud.mix_to_mono`) downmixing stereo inputs (`m = 0.5 * (L + R)` into L & R) before DeepFilterNet3 Voice Enhance, loudness metering, and true-peak limiting across Windows WASAPI, macOS CoreAudio, Linux PipeWire, timeline waveforms, MCP, and export — fixing single-channel R-only / L-only XLR & audio-interface captures with zero unilateral silence.
> - **Selectable LUFS Loudness Normalization Presets (`#1853`, `#1860`):** Choose between **Off**, **Broadcast (−23 LUFS)**, **Podcast (−16 LUFS, default)**, **YouTube (−14 LUFS)**, and **Loud (−12 LUFS)** across Audio Inspector (`aud.loudness_preset`), live playback on all 3 OSes, timeline waveforms, Style Presets, MCP, and export — preserving exact `-16 LUFS` default parity and post-mono BS.1770-4 accuracy.
> - **Voice Enhance Precision & ACP Cancellation (`#1852`, `#1867`):** Upgraded DeepFilterNet3 attenuation thresholds (`-15 / 35 / 35`) and 30 ms (`1440`-sample) offline export lookahead alignment + final partial-hop flush; ACP `session/cancel` immediately answers pending and late in-flight permission requests cleanly.
> …

### [0.0.0-native.3.0.0.rc.15](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.15) — OpenScreen 3.0.0-rc.15 (Native Preview) _(pre-release)_
<sub>2026-12-29 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.15 (Native Preview)**
> Native V3 preview release for **Windows x64**, **macOS Apple Silicon (Developer ID signed & notarized)**, and **Linux x86_64** built from `d27a5c1f6` (`codex/rc3-native-integration`).
> **Highlights**
> - **Pro Webcam Cutout + Apple Silicon CoreML ANE & Cross-OS Export Acceleration:** Offline Apache-2.0 `pp_humansegv2_lite_320x192.onnx` bundled across all 3 OSes, `RGBA16Float` 3×3 RGB Color Guided Filter, 8-tap in-shader edge decontamination, mask-weighted Vogel background blur (zero foreground bleed), macOS CoreML-enabled ONNX Runtime `1.27.1` (`minos 13.0`), 3-OS async non-blocking preview ping-pong, and lookahead parallel export segmentation (`+1.8%` vs Cutout OFF on Apple M1 VideoToolbox + CoreML, `2.00×` speedup on Windows `h264_nvenc`, `+8.6%` on Linux `h264_vaapi`).
> - **Pure-Rust Speaker Echo Cancellation (AEC3 SSOT across Win/Mac/Linux):** Separated 48 kHz `-voice.wav` and `-system.wav` stems (`sonora` WebRTC AEC3), zero OS volume ducking / Bluetooth A2DP downgrade, non-destructive Audio Inspector toggle, DeepFilterNet3 & Whisper STT synergy, and Preview == Export parity.
> - **Linux 4K60 PipeWire DMA-BUF/VA-API & Full Hyprland IPC Support:** LINEAR DMA-BUF real `lseek` sizing to VA-API import, threaded `sws_scale_frame`, arrival-slot frame timestamping, instant Device Settings camera/mic stream release, and Hyprland-gated IPC cursor telemetry + `restore_token` + Restart guard.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [docs: align PR template pause wording with CONTRIBUTING.md](https://github.com/getopenscreen/openscreen/commit/ac7432253fc5a1addd341ca4183c360135977e71) | EtienneLescot |
| 2026-12-29 | [docs: pause Electron issues and PRs until v3.0.0 on Jan 12](https://github.com/getopenscreen/openscreen/commit/a53218879d5ff9db8463cafaf0ec7a7ea3c14e90) | EtienneLescot |
| 2026-12-28 | [fix(plugin): keep setup and shell instructions out of the directory s…](https://github.com/getopenscreen/openscreen/commit/468e5aa3a595866e2aeb894b29c1cfd945b1334a) | EtienneLescot |
| 2026-12-28 | [fix(plugin): align directory exclusions and portable paths with the n…](https://github.com/getopenscreen/openscreen/commit/1407950af7803b4489a65c469871b24d244b97a7) | EtienneLescot |
| 2026-12-28 | [fix(plugin): keep the Claude directory mirror text-only](https://github.com/getopenscreen/openscreen/commit/b2fe4377d12393c96fa36e687de687dcece8cda0) | EtienneLescot |
| 2026-12-25 | [fix(plugin): drop the Codex manifest from the directory edition](https://github.com/getopenscreen/openscreen/commit/8ac78012e3d48314f4f1326e00fda43825574af7) | claude |
| 2026-12-25 | [fix(plugin): split prose blocks on quote depth, setext headings and f…](https://github.com/getopenscreen/openscreen/commit/26104910bf0b6975deed1b387ffe05508525369b) | claude |
| 2026-12-25 | [fix(plugin): check music wording per Markdown block](https://github.com/getopenscreen/openscreen/commit/66871aa6288b5a9ded3cd5b8c27d07445fcab6f4) | claude |
| 2026-12-25 | [fix(plugin): keep the music check inside one list item](https://github.com/getopenscreen/openscreen/commit/b5c107c64dad7f425b6ed97fc2352e48963f5d9a) | claude |
| 2026-12-25 | [fix(plugin): catch music generation across a line break](https://github.com/getopenscreen/openscreen/commit/beb1a1f781dafefab432f8848cad1e3bd2170a37) | claude |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
