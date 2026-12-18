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
| ⭐ **Stars** | 109.9k |
| 🍴 **Forks** | 10.2k |
| 🐞 **Open issues + PRs** | [272](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 575.5 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46)
<sub>2026-12-15 · 3d ago</sub>

> **HyperFrames v0.10.46**
> Released on 2026-12-15.
> Hidden capture pages now release off-screen video decoders, and large renders cap concurrent ffprobe checks so heavy timelines stay stable. CLI uploads report per-file and job progress fields, Producer falls back to copying extracted frames with progress when hard-linking is refused and renders GSAP from its own copy when a CDN address cannot be downloaded, and Studio writes waveform caches off the request path.
> **Features**
> - **CLI:** Emit additive upload_id, path, phase, terminal bytes and job total on upload_progress ([87fa1cb551](https://github.com/heygen-com/hyperframes/commit/87fa1cb5518dad5f6ddab35e943402455e7c5de7), [#10257](https://github.com/heygen-com/hyperframes/pull/10257)).
> **Fixes**
> …

### [v0.10.45](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.45)
<sub>2026-12-15 · 3d ago</sub>

> **HyperFrames v0.10.45**
> Released on 2026-12-15.
> HyperFrames adds a published timeline-import format and moves Studio preview work off the request thread so playback stays responsive. MOV and WebM renders now save cleanly, edit checks follow more code patterns, and the plugin marketplace scopes its cache to the skills folder.
> **Features**
> - **Core:** Timeline-import format, parser and published JSON schema ([015904b0fc](https://github.com/heygen-com/hyperframes/commit/015904b0fc4b92539d8c4668db4364a5fb5f71e9), [#9892](https://github.com/heygen-com/hyperframes/pull/9892)).
> **Fixes**
> …

### [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44)
<sub>2026-12-14 · 3d ago</sub>

> **HyperFrames v0.10.44**
> Released on 2026-12-14.
> Preview copies now start from the playhead and stay alive for stamped clips, so scrubbing stays smooth. Renders no longer hang on a silent preview, Studio share links work on first click, and community skills install on demand.
> **Features**
> - **Skills:** Add agent-wrapped, a community skill for a personal Wrapped film ([f3cf3dc210](https://github.com/heygen-com/hyperframes/commit/f3cf3dc210e4e1a250c553be995f83b8e7723a25), [#10206](https://github.com/heygen-com/hyperframes/pull/10206)).
> - **Skills:** Community skills under skills/community/, installed on demand ([be53af1f93](https://github.com/heygen-com/hyperframes/commit/be53af1f9327e1f25af2943249cf421e35db5f07), [#10209](https://github.com/heygen-com/hyperframes/pull/10209)).
> …

### [v0.10.43](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.43)
<sub>2026-12-14 · 4d ago</sub>

> **HyperFrames v0.10.43**
> Released on 2026-12-14.
> `check` now copies only the part of a long video a cut plays, so it finishes in seconds instead of minutes. `init` lists the AI skills it will install and where, and asks first. Fonts gain Chinese and Korean mappings and load faster.
> **Features**
> - **Fonts:** Add Simplified Chinese, Traditional Chinese, and Korean font mappings ([14bccab77a](https://github.com/heygen-com/hyperframes/commit/14bccab77a12cb7a032bf09fbc5bfcbd955fe96c), [#10183](https://github.com/heygen-com/hyperframes/pull/10183)).
> **Fixes**
> …

### [v0.10.42](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42)
<sub>2026-12-13 · 4d ago</sub>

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
| 2026-12-18 | [fix(producer): give media unique render ids on pages without sub-comp…](https://github.com/heygen-com/hyperframes/commit/08a9f3fa509f39db5f663b2936d4cfcf23c2a87c) | jrusso1020 |
| 2026-12-18 | [chore: release v0.10.49 (#10405)](https://github.com/heygen-com/hyperframes/commit/cbd684ee73f2d182aa18659bffe5d449bb2e3b33) | miguel-heygen |
| 2026-12-18 | [fix(core): load the player’s first batch of clips in playback order (…](https://github.com/heygen-com/hyperframes/commit/fd5d136a670d7effdf54f8a1d5b6dda30e8c5d5d) | robinebers |
| 2026-12-18 | [fix(core): skip the hidden pre-seek until the in-point is buffered (#…](https://github.com/heygen-com/hyperframes/commit/f84e478059da6e2e3194b1bf5a78b080ccc7803b) | lorenzozanee |
| 2026-12-18 | [test(cli): wait for the capture fixture to load in Chrome (#10404)](https://github.com/heygen-com/hyperframes/commit/6a22b8c102b96c408c0cf8e1ff4e7ef14b3ed5b0) | miguel-heygen |
| 2026-12-18 | [feat(registry): add mascot-rig — an expressive SVG mascot cued from t…](https://github.com/heygen-com/hyperframes/commit/a126cc7896f3b0c51b93257f87a1dc9071c550fe) | tugrawork-creator |
| 2026-12-18 | [docs(adopters): add FlytBase (#9179)](https://github.com/heygen-com/hyperframes/commit/3fc2a0af89ef5cc67f991cb9701b36693709bce0) | adp1310-gif |
| 2026-12-18 | [feat(cli): export the full audio mix without encoding video (#10310)](https://github.com/heygen-com/hyperframes/commit/f771f5029d24f2824f4f1ac9b51d38bf939af482) | mvanhorn |
| 2026-12-18 | [fix(lint): warn when data-volume is not a number or is outside 0 to 3…](https://github.com/heygen-com/hyperframes/commit/ac525b15896ffe4ae76226bd87a772020719a2bd) | maurild14 |
| 2026-12-18 | [fix(parsers): a motion-path edit keeps a waypoint the parser cannot r…](https://github.com/heygen-com/hyperframes/commit/a78895c03eefe3ca7a9623c83c27f954eb2fdfd6) | maurild14 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
