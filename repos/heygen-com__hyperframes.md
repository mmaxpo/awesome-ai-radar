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
| ⭐ **Stars** | 93.2k |
| 🍴 **Forks** | 8.7k |
| 🐞 **Open issues + PRs** | [322](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.2](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 548.7 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.2](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.2)
<sub>2026-11-30 · today</sub>

> **HyperFrames v0.10.2**
> Released on 2026-11-30.
> A held edit that arrives late no longer blanks the page you are looking at. The preview also keeps playing while a muted 4K clip's own file loads.
> **Fixes**
> - **Studio:** A held edit answered too late never blanks a page already shown ([e204ae232](https://github.com/heygen-com/hyperframes/commit/e204ae232c4f73cc7ed0f538a86e96a796ab1b46), [#9087](https://github.com/heygen-com/hyperframes/pull/9087)).
> - **CLI:** Debian and Ubuntu users get the .deb from the app download link ([8a0295a4f](https://github.com/heygen-com/hyperframes/commit/8a0295a4f0bedae7469fd4afd57fa4428cdd6265), [#9136](https://github.com/heygen-com/hyperframes/pull/9136)).
> …

### [v0.10.1](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.1)
<sub>2026-11-30 · today</sub>

> **HyperFrames v0.10.1**
> Released on 2026-11-30.
> A sealed preview keeps drags, presses and colour compare working when it takes the keyboard or reloads. A held clip's still shows the moment it comes on screen.
> **Features**
> - **Producer:** Log a chunk's capture worker sizing ([245dc8034](https://github.com/heygen-com/hyperframes/commit/245dc803475ce87e7a7166643e28aa8d548fcf12), [#9119](https://github.com/heygen-com/hyperframes/pull/9119)).
> **Fixes**
> …

### [v0.10.0](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.0)
<sub>2026-11-30 · today</sub>

> **HyperFrames v0.10.0**
> Released on 2026-11-30.
> Distributed renders of pages with video are faster, because every capture worker of a chunk now shares the video measuring. 4k distributed renders capture each chunk once, not twice. The CLI now needs Node 22.19 or later, so its downloads survive slow readers and dropped proxy tunnels.
> **Breaking Changes**
> - **CLI:** Undici 8 and Node 22.19, so downloads survive slow readers and dropped proxy tunnels ([4986ec49f0](https://github.com/heygen-com/hyperframes/commit/4986ec49f062fe2afa5e902e3f70371d1e54a263), [#9088](https://github.com/heygen-com/hyperframes/pull/9088)).
> **Fixes**
> …

### [v0.9.107](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.107)
<sub>2026-11-29 · today</sub>

> **HyperFrames v0.9.107**
> Released on 2026-11-29.
> Sealed previews find and click clips by id again, after 0.9.106 could leave a clip without one. Reading video frames for a render uses less memory on machines with many cores. The player now plays the sound and video of a film that does not include the runtime. Renders keep their cached video frames while other renders clean up, and Studio's history never drops an edit to make room for media it must keep.
> **Features**
> - **Engine:** A refused download's log line names the server that answered and its error code ([02a69b6b7](https://github.com/heygen-com/hyperframes/commit/02a69b6b7ba4bf329990b0585339032d82755a9b), [#9101](https://github.com/heygen-com/hyperframes/pull/9101)).
> - **CLI:** Check warns on a blank stretch between two hard cuts ([bf582adaa](https://github.com/heygen-com/hyperframes/commit/bf582adaa326a0f8e3381cceb0c17add5bcab6ce), [#9059](https://github.com/heygen-com/hyperframes/pull/9059)).
> …

### [v0.9.106](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.106)
<sub>2026-11-29 · yesterday</sub>

> **HyperFrames v0.9.106**
> Released on 2026-11-29.
> Sealed previews now edit like open ones: drags, resizes and crops move with the layer and save the same box. This release also carries every change made for 0.9.105, which was never published. Editors and preview runtimes from different releases edit together, as in every published release.
> **Features**
> - **Core:** Log one line of font counts per compile ([569be9173](https://github.com/heygen-com/hyperframes/commit/569be9173e861fe4852a96a58c65a23e1a3f9ff0), [#9045](https://github.com/heygen-com/hyperframes/pull/9045)).
> - **Studio:** A host can prepare a reloaded preview before it is shown ([a7782f663](https://github.com/heygen-com/hyperframes/commit/a7782f663c9a7c913590233bb1912e186e1c1dc7), [#9042](https://github.com/heygen-com/hyperframes/pull/9042)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [fix(cli): check keeps its page requests independent of measured contr…](https://github.com/heygen-com/hyperframes/commit/3dea0cddce46aed4e36621ce09832b3ea4c4c8e5) | WaterrrForever |
| 2026-11-30 | [perf(producer): report each calibration sample's capture time (#9140)](https://github.com/heygen-com/hyperframes/commit/bdb01eb4eec944f39ad3bac3350a7d6477d9d8da) | jrusso1020 |
| 2026-11-30 | [docs: the free-agents videos load from static.heygen.ai (#9141)](https://github.com/heygen-com/hyperframes/commit/29b84deed0e89808beb34b0ddf26e2eb1967d55a) | WaterrrForever |
| 2026-11-30 | [fix(core): naming an element with a very long text reads only its sta…](https://github.com/heygen-com/hyperframes/commit/fbf985217be09946d88089e26954ae200c223c07) | miguel-heygen |
| 2026-11-30 | [chore: release v0.10.2 (#9139)](https://github.com/heygen-com/hyperframes/commit/a301325735ba26bc90ca7581d7e5fcdc6a4684d5) | miguel-heygen |
| 2026-11-30 | [fix(studio): a held edit answered too late never blanks a page alread…](https://github.com/heygen-com/hyperframes/commit/e204ae232c4f73cc7ed0f538a86e96a796ab1b46) | miguel-heygen |
| 2026-11-30 | [fix(cli): debian and ubuntu users get the .deb from the app download …](https://github.com/heygen-com/hyperframes/commit/8a0295a4f0bedae7469fd4afd57fa4428cdd6265) | miguel-heygen |
| 2026-11-30 | [fix(studio): browser tests run the page runtime built from the checko…](https://github.com/heygen-com/hyperframes/commit/82935682128e9f12758b8ea8e0ff6ae62272df18) | miguel-heygen |
| 2026-11-30 | [fix(core): the preview keeps playing while a muted 4K clip's own file…](https://github.com/heygen-com/hyperframes/commit/08c2b1d97f2849f13ec75d96fa4aff56dbcc7e30) | miguel-heygen |
| 2026-11-30 | [chore: release v0.10.1 (#9134)](https://github.com/heygen-com/hyperframes/commit/0cd1822d834501ec46a786611a65c6b7e6cb7659) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
