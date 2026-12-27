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
| ⭐ **Stars** | 10.1k |
| 🍴 **Forks** | 738 |
| 🐞 **Open issues + PRs** | [69](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [0.0.0-native.3.0.0.rc.12](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.12) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 327.9 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [0.0.0-native.3.0.0.rc.12](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.12) — OpenScreen 3.0.0-rc.12 (Native Preview) _(pre-release)_
<sub>2026-12-26 · today</sub>

> **OpenScreen 3.0.0-rc.12 (Native Preview)**
> Built from commit `6824180489ec1670802d537ba1d178c83785620b` (`qa/v3.0.0-rc.12`), Developer ID signed and Apple-notarized on macOS.
> **Highlights since 3.0.0-rc.11**
> - **Live Native V3 MCP Server & 100% v2.5 Tool + Embedded Skills Parity (#1848):** Real-time editing on open Studio projects over loopback HTTP and stdio (`mcp-app.json` Named Pipe / Unix domain socket forwarding) with atomic `Ctrl+Z`/`Cmd+Z` undo, multimodal MCP `image` responses (`getFrames`, `getContactSheet`, `getBeforeAfter`), all 94 MCP tools, and embedded read-only skills (`listSkills`/`getSkill`).
> - **Unified Pure-Rust ACP Client & OpenDesign-Style Harness Wizard (#1848):** Replaced the legacy multi-provider LLM chat loop across Windows, macOS, and Linux with a single Rust ACP client (`openscreen-acp`), 6-harness onboarding wizard (with first-class isolated **OpenCode + `fal.ai`** flow), ephemeral Live MCP auto-binding, live tool/thinking/permission cards, and explicit shared `fal.ai` key confirmation UX.
> - **Volume Curve Right-Click Context Menu (#1848):** Fixed right-click inside timeline volume curve lanes across macOS, Linux, and Windows to open the volume menu instead of the clip menu.
> …

### [0.0.0-native.3.0.0.rc.11](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.11) — OpenScreen 3.0.0-rc.11 (Native Preview) _(pre-release)_
<sub>2026-12-26 · yesterday</sub>

> ﻿## OpenScreen 3.0.0-rc.11 (Native Preview)
> Built from commit `3baff9d3a03c38d6404a33464ad32e0858adef6c` (`qa/v3.0.0-rc.11`), Developer ID signed and Apple-notarized on macOS.
> **Fixes since 3.0.0-rc.10**
> - **macOS `J11` (P0) — 10-second Voice & Video Reference capture:** Switched `PresenterSampleWriter` to `AVAssetWriterInputPixelBufferAdaptor` with monotonic `systemUptime` timestamps (`movieTimeScale = 600`), explicit 48 kHz mono 16-bit interleaved LinearPCM `audioOut.audioSettings` + sample-accurate audio retiming, serialized `hardwareQueue` teardown/startup, and CFR VideoToolbox muxing (`-fps_mode cfr -r 30 -video_track_timescale 30000 -allow_sw 1`), fixing `-22` and `-12737` errors on virtual cameras and multi-channel audio inputs.
> - **macOS `J8` (P1) — Native hover tooltips:** Fixed `EditorToolTipContainerView` hover-dwell sync wiping SwiftUI anchors (`hitView !== hostingView`), prioritized exact anchor bounds in `FallbackToolTipOwnerProxy`, and isolated `V4SliderView` accessibility so `"1.0×"` never leaks onto Studio controls.
> - **Windows `J13` (minor):** Tightened vertical spacing in AI Settings Voice & Lip-Sync so the Sync Mode hint stays cleanly unclipped at `960×680`.
> …

### [0.0.0-native.3.0.0.rc.10](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.10) — OpenScreen 3.0.0-rc.10 (Native Preview) _(pre-release)_
<sub>2026-12-26 · yesterday</sub>

> **OpenScreen 3.0.0-rc.10 (Native Preview)**
> Built from commit \
> cffe228167439fca478e9832f0b6d89404cd203\ (\qa/v3.0.0-rc.10\), signed and Apple-notarized on macOS.
> **Fixes since 3.0.0-rc.9**
> - **Transcript V3 — Restore originals (P0):** Accept isolated metadata clones matching original footage after split or duplicate clips (\openscreen-core\), and fix Windows \ConfirmRestore\ state handling when a stale review plan exists from another project.
> - **Linux global shortcut fallback (P0):** Fall back cleanly from \org.freedesktop.portal.GlobalShortcuts\ to a GNOME Wayland custom keybinding (\Ctrl+Shift+O\ -> D-Bus \Application.Activate\, cleaned up on shutdown) and X11 \XGrabKey\.
> …

### [0.0.0-native.3.0.0.rc.9](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.9) — OpenScreen 3.0.0-rc.9 (Native Preview) _(pre-release)_
<sub>2026-12-25 · yesterday</sub>

> **OpenScreen 3.0.0-rc.9**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Fixed since RC8**
> - **Voice & Lip-Sync (Windows, macOS, Linux — PR [#1840](https://github.com/getopenscreen/openscreen/pull/1840))**:
>   - Removed the legacy **Avatar Script Studio** (`dlg.avatar_studio`) and its bottom launch button across all three native platforms.
>   - Aligned **AI Settings → Voice & Lip-Sync** across Windows, macOS, and Linux with the inline 10-second **My video reference** capture card at the top of the panel.
> …

### [0.0.0-native.3.0.0.rc.8](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.8) — OpenScreen 3.0.0-rc.8 (Native Preview) _(pre-release)_
<sub>2026-12-25 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.8**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Fixed since RC7**
> - **Transcript (`TS-30`)**: Recording a longer voice take over a selection no longer causes the following word to disappear from the transcript and captions while its audio remains in the export (`follow_voice` now clamps word expansion to each word's containing clip boundaries).
> - **macOS Transcript & Editor (`J7`, `TS-20`, `TS-15`, `TS-10`)**:
>   - Dismisses the floating **Cut video** contextual pill reliably on `Escape`, outside clicks, losing focus, or closing the view.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(plugin): drop the Codex manifest from the directory edition](https://github.com/getopenscreen/openscreen/commit/8ac78012e3d48314f4f1326e00fda43825574af7) | claude |
| 2026-12-25 | [fix(plugin): split prose blocks on quote depth, setext headings and f…](https://github.com/getopenscreen/openscreen/commit/26104910bf0b6975deed1b387ffe05508525369b) | claude |
| 2026-12-25 | [fix(plugin): check music wording per Markdown block](https://github.com/getopenscreen/openscreen/commit/66871aa6288b5a9ded3cd5b8c27d07445fcab6f4) | claude |
| 2026-12-25 | [fix(plugin): keep the music check inside one list item](https://github.com/getopenscreen/openscreen/commit/b5c107c64dad7f425b6ed97fc2352e48963f5d9a) | claude |
| 2026-12-25 | [fix(plugin): catch music generation across a line break](https://github.com/getopenscreen/openscreen/commit/beb1a1f781dafefab432f8848cad1e3bd2170a37) | claude |
| 2026-12-25 | [fix(plugin): keep music generation out of the directory edition](https://github.com/getopenscreen/openscreen/commit/39027b9004b018090a3552a8fd5fddfbb6cae2aa) | claude |
| 2026-12-24 | [test(qa): list the Transcript V3 computer use cases for Rusuban](https://github.com/getopenscreen/openscreen/commit/d47cede2a70f10b9929822b770a110af54cb722a) | EtienneLescot |
| 2026-12-23 | [fix(qa): migrate RC pilot unit tests to Vitest and apply Biome format…](https://github.com/getopenscreen/openscreen/commit/5c8f9994deadc598c2ec29df1e49f9d485088b33) | EtienneLescot |
| 2026-12-23 | [fix(qa): initialize deriveSha256Checks seen tracking for expectedSha256](https://github.com/getopenscreen/openscreen/commit/a7d4cb0023527458e55fa5999be03671ca6fb483) | EtienneLescot |
| 2026-12-23 | [fix(qa): align Rusuban Cloud schemas and webcam FFmpeg filtergraph](https://github.com/getopenscreen/openscreen/commit/f723c228d4ea5f5aea74adbbc0ed45b15f9b78f0) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
