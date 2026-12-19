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
| ⭐ **Stars** | 110.3k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [282](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.50](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.50) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 577.3 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.50](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.50)
<sub>2026-12-19 · today</sub>

> **HyperFrames v0.10.50**
> Released on 2026-12-19.
> Studio keeps the clip on the upper row in front after you move a row. Renders and previews say more clearly what went wrong.
> Two defaults changed. Studio's Render button leaves out files from outside the project folder unless the project is your own, as `hyperframes render` already does. The Cloud Run render service limits which network addresses a page can reach unless you set `PRODUCER_RESTRICT_PAGE_NETWORK=false`.
> **Features**
> - A piped render that failed only because the page's script stayed busy reports `CAPTURE_PAGE_BUSY`. If the audio failed too, the render reports the audio failure ([b993a895de](https://github.com/heygen-com/hyperframes/commit/b993a895decc915181a96c38ec4c70d0f25283df)).
> …

### [v0.10.49](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.49)
<sub>2026-12-18 · today</sub>

> **HyperFrames v0.10.49**
> Released on 2026-12-18.
> Cloud renders now accept ZIP uploads up to 2 GiB. Studio previews load fewer videos at once and recover more reliably when a browser suspends playback.
> **Features**
> - Lint now reports costly animation loops and measured freezes as errors. It also flags GSAP settings passed as an array ([83a33512d6](https://github.com/heygen-com/hyperframes/commit/83a33512d69663c8d23113e981668135b90a13c4), [04d1c0a317](https://github.com/heygen-com/hyperframes/commit/04d1c0a31788f8b65bc9c34300fdfc2e36b67a6f)).
> - Cloud render size errors include size details in `--json` output. Dry runs explain how the CLI measured the project ([82582ad196](https://github.com/heygen-com/hyperframes/commit/82582ad196179a5fc0fd9d0d3ef0a7b6ac213b99), [96eed4710e](https://github.com/heygen-com/hyperframes/commit/96eed4710e193c784ccc3a584d1391a03fb9c608)).
> …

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
<sub>2026-12-15 · 4d ago</sub>

> **HyperFrames v0.10.45**
> Released on 2026-12-15.
> HyperFrames adds a published timeline-import format and moves Studio preview work off the request thread so playback stays responsive. MOV and WebM renders now save cleanly, edit checks follow more code patterns, and the plugin marketplace scopes its cache to the skills folder.
> **Features**
> - **Core:** Timeline-import format, parser and published JSON schema ([015904b0fc](https://github.com/heygen-com/hyperframes/commit/015904b0fc4b92539d8c4668db4364a5fb5f71e9), [#9892](https://github.com/heygen-com/hyperframes/pull/9892)).
> **Fixes**
> …

### [v0.10.44](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.44)
<sub>2026-12-14 · 4d ago</sub>

> **HyperFrames v0.10.44**
> Released on 2026-12-14.
> Preview copies now start from the playhead and stay alive for stamped clips, so scrubbing stays smooth. Renders no longer hang on a silent preview, Studio share links work on first click, and community skills install on demand.
> **Features**
> - **Skills:** Add agent-wrapped, a community skill for a personal Wrapped film ([f3cf3dc210](https://github.com/heygen-com/hyperframes/commit/f3cf3dc210e4e1a250c553be995f83b8e7723a25), [#10206](https://github.com/heygen-com/hyperframes/pull/10206)).
> - **Skills:** Community skills under skills/community/, installed on demand ([be53af1f93](https://github.com/heygen-com/hyperframes/commit/be53af1f9327e1f25af2943249cf421e35db5f07), [#10209](https://github.com/heygen-com/hyperframes/pull/10209)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(parsers): a moved clip takes the animations a helper writes for i…](https://github.com/heygen-com/hyperframes/commit/200af3294075240424990a8ef5d8a47aced0341f) | miguel-heygen |
| 2026-12-19 | [fix(core): a trimmed video plays from its trimmed start on iPhone (#1…](https://github.com/heygen-com/hyperframes/commit/ec185d542bf4a633cbb6f0ca7f804288caa1ad5e) | miguel-heygen |
| 2026-12-19 | [feat(lint): warn about reads Studio's preview forbids (#10483)](https://github.com/heygen-com/hyperframes/commit/cbaae911ddd492d7ddf773f25df4423dcacfbcca) | miguel-heygen |
| 2026-12-19 | [chore(catalog): publish generated catalog (#6008)](https://github.com/heygen-com/hyperframes/commit/d547411171e7cd41befa1a68a96f2985c6053866) | github-actions[bot] |
| 2026-12-19 | [fix(core): a film whose video the browser refused no longer waits eig…](https://github.com/heygen-com/hyperframes/commit/a5f1d005e19dcdab1c1548be1783b3a9916d34fc) | miguel-heygen |
| 2026-12-19 | [fix(core): a film with a video starts on iPhone without waiting eight…](https://github.com/heygen-com/hyperframes/commit/41b2c82a39a9ea617108c51cf8b8a37a209fd596) | miguel-heygen |
| 2026-12-19 | [fix(cli): feedback accepts the search-miss line older skills print (#…](https://github.com/heygen-com/hyperframes/commit/55fb98eb8ebe2788731c74ac0c6573980cf87e89) | miguel-heygen |
| 2026-12-19 | [test(player): Chrome decodes video in software in the heavy-film chec…](https://github.com/heygen-com/hyperframes/commit/e02b48360d7c725c3a61a29821a9e1962992b039) | miguel-heygen |
| 2026-12-19 | [fix(producer): retry a slow page with one browser before calling it s…](https://github.com/heygen-com/hyperframes/commit/942ab9a9f42440a5f421928d228e0745ab755577) | miguel-heygen |
| 2026-12-19 | [fix(cli): first_frame_empty warns only when the first frame shows not…](https://github.com/heygen-com/hyperframes/commit/d4c9482672167cf3a7e86463bb449ad718eb3f0d) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
