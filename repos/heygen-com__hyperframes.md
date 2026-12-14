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
| ⭐ **Stars** | 104.0k |
| 🍴 **Forks** | 9.9k |
| 🐞 **Open issues + PRs** | [289](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 571.3 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44)
<sub>2026-12-14 · today</sub>

> **HyperFrames v0.10.44**
> Released on 2026-12-14.
> Preview copies now start from the playhead and stay alive for stamped clips, so scrubbing stays smooth. Renders no longer hang on a silent preview, Studio share links work on first click, and community skills install on demand.
> **Features**
> - **Skills:** Add agent-wrapped, a community skill for a personal Wrapped film ([f3cf3dc210](https://github.com/heygen-com/hyperframes/commit/f3cf3dc210e4e1a250c553be995f83b8e7723a25), [#10206](https://github.com/heygen-com/hyperframes/pull/10206)).
> - **Skills:** Community skills under skills/community/, installed on demand ([be53af1f93](https://github.com/heygen-com/hyperframes/commit/be53af1f9327e1f25af2943249cf421e35db5f07), [#10209](https://github.com/heygen-com/hyperframes/pull/10209)).
> …

### [v0.10.43](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.43)
<sub>2026-12-14 · today</sub>

> **HyperFrames v0.10.43**
> Released on 2026-12-14.
> `check` now copies only the part of a long video a cut plays, so it finishes in seconds instead of minutes. `init` lists the AI skills it will install and where, and asks first. Fonts gain Chinese and Korean mappings and load faster.
> **Features**
> - **Fonts:** Add Simplified Chinese, Traditional Chinese, and Korean font mappings ([14bccab77a](https://github.com/heygen-com/hyperframes/commit/14bccab77a12cb7a032bf09fbc5bfcbd955fe96c), [#10183](https://github.com/heygen-com/hyperframes/pull/10183)).
> **Fixes**
> …

### [v0.10.42](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42)
<sub>2026-12-13 · yesterday</sub>

> **HyperFrames v0.10.42**
> Released on 2026-12-13.
> The CLI no longer opens an add-credits checkout on a plan that cannot buy add-ons, and `doctor --json` now says whether local renders are ready. Renders with large blurs and multi-worker WebM renders are faster, and an MP4 used as audio now plays in `check` and `play`.
> **Features**
> - **CLI:** Report local render readiness in doctor JSON ([8545751264](https://github.com/heygen-com/hyperframes/commit/85457512645e7b2836565bfb249cf8fc3a0359be), [#10044](https://github.com/heygen-com/hyperframes/pull/10044)).
> **Fixes**
> …

### [v0.10.41](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.41)
<sub>2026-12-13 · yesterday</sub>

> **HyperFrames v0.10.41**
> Released on 2026-12-13.
> Long-running render processes no longer leak memory between renders. Renders on Linux with no fonts now fail with a clear reason instead of blank text, a Chrome that crashes opening a render page says why, output downloads no longer crash, and parallel capture workers start together. Studio notices file changes without reading the disk, and lint and craft checks raise fewer false alarms.
> **Fixes**
> - **Producer:** Release per-render worker diagnostics and probe cache promises ([a322336ce3](https://github.com/heygen-com/hyperframes/commit/a322336ce30b58a58adfea6249639a843d7fbe6f), [#10141](https://github.com/heygen-com/hyperframes/pull/10141)).
> - **CLI:** A settings write on Windows retries while another process is still deleting its lock ([f83d6d9a7a](https://github.com/heygen-com/hyperframes/commit/f83d6d9a7a55f520fa76b8564f4fa56b2b98f535), [#10143](https://github.com/heygen-com/hyperframes/pull/10143)).
> …

### [v0.10.40](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.40)
<sub>2026-12-12 · 2d ago</sub>

> **HyperFrames v0.10.40**
> Released on 2026-12-12.
> Exports run faster with direct yuv420 video-layer compositing, a faster standard x264 preset, deferred GPU seeks, and faster WAV slicing. Linux doctor checks now report whisper.cpp auto-build readiness clearly, and HDR renders scale oversized clips cleanly.
> **Fixes**
> - **Engine:** A 48 kHz WAV slice whose output cannot be written fails only that render ([d4a6930fd6](https://github.com/heygen-com/hyperframes/commit/d4a6930fd64e3b16650bc71f123af8e730ad52fd), [#10097](https://github.com/heygen-com/hyperframes/pull/10097)).
> - **CLI:** Edit check follows lifted block functions, writes by name and function values ([f2d4fd8e49](https://github.com/heygen-com/hyperframes/commit/f2d4fd8e49b8d12cd7395ec024a131f3796a084a), [#10072](https://github.com/heygen-com/hyperframes/pull/10072)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(agent-wrapped): draw composer glyphs and resolve CLI version dyna…](https://github.com/heygen-com/hyperframes/commit/134446d363ee4c24878f6b605f47174508aef036) | miguel-heygen |
| 2026-12-14 | [test(producer): wait for comp.js response before triggering attributi…](https://github.com/heygen-com/hyperframes/commit/624b1a2b02c7d79627217fbf769e78dcdad10799) | miguel-heygen |
| 2026-12-14 | [fix(cli): edit check follows objects held by defaults, class fields a…](https://github.com/heygen-com/hyperframes/commit/b993a8c29442087727897b96300db41eb53c986f) | WaterrrForever |
| 2026-12-14 | [fix(cloudrun): resolve TARGETARCH from uname when Cloud Build omits B…](https://github.com/heygen-com/hyperframes/commit/6bde335750c136b222316a958a31f1460f0bfc63) | miguel-heygen |
| 2026-12-14 | [fix(cli): follow writes through a function handed inside a call's obj…](https://github.com/heygen-com/hyperframes/commit/19db8369701cc790eafd6a3656f83f98df1446cd) | WaterrrForever |
| 2026-12-14 | [fix(engine): move the encoded file into place for mov and webm output…](https://github.com/heygen-com/hyperframes/commit/a87468fd3245dac2597eb6d47b8860249f2a93f6) | jrusso1020 |
| 2026-12-14 | [fix(cli): judge tween settings after a duration and keyframes by perc…](https://github.com/heygen-com/hyperframes/commit/a6cbf852f3404a63a9972dc55228811b842900dd) | WaterrrForever |
| 2026-12-14 | [fix(cli): judge a tween function reached through its call or apply me…](https://github.com/heygen-com/hyperframes/commit/71bba676de49161ed8179a38954e7f3fa27e083b) | WaterrrForever |
| 2026-12-14 | [fix(engine): download a full 200 response whatever range its Content-…](https://github.com/heygen-com/hyperframes/commit/e0a4b0c22b87814ccaff510751074a779c33cd75) | miguel-heygen |
| 2026-12-14 | [test(studio): wait for new sealed preview ready signal on studioPage …](https://github.com/heygen-com/hyperframes/commit/e7dd4e6c11a1b2fbc02d2946840625f55c036794) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
