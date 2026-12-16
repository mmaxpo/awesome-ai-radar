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
| ⭐ **Stars** | 106.8k |
| 🍴 **Forks** | 10.1k |
| 🐞 **Open issues + PRs** | [314](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 573.2 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46)
<sub>2026-12-15 · today</sub>

> **HyperFrames v0.10.46**
> Released on 2026-12-15.
> Hidden capture pages now release off-screen video decoders, and large renders cap concurrent ffprobe checks so heavy timelines stay stable. CLI uploads report per-file and job progress fields, Producer falls back to copying extracted frames with progress when hard-linking is refused and renders GSAP from its own copy when a CDN address cannot be downloaded, and Studio writes waveform caches off the request path.
> **Features**
> - **CLI:** Emit additive upload_id, path, phase, terminal bytes and job total on upload_progress ([87fa1cb551](https://github.com/heygen-com/hyperframes/commit/87fa1cb5518dad5f6ddab35e943402455e7c5de7), [#10257](https://github.com/heygen-com/hyperframes/pull/10257)).
> **Fixes**
> …

### [v0.10.45](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.45)
<sub>2026-12-15 · today</sub>

> **HyperFrames v0.10.45**
> Released on 2026-12-15.
> HyperFrames adds a published timeline-import format and moves Studio preview work off the request thread so playback stays responsive. MOV and WebM renders now save cleanly, edit checks follow more code patterns, and the plugin marketplace scopes its cache to the skills folder.
> **Features**
> - **Core:** Timeline-import format, parser and published JSON schema ([015904b0fc](https://github.com/heygen-com/hyperframes/commit/015904b0fc4b92539d8c4668db4364a5fb5f71e9), [#9892](https://github.com/heygen-com/hyperframes/pull/9892)).
> **Fixes**
> …

### [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44)
<sub>2026-12-14 · yesterday</sub>

> **HyperFrames v0.10.44**
> Released on 2026-12-14.
> Preview copies now start from the playhead and stay alive for stamped clips, so scrubbing stays smooth. Renders no longer hang on a silent preview, Studio share links work on first click, and community skills install on demand.
> **Features**
> - **Skills:** Add agent-wrapped, a community skill for a personal Wrapped film ([f3cf3dc210](https://github.com/heygen-com/hyperframes/commit/f3cf3dc210e4e1a250c553be995f83b8e7723a25), [#10206](https://github.com/heygen-com/hyperframes/pull/10206)).
> - **Skills:** Community skills under skills/community/, installed on demand ([be53af1f93](https://github.com/heygen-com/hyperframes/commit/be53af1f9327e1f25af2943249cf421e35db5f07), [#10209](https://github.com/heygen-com/hyperframes/pull/10209)).
> …

### [v0.10.43](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.43)
<sub>2026-12-14 · yesterday</sub>

> **HyperFrames v0.10.43**
> Released on 2026-12-14.
> `check` now copies only the part of a long video a cut plays, so it finishes in seconds instead of minutes. `init` lists the AI skills it will install and where, and asks first. Fonts gain Chinese and Korean mappings and load faster.
> **Features**
> - **Fonts:** Add Simplified Chinese, Traditional Chinese, and Korean font mappings ([14bccab77a](https://github.com/heygen-com/hyperframes/commit/14bccab77a12cb7a032bf09fbc5bfcbd955fe96c), [#10183](https://github.com/heygen-com/hyperframes/pull/10183)).
> **Fixes**
> …

### [v0.10.42](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42)
<sub>2026-12-13 · 2d ago</sub>

> **HyperFrames v0.10.42**
> Released on 2026-12-13.
> The CLI no longer opens an add-credits checkout on a plan that cannot buy add-ons, and `doctor --json` now says whether local renders are ready. Renders with large blurs and multi-worker WebM renders are faster, and an MP4 used as audio now plays in `check` and `play`.
> **Features**
> - **CLI:** Report local render readiness in doctor JSON ([8545751264](https://github.com/heygen-com/hyperframes/commit/85457512645e7b2836565bfb249cf8fc3a0359be), [#10044](https://github.com/heygen-com/hyperframes/pull/10044)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [test(cli): read the process table without blocking concurrent tests o…](https://github.com/heygen-com/hyperframes/commit/5cbd5ef030284ca0bcb43fbf746e8427b165b994) | miguel-heygen |
| 2026-12-15 | [perf(parsers): remove and move many tweens with one parse (#10320)](https://github.com/heygen-com/hyperframes/commit/3b8dde4b02aabbf5519a18de1a0e5fedf4eb66d2) | miguel-heygen |
| 2026-12-15 | [test(studio-server): waveform tests wait for the route's cache write …](https://github.com/heygen-com/hyperframes/commit/30545857db2c7aa7f423e45d57d28b39428b9e11) | miguel-heygen |
| 2026-12-15 | [feat(engine): log where a busy page's script is stuck when the watchd…](https://github.com/heygen-com/hyperframes/commit/28e35e0e074741ddf32dc0dcd9b5dc045c1a0fe8) | jrusso1020 |
| 2026-12-15 | [fix(cli): send nothing on the first run; ask before agents read tool …](https://github.com/heygen-com/hyperframes/commit/58b0ce1e095b13b3840ed6c0121bebea31279536) | jrusso1020 |
| 2026-12-15 | [fix(core): a composition loaded after teardown is not held by the old…](https://github.com/heygen-com/hyperframes/commit/a8f4367677039bba860f8a01b99f10af356b3a24) | miguel-heygen |
| 2026-12-15 | [fix(core): a page load stops re-seeking GSAP to the frame it already …](https://github.com/heygen-com/hyperframes/commit/3a8ff7f672d9ccc7424709f274f2520235af7ee9) | miguel-heygen |
| 2026-12-15 | [fix(core): a preview clip on its copy asks for the copy again when it…](https://github.com/heygen-com/hyperframes/commit/47ee4b3af2f5bef4570f4dd3f4d05de6ced68113) | miguel-heygen |
| 2026-12-15 | [test(studio-server): place the idle window from the writes' own file …](https://github.com/heygen-com/hyperframes/commit/dab28373e11d4f0ceec5d9009ca32d21c765be8c) | miguel-heygen |
| 2026-12-15 | [test(studio-server): wait for the peaks route's cache writes before c…](https://github.com/heygen-com/hyperframes/commit/b3d6d45ca377c78c68ee0de7c2e00f8fa18719b1) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
