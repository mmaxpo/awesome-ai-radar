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
| ⭐ **Stars** | 109.4k |
| 🍴 **Forks** | 10.2k |
| 🐞 **Open issues + PRs** | [326](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 575.5 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46)
<sub>2026-12-15 · 2d ago</sub>

> **HyperFrames v0.10.46**
> Released on 2026-12-15.
> Hidden capture pages now release off-screen video decoders, and large renders cap concurrent ffprobe checks so heavy timelines stay stable. CLI uploads report per-file and job progress fields, Producer falls back to copying extracted frames with progress when hard-linking is refused and renders GSAP from its own copy when a CDN address cannot be downloaded, and Studio writes waveform caches off the request path.
> **Features**
> - **CLI:** Emit additive upload_id, path, phase, terminal bytes and job total on upload_progress ([87fa1cb551](https://github.com/heygen-com/hyperframes/commit/87fa1cb5518dad5f6ddab35e943402455e7c5de7), [#10257](https://github.com/heygen-com/hyperframes/pull/10257)).
> **Fixes**
> …

### [v0.10.45](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.45)
<sub>2026-12-15 · 2d ago</sub>

> **HyperFrames v0.10.45**
> Released on 2026-12-15.
> HyperFrames adds a published timeline-import format and moves Studio preview work off the request thread so playback stays responsive. MOV and WebM renders now save cleanly, edit checks follow more code patterns, and the plugin marketplace scopes its cache to the skills folder.
> **Features**
> - **Core:** Timeline-import format, parser and published JSON schema ([015904b0fc](https://github.com/heygen-com/hyperframes/commit/015904b0fc4b92539d8c4668db4364a5fb5f71e9), [#9892](https://github.com/heygen-com/hyperframes/pull/9892)).
> **Fixes**
> …

### [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44)
<sub>2026-12-14 · 2d ago</sub>

> **HyperFrames v0.10.44**
> Released on 2026-12-14.
> Preview copies now start from the playhead and stay alive for stamped clips, so scrubbing stays smooth. Renders no longer hang on a silent preview, Studio share links work on first click, and community skills install on demand.
> **Features**
> - **Skills:** Add agent-wrapped, a community skill for a personal Wrapped film ([f3cf3dc210](https://github.com/heygen-com/hyperframes/commit/f3cf3dc210e4e1a250c553be995f83b8e7723a25), [#10206](https://github.com/heygen-com/hyperframes/pull/10206)).
> - **Skills:** Community skills under skills/community/, installed on demand ([be53af1f93](https://github.com/heygen-com/hyperframes/commit/be53af1f9327e1f25af2943249cf421e35db5f07), [#10209](https://github.com/heygen-com/hyperframes/pull/10209)).
> …

### [v0.10.43](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.43)
<sub>2026-12-14 · 3d ago</sub>

> **HyperFrames v0.10.43**
> Released on 2026-12-14.
> `check` now copies only the part of a long video a cut plays, so it finishes in seconds instead of minutes. `init` lists the AI skills it will install and where, and asks first. Fonts gain Chinese and Korean mappings and load faster.
> **Features**
> - **Fonts:** Add Simplified Chinese, Traditional Chinese, and Korean font mappings ([14bccab77a](https://github.com/heygen-com/hyperframes/commit/14bccab77a12cb7a032bf09fbc5bfcbd955fe96c), [#10183](https://github.com/heygen-com/hyperframes/pull/10183)).
> **Fixes**
> …

### [v0.10.42](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.42)
<sub>2026-12-13 · 3d ago</sub>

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
| 2026-12-17 | [fix(studio): a clip Studio can't find in the source offers no Delete …](https://github.com/heygen-com/hyperframes/commit/f031eb780685daff3bff209ebf646977787b79fa) | miguel-heygen |
| 2026-12-17 | [chore: release v0.10.47 (#10379)](https://github.com/heygen-com/hyperframes/commit/27d1534c38097060f09236afddf4a3f678ab6220) | miguel-heygen |
| 2026-12-17 | [test(cli): history tests wait for their turn writes before going on (…](https://github.com/heygen-com/hyperframes/commit/83b6c94fb76ebbee87f352df4d2669a1212dae1c) | miguel-heygen |
| 2026-12-17 | [feat(lint): flag GSAP tween settings passed as an array (#10372)](https://github.com/heygen-com/hyperframes/commit/04d1c0a31788f8b65bc9c34300fdfc2e36b67a6f) | andybpan |
| 2026-12-17 | [fix(cli): a local render reads outside files only for the person's ow…](https://github.com/heygen-com/hyperframes/commit/849eb89743bbecab92099adc44922d2fa09a15c0) | michaelwang11394 |
| 2026-12-17 | [fix(cli): auto edit check keeps library helper writes when a same-nam…](https://github.com/heygen-com/hyperframes/commit/ee101a5a58e621c75183987f2b019fdb92af1313) | WaterrrForever |
| 2026-12-17 | [fix(cli): auto edit check reads foreign-target markup and style sheet…](https://github.com/heygen-com/hyperframes/commit/284a3a8dc35bc86025117a398e3fb321fa85c618) | WaterrrForever |
| 2026-12-17 | [fix(cli): auto edit check follows tween list targets, timeline defaul…](https://github.com/heygen-com/hyperframes/commit/b0c82f91e4181f3f4678a67cc4eaa6d204a1ca4a) | WaterrrForever |
| 2026-12-17 | [perf(studio-server): history claims read only the changed paths when …](https://github.com/heygen-com/hyperframes/commit/027ebe5858a52ac0f2d56cd39a0bc9aedacdb371) | miguel-heygen |
| 2026-12-17 | [fix(cli): Auto keeps only browser-checked pages when the final pass f…](https://github.com/heygen-com/hyperframes/commit/eb811ad4bee057746f4a6e8ecf4517e8746b16ce) | WaterrrForever |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
