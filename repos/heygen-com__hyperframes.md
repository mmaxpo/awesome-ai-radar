# heygen-com/hyperframes

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | HeyGen's framework: write HTML, render video — built for AI agents |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 99.1k |
| 🍴 **Forks** | 9.5k |
| 🐞 **Open issues + PRs** | [277](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.40](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.40) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 567.5 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.40](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.40)
<sub>2026-12-12 · today</sub>

> **HyperFrames v0.10.40**
> Released on 2026-12-12.
> Exports run faster with direct yuv420 video-layer compositing, a faster standard x264 preset, deferred GPU seeks, and faster WAV slicing. Linux doctor checks now report whisper.cpp auto-build readiness clearly, and HDR renders scale oversized clips cleanly.
> **Fixes**
> - **Engine:** A 48 kHz WAV slice whose output cannot be written fails only that render ([d4a6930fd6](https://github.com/heygen-com/hyperframes/commit/d4a6930fd64e3b16650bc71f123af8e730ad52fd), [#10097](https://github.com/heygen-com/hyperframes/pull/10097)).
> - **CLI:** Edit check follows lifted block functions, writes by name and function values ([f2d4fd8e49](https://github.com/heygen-com/hyperframes/commit/f2d4fd8e49b8d12cd7395ec024a131f3796a084a), [#10072](https://github.com/heygen-com/hyperframes/pull/10072)).
> …

### [v0.10.39](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.39)
<sub>2026-12-12 · today</sub>

> **HyperFrames v0.10.39**
> Released on 2026-12-12.
> Video-layer passthrough renders now run with BeginFrame and parallel streaming workers for faster exports. Deleting a clip that closes a gap in Studio now raises one notice instead of two.
> **Fixes**
> - **CLI:** Isolate timeline.e2e in spawn project and split diff-segments test ([ecd51b3938](https://github.com/heygen-com/hyperframes/commit/ecd51b3938a26859aefcce91ff9d4e46e8b4a313), [#10060](https://github.com/heygen-com/hyperframes/pull/10060)).
> - **Studio:** Flush stdout before exiting timeline viewport gate ([f5ab8f2a5e](https://github.com/heygen-com/hyperframes/commit/f5ab8f2a5e3aee2b3aa34d34e78fdcb1d3d8812e), [#10069](https://github.com/heygen-com/hyperframes/pull/10069)).
> …

### [v0.10.38](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.38)
<sub>2026-12-12 · today</sub>

> **HyperFrames v0.10.38**
> Released on 2026-12-12.
> Playing previews keep their cached copy when a clip file is rewritten, preventing sudden playback dropouts. Renders using full Chrome now verify static frames on one tab, and motion blur skips extra discovery scans and callback replays.
> **Features**
> - **CLI:** Export the render's own worker sizing from hyperframes/api ([343639e854](https://github.com/heygen-com/hyperframes/commit/343639e854369240d9d1b2d4ce4421683cf323f6), [#10055](https://github.com/heygen-com/hyperframes/pull/10055)).
> **Fixes**
> …

### [v0.10.37](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.37)
<sub>2026-12-12 · today</sub>

> **HyperFrames v0.10.37**
> Released on 2026-12-12.
> Motion blur no longer redraws WebGL canvases on every pose sample, keeping heavy scenes responsive during renders. Audio effect chains now cap node counts and yield during renders, and Studio caches stay scoped to each project.
> **Fixes**
> - **Core:** Motion blur treats hf-seek as a callback and re-reads static ancestors each frame ([5b1986f10a](https://github.com/heygen-com/hyperframes/commit/5b1986f10a520dec786fe71c4100292a23337f5d), [#10052](https://github.com/heygen-com/hyperframes/pull/10052)).
> - **Audio:** Cap FX chain node count and yield during in-process render ([c300cfd914](https://github.com/heygen-com/hyperframes/commit/c300cfd914a7bda1b3c051377d5963db6b5b8f75), [#10049](https://github.com/heygen-com/hyperframes/pull/10049)).
> …

### [v0.10.36](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.36)
<sub>2026-12-11 · yesterday</sub>

> **HyperFrames v0.10.36**
> Released on 2026-12-11.
> Studio previews on Windows no longer break when the browser disk cache fails. Sealed reloads wait for their frames, and `check` names compositions that never mount.
> **Features**
> - **CLI:** Check names each composition index.html does not mount ([49075fbccf](https://github.com/heygen-com/hyperframes/commit/49075fbccf34bf66671c2a2eb15152f3d15d7f90), [#9940](https://github.com/heygen-com/hyperframes/pull/9940)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [chore: release v0.10.40 (#10105)](https://github.com/heygen-com/hyperframes/commit/529233546147571119dc28a5a8d733bc97ec0278) | miguel-heygen |
| 2026-12-12 | [perf(core): defer GPU hf-seek dispatch until video frames are injecte…](https://github.com/heygen-com/hyperframes/commit/62616e0e5a79f3e83660531a5d23b97e4480524f) | miguel-heygen |
| 2026-12-12 | [fix(engine): a 48 kHz WAV slice whose output cannot be written fails …](https://github.com/heygen-com/hyperframes/commit/d4a6930fd64e3b16650bc71f123af8e730ad52fd) | miguel-heygen |
| 2026-12-12 | [fix(cli): edit check follows lifted block functions, writes by name a…](https://github.com/heygen-com/hyperframes/commit/f2d4fd8e49b8d12cd7395ec024a131f3796a084a) | WaterrrForever |
| 2026-12-12 | [perf(ci): shallow test-studio checkout without LFS and prevent Bun ca…](https://github.com/heygen-com/hyperframes/commit/bc3b0bf27d4691f284dc4b0da36ee08ba65135a1) | miguel-heygen |
| 2026-12-12 | [fix(cli): clarify Linux whisper-cpp doctor status and report missing …](https://github.com/heygen-com/hyperframes/commit/135440eb8b63ad2cc0155a16e841aadc632e9d4c) | miguel-heygen |
| 2026-12-12 | [perf(core): skip stale video grading on export seek and specialize bl…](https://github.com/heygen-com/hyperframes/commit/0b2551737b0895c1127dd6eec7ea9071f77cbee7) | miguel-heygen |
| 2026-12-12 | [perf(engine): encode standard quality x264 with the faster preset (#1…](https://github.com/heygen-com/hyperframes/commit/c1ed3355654adb838dbee783fdaf5f3a52bdcbd8) | miguel-heygen |
| 2026-12-12 | [perf(producer): cache CI setup and parallelize slowest integration su…](https://github.com/heygen-com/hyperframes/commit/f21c58309480973e55ef09e814be8b1c0a4830c0) | miguel-heygen |
| 2026-12-12 | [perf(cli): parallelize slow Chromium test suites and speed up media-r…](https://github.com/heygen-com/hyperframes/commit/47cd7ec2794770ec487793c64e0386f3f13452da) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
