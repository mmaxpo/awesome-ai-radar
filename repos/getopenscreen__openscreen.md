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
| ⭐ **Stars** | 10.2k |
| 🍴 **Forks** | 753 |
| 🐞 **Open issues + PRs** | [25](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [0.0.0-native.3.0.0.rc.15](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.15) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 344.2 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [0.0.0-native.3.0.0.rc.15](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.15) — OpenScreen 3.0.0-rc.15 (Native Preview) _(pre-release)_
<sub>2026-12-29 · today</sub>

> **OpenScreen 3.0.0-rc.15 (Native Preview)**
> Native V3 preview release for **Windows x64**, **macOS Apple Silicon (Developer ID signed & notarized)**, and **Linux x86_64** built from `d27a5c1f6` (`codex/rc3-native-integration`).
> **Highlights**
> - **Pro Webcam Cutout + Apple Silicon CoreML ANE & Cross-OS Export Acceleration:** Offline Apache-2.0 `pp_humansegv2_lite_320x192.onnx` bundled across all 3 OSes, `RGBA16Float` 3×3 RGB Color Guided Filter, 8-tap in-shader edge decontamination, mask-weighted Vogel background blur (zero foreground bleed), macOS CoreML-enabled ONNX Runtime `1.27.1` (`minos 13.0`), 3-OS async non-blocking preview ping-pong, and lookahead parallel export segmentation (`+1.8%` vs Cutout OFF on Apple M1 VideoToolbox + CoreML, `2.00×` speedup on Windows `h264_nvenc`, `+8.6%` on Linux `h264_vaapi`).
> - **Pure-Rust Speaker Echo Cancellation (AEC3 SSOT across Win/Mac/Linux):** Separated 48 kHz `-voice.wav` and `-system.wav` stems (`sonora` WebRTC AEC3), zero OS volume ducking / Bluetooth A2DP downgrade, non-destructive Audio Inspector toggle, DeepFilterNet3 & Whisper STT synergy, and Preview == Export parity.
> - **Linux 4K60 PipeWire DMA-BUF/VA-API & Full Hyprland IPC Support:** LINEAR DMA-BUF real `lseek` sizing to VA-API import, threaded `sws_scale_frame`, arrival-slot frame timestamping, instant Device Settings camera/mic stream release, and Hyprland-gated IPC cursor telemetry + `restore_token` + Restart guard.
> …

### [v0.0.0-onnxruntime-1.27.1-coreml](https://github.com/getopenscreen/openscreen/releases/tag/v0.0.0-onnxruntime-1.27.1-coreml) — ONNX Runtime 1.27.1 (CoreML + CPU), macOS arm64 (internal) _(pre-release)_
<sub>2026-12-28 · today</sub>

> ﻿**Not a product release.** A place to host one build dependency on a permanent public URL, the same way `v0.0.0-onnxruntime-1.27.1` and `v0.0.0-stt-models` host prebuilt runtime assets. `v0.0.0-*` tags are excluded from `build.yml`'s release matrix and this is marked as a prerelease, so no package-manager workflow acts on it.
> `v0.0.0-onnxruntime-1.27.1` (CPU-only) is intentionally preserved untouched so older commits keep building.
> **What this is**
> `libonnxruntime` **1.27.1** for macOS arm64, built from source with **CoreML EP + CPU EP** (`-Donnxruntime_USE_COREML=ON`) and the deployment target pinned to `13.0` (`minimumSystemVersion` in `electron-builder.json5`).
> Microsoft's own `onnxruntime-osx-arm64-1.27.1.tgz` is built for **macOS 14**, which `scripts/before-pack.cjs` refuses to package against our `13.0` floor. Enabling CoreML EP lets OpenScreen's bundled pro portrait matting run on Apple Silicon's Apple Neural Engine (~4–6 ms, 0 GPU contention) while preserving `minos 13.0` (with macOS 14.4+/15+ CoreML classes weak-imported behind `@available` guards) and automatic CPU EP fallback.
> **Provenance**
> …

### [0.0.0-native.3.0.0.rc.14](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.14) — OpenScreen 3.0.0-rc.14 (Native Preview) _(pre-release)_
<sub>2026-12-27 · yesterday</sub>

> **OpenScreen 3.0.0-rc.14 (Native Preview)**
> Built from commit `adf5330b0213206299b5276d4e6df4f82c45b5ec` (`qa/v3.0.0-rc.14`), Developer ID signed and Apple-notarized on macOS.
> **Highlights since 3.0.0-rc.13**
> - **Windows ACP Permission & Auth Cards on Compact Chat Heights (#1858):** Fixed `acp-perm-card-suppressed-below-400px-chat-height`, caught during RC13 Windows QA (`1320x790` viewport / `392x341` ACP chat panel height with a pinned Plan). Introduced the `compute_acp_chat_chrome_layout` vertical priority solver in `crates/openscreen-win/src/acp_ui.rs` and wired it into `crates/openscreen-win/src/ui_model.rs` so active permission request cards (`Allow once` / `Allow always` / `Deny`) and authentication remediation cards always stay inside panel bounds, non-overlapping, rendered, and UIA-clickable across all window sizes and layout tiers.
> - **Regression Coverage:** Added unit and geometry/UIA regression tests covering compact chat heights, multi-viewport tiers, and auth remediation card visibility (289/289 `openscreen-win` tests passing).
> **Checksums (SHA-256)**
> …

### [0.0.0-native.3.0.0.rc.13](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.13) — OpenScreen 3.0.0-rc.13 (Native Preview) _(pre-release)_
<sub>2026-12-27 · yesterday</sub>

> **OpenScreen 3.0.0-rc.13 (Native Preview)**
> Built from commit `98bf807daa557a9e729ce1302e3498f5dbf649d7` (`qa/v3.0.0-rc.13`), Developer ID signed and Apple-notarized on macOS.
> **Highlights since 3.0.0-rc.12**
> **P0 Blockers Fixed (#1856)**
> - **OpenCode Managed Install `SHA256SUMS` 404 & Archive Extraction (Shared):** Point `opencode_managed_install_spec` at `SHA256SUMS` with an automatic HTTP 404 fallback to `checksums.txt`, unify GNU/BSD/relative-path checksum manifest parsing in `openscreen-acp`, and fix Windows PowerShell `Expand-Archive` fallback in `acp_runtime.rs`.
> - **Bounded Streaming `getAudioReport` (Shared):** Remove the hardcoded `86400s` `decode_clip_audio` decode path in `audio_report.rs` that caused multi-gigabyte OOM spikes and replace full-file PCM buffering with bounded 20-second sliding-window streaming (<25 MB peak RAM) and FFmpeg pipe streaming.
> …

### [0.0.0-native.3.0.0.rc.12](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.12) — OpenScreen 3.0.0-rc.12 (Native Preview) _(pre-release)_
<sub>2026-12-26 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.12 (Native Preview)**
> Built from commit `6824180489ec1670802d537ba1d178c83785620b` (`qa/v3.0.0-rc.12`), Developer ID signed and Apple-notarized on macOS.
> **Highlights since 3.0.0-rc.11**
> - **Live Native V3 MCP Server & 100% v2.5 Tool + Embedded Skills Parity (#1848):** Real-time editing on open Studio projects over loopback HTTP and stdio (`mcp-app.json` Named Pipe / Unix domain socket forwarding) with atomic `Ctrl+Z`/`Cmd+Z` undo, multimodal MCP `image` responses (`getFrames`, `getContactSheet`, `getBeforeAfter`), all 94 MCP tools, and embedded read-only skills (`listSkills`/`getSkill`).
> - **Unified Pure-Rust ACP Client & OpenDesign-Style Harness Wizard (#1848):** Replaced the legacy multi-provider LLM chat loop across Windows, macOS, and Linux with a single Rust ACP client (`openscreen-acp`), 6-harness onboarding wizard (with first-class isolated **OpenCode + `fal.ai`** flow), ephemeral Live MCP auto-binding, live tool/thinking/permission cards, and explicit shared `fal.ai` key confirmation UX.
> - **Volume Curve Right-Click Context Menu (#1848):** Fixed right-click inside timeline volume curve lanes across macOS, Linux, and Windows to open the volume menu instead of the clip menu.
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
