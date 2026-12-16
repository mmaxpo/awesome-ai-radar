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
| ⭐ **Stars** | 108.1k |
| 🍴 **Forks** | 10.2k |
| 🐞 **Open issues + PRs** | [324](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 573.5 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.46](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.46)
<sub>2026-12-15 · yesterday</sub>

> **HyperFrames v0.10.46**
> Released on 2026-12-15.
> Hidden capture pages now release off-screen video decoders, and large renders cap concurrent ffprobe checks so heavy timelines stay stable. CLI uploads report per-file and job progress fields, Producer falls back to copying extracted frames with progress when hard-linking is refused and renders GSAP from its own copy when a CDN address cannot be downloaded, and Studio writes waveform caches off the request path.
> **Features**
> - **CLI:** Emit additive upload_id, path, phase, terminal bytes and job total on upload_progress ([87fa1cb551](https://github.com/heygen-com/hyperframes/commit/87fa1cb5518dad5f6ddab35e943402455e7c5de7), [#10257](https://github.com/heygen-com/hyperframes/pull/10257)).
> **Fixes**
> …

### [v0.10.45](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.45)
<sub>2026-12-15 · yesterday</sub>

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
<sub>2026-12-14 · 2d ago</sub>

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
| 2026-12-16 | [test(cli): warm check impostor tests read the nonce after the client …](https://github.com/heygen-com/hyperframes/commit/a81aca21b25e88d5cd2ba88ab9eb04d11d36822c) | miguel-heygen |
| 2026-12-16 | [fix(studio): an unavailable aurora pill shows no hand and no press (#…](https://github.com/heygen-com/hyperframes/commit/776169f99232d9c57792893924b22929c406cd73) | miguel-heygen |
| 2026-12-16 | [test(cli): time the lookup exit check on the CLI process's own clock …](https://github.com/heygen-com/hyperframes/commit/597613f0cfaff62a8a7d94f06c0d35752e599dff) | miguel-heygen |
| 2026-12-16 | [feat(cli): a cloud render refused as too large says so with its sizes…](https://github.com/heygen-com/hyperframes/commit/82582ad196179a5fc0fd9d0d3ef0a7b6ac213b99) | miguel-heygen |
| 2026-12-16 | [ci: the cache path rule runs in lint, not in core's unit suite (#10341)](https://github.com/heygen-com/hyperframes/commit/5cdb400e521811c51487be64e3bbda6f85c056d1) | miguel-heygen |
| 2026-12-16 | [feat(core): the preview's trouble report says how long a clip's sound…](https://github.com/heygen-com/hyperframes/commit/ff01043d47a3b2c7bc1f44aa384f48b0ff5fdbac) | miguel-heygen |
| 2026-12-16 | [fix(parsers): find a media file named in another Unicode form than it…](https://github.com/heygen-com/hyperframes/commit/a76c3ace1f3af732302f0b5f33cb1b39404c88f9) | miguel-heygen |
| 2026-12-16 | [feat(cli): an env switch keeps check from leaving a warm browser runn…](https://github.com/heygen-com/hyperframes/commit/b8a50264a1fcef0b08e4d3a7ada1562fc64915b1) | miguel-heygen |
| 2026-12-16 | [feat(studio): the aurora pill can be a link (#10331)](https://github.com/heygen-com/hyperframes/commit/9b51463f5cf4b8b86a0fb14a887553d8941152cf) | miguel-heygen |
| 2026-12-16 | [test(core): the core suite passes in any order and runs shuffled in C…](https://github.com/heygen-com/hyperframes/commit/8a9a8fb3f84407b68d294295d383e8d42eafb05d) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
