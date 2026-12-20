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
| ⭐ **Stars** | 110.8k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [290](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.56](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.56) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 579.0 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.56](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.56)
<sub>2026-12-20 · today</sub>

> **HyperFrames v0.10.56**
> Released on 2026-12-20.
> On iOS, the picture stays visible as you step through a paused clip and when playback ends.
> **Fixes**
> - **Core:** Keep the current frame visible on iOS until the next or previous frame is ready ([14c2fe8afd](https://github.com/heygen-com/hyperframes/commit/14c2fe8afdcccb983931e715e537f392cc127f9b), [#10535](https://github.com/heygen-com/hyperframes/pull/10535)).
> - **Studio Server:** Record external edits in project history after you replace a project folder and when you run Studio with Vite ([0d3311732f](https://github.com/heygen-com/hyperframes/commit/0d3311732fed7533ec5594e64daf9b20efc52fae), [#10537](https://github.com/heygen-com/hyperframes/pull/10537)).
> …

### [v0.10.55](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.55)
<sub>2026-12-20 · today</sub>

> **HyperFrames v0.10.55**
> Released on 2026-12-20.
> On iOS, paused videos could go blank after you scrubbed or switched apps. The player now keeps a copy of the paused frame behind the video.
> **Fixes**
> - On iOS, the player keeps a paused video frame visible when WebKit stops drawing it after a seek or an app switch ([7733ec53f0](https://github.com/heygen-com/hyperframes/commit/7733ec53f0abf7130a5a2bcdf7fcb3fe07b6a462)).
> - Auto groups preset captions into one clip on the timeline ([056901199b](https://github.com/heygen-com/hyperframes/commit/056901199b77ad99387606b2bc94cd01ca0941c8)).
> …

### [v0.10.54](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.54)
<sub>2026-12-20 · today</sub>

> **HyperFrames v0.10.54**
> Released on 2026-12-19.
> Repeated snapshots start faster, and the player keeps the picture visible when you seek back to a clip. This release includes the changes from v0.10.53, which did not reach npm.
> **Features**
> - The producer reports when a rendered video is one frame short ([59f0388f57](https://github.com/heygen-com/hyperframes/commit/59f0388f573eba910c8e624174395651c2cc64b7)).
> **Fixes**
> …

### [v0.10.52](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.52)
<sub>2026-12-19 · today</sub>

> **HyperFrames v0.10.52**
> Released on 2026-12-19.
> Films play inside the page on iPhone, instead of opening a black full screen.
> **Fixes**
> - On iPhone, pressing play on a film plays it inside the page. Before, a black full screen could open over the page ([ac5d0e45b7](https://github.com/heygen-com/hyperframes/commit/ac5d0e45b7f17b723c753d292251d93a571c4a32)).
> - A film whose first clip is trimmed at its start opens on the trimmed picture. Before, Chrome could show the start of the clip's file until you pressed play ([457b80b192](https://github.com/heygen-com/hyperframes/commit/457b80b192730831b4168c23a818ff2840c07e65)).
> …

### [v0.10.51](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.51)
<sub>2026-12-19 · today</sub>

> **HyperFrames v0.10.51**
> Released on 2026-12-19.
> Films with a video start quickly on iPhone.
> Renders bring in files from outside the project folder only for your own projects, whatever the folder itself says.
> **Features**
> - `hyperframes lint` warns when a film's script reads something that Studio's preview forbids, and names what to use instead ([cbaae911dd](https://github.com/heygen-com/hyperframes/commit/cbaae911ddd492d7ddf773f25df4423dcacfbcca)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [fix(cli): print sizes of 1 GiB and up in GB (#10543)](https://github.com/heygen-com/hyperframes/commit/a06b2f699b83fe53d987c3158f31c94f91ee1a5c) | xuanruli |
| 2026-12-20 | [docs: state the 2 GB cloud project limit (#10542)](https://github.com/heygen-com/hyperframes/commit/c28af4456f7b83746b27e0d858bd3c3ccd4e6fda) | xuanruli |
| 2026-12-20 | [chore: release v0.10.56 (#10539)](https://github.com/heygen-com/hyperframes/commit/ed03ab543da88d927ff0e878c22e5f6a8917d802) | miguel-heygen |
| 2026-12-20 | [fix(core): keep the paused iOS picture while stepping through a clip …](https://github.com/heygen-com/hyperframes/commit/14c2fe8afdcccb983931e715e537f392cc127f9b) | miguel-heygen |
| 2026-12-20 | [fix(studio-server): record outside edits after a folder swap and in t…](https://github.com/heygen-com/hyperframes/commit/0d3311732fed7533ec5594e64daf9b20efc52fae) | xuanruli |
| 2026-12-20 | [fix(core): blur moving inline SVG graphics (#10532)](https://github.com/heygen-com/hyperframes/commit/6979e749d7ad8fc1bd45819f3c3afbaf20badd39) | miguel-heygen |
| 2026-12-20 | [fix(core): keep the last iOS picture when playback ends (#10531)](https://github.com/heygen-com/hyperframes/commit/d48f4622f22542a1f20e76ad808de9d431f65e45) | miguel-heygen |
| 2026-12-20 | [chore: release v0.10.55 (#10533)](https://github.com/heygen-com/hyperframes/commit/07c26bfd2c206444354bdf6729141424c495b4ed) | miguel-heygen |
| 2026-12-20 | [fix(core): keep paused video visible on iOS (#10530)](https://github.com/heygen-com/hyperframes/commit/7733ec53f0abf7130a5a2bcdf7fcb3fe07b6a462) | miguel-heygen |
| 2026-12-19 | [fix(sdk): preserve saved trailing escapes across inline style edits (…](https://github.com/heygen-com/hyperframes/commit/de739366dabfc51f20c199a6acead8c29080d1b2) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
