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
| ⭐ **Stars** | 101.8k |
| 🍴 **Forks** | 9.7k |
| 🐞 **Open issues + PRs** | [289](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.41](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.41) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 568.1 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.41](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.41)
<sub>2026-12-13 · today</sub>

> **HyperFrames v0.10.41**
> Released on 2026-12-13.
> Long-running render processes no longer leak memory between renders. Renders on Linux with no fonts now fail with a clear reason instead of blank text, a Chrome that crashes opening a render page says why, output downloads no longer crash, and parallel capture workers start together. Studio notices file changes without reading the disk, and lint and craft checks raise fewer false alarms.
> **Fixes**
> - **Producer:** Release per-render worker diagnostics and probe cache promises ([a322336ce3](https://github.com/heygen-com/hyperframes/commit/a322336ce30b58a58adfea6249639a843d7fbe6f), [#10141](https://github.com/heygen-com/hyperframes/pull/10141)).
> - **CLI:** A settings write on Windows retries while another process is still deleting its lock ([f83d6d9a7a](https://github.com/heygen-com/hyperframes/commit/f83d6d9a7a55f520fa76b8564f4fa56b2b98f535), [#10143](https://github.com/heygen-com/hyperframes/pull/10143)).
> …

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
<sub>2026-12-12 · yesterday</sub>

> **HyperFrames v0.10.39**
> Released on 2026-12-12.
> Video-layer passthrough renders now run with BeginFrame and parallel streaming workers for faster exports. Deleting a clip that closes a gap in Studio now raises one notice instead of two.
> **Fixes**
> - **CLI:** Isolate timeline.e2e in spawn project and split diff-segments test ([ecd51b3938](https://github.com/heygen-com/hyperframes/commit/ecd51b3938a26859aefcce91ff9d4e46e8b4a313), [#10060](https://github.com/heygen-com/hyperframes/pull/10060)).
> - **Studio:** Flush stdout before exiting timeline viewport gate ([f5ab8f2a5e](https://github.com/heygen-com/hyperframes/commit/f5ab8f2a5e3aee2b3aa34d34e78fdcb1d3d8812e), [#10069](https://github.com/heygen-com/hyperframes/pull/10069)).
> …

### [v0.10.38](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.38)
<sub>2026-12-12 · yesterday</sub>

> **HyperFrames v0.10.38**
> Released on 2026-12-12.
> Playing previews keep their cached copy when a clip file is rewritten, preventing sudden playback dropouts. Renders using full Chrome now verify static frames on one tab, and motion blur skips extra discovery scans and callback replays.
> **Features**
> - **CLI:** Export the render's own worker sizing from hyperframes/api ([343639e854](https://github.com/heygen-com/hyperframes/commit/343639e854369240d9d1b2d4ce4421683cf323f6), [#10055](https://github.com/heygen-com/hyperframes/pull/10055)).
> **Fixes**
> …

### [v0.10.37](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.37)
<sub>2026-12-12 · yesterday</sub>

> **HyperFrames v0.10.37**
> Released on 2026-12-12.
> Motion blur no longer redraws WebGL canvases on every pose sample, keeping heavy scenes responsive during renders. Audio effect chains now cap node counts and yield during renders, and Studio caches stay scoped to each project.
> **Fixes**
> - **Core:** Motion blur treats hf-seek as a callback and re-reads static ancestors each frame ([5b1986f10a](https://github.com/heygen-com/hyperframes/commit/5b1986f10a520dec786fe71c4100292a23337f5d), [#10052](https://github.com/heygen-com/hyperframes/pull/10052)).
> - **Audio:** Cap FX chain node count and yield during in-process render ([c300cfd914](https://github.com/heygen-com/hyperframes/commit/c300cfd914a7bda1b3c051377d5963db6b5b8f75), [#10049](https://github.com/heygen-com/hyperframes/pull/10049)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [chore: release v0.10.42 (#10179)](https://github.com/heygen-com/hyperframes/commit/929059f380980ee733dcf44edc1784ac25eabab1) | miguel-heygen |
| 2026-12-13 | [ci(regression): rebalance shards for the faster blur renders and spli…](https://github.com/heygen-com/hyperframes/commit/6634551c9c1296affde60d4a6b18193c03fbae44) | miguel-heygen |
| 2026-12-13 | [fix(cli): start the warm check's idle window once its Chrome is up (#…](https://github.com/heygen-com/hyperframes/commit/dfb7a7ee34bae88a8b97761c4e937074388d882c) | miguel-heygen |
| 2026-12-13 | [docs: describe small renders on a Linux VM (#9529)](https://github.com/heygen-com/hyperframes/commit/971f1167618f8936ffe77ffdf1a304e24d246787) | TheoMcCabe |
| 2026-12-13 | [feat(cli): report local render readiness in doctor JSON (#10044)](https://github.com/heygen-com/hyperframes/commit/85457512645e7b2836565bfb249cf8fc3a0359be) | maurild14 |
| 2026-12-13 | [perf(producer): encode multi-worker WebM segments in parallel (#10157)](https://github.com/heygen-com/hyperframes/commit/0cf4f6364f5eda4a7c2c235f8a09b0de1e290844) | miguel-heygen |
| 2026-12-13 | [fix(cli): check and play serve an <audio> on a playable MP4 its sound…](https://github.com/heygen-com/hyperframes/commit/ea9bfac12909dfa1c1c4bc55affb89ac1d312fa9) | miguel-heygen |
| 2026-12-13 | [perf(engine): pre-bake static large CSS blur layers in software captu…](https://github.com/heygen-com/hyperframes/commit/d8453c92c19097bff12030b93494968e8018bfe5) | miguel-heygen |
| 2026-12-13 | [fix(cli): billing add-credits opens no checkout on a plan the server …](https://github.com/heygen-com/hyperframes/commit/f7a4b30a0390dcc5315862eb2e442322063a2e52) | miguel-heygen |
| 2026-12-13 | [ci(windows): split Studio and CLI Windows tests across one more lane …](https://github.com/heygen-com/hyperframes/commit/1b784ddbcde2aeed4fe1073dcff12844b772d3e7) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
