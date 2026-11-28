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
| ⭐ **Stars** | 91.8k |
| 🍴 **Forks** | 8.6k |
| 🐞 **Open issues + PRs** | [329](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.9.104](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.104) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 547.4 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.9.104](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.104)
<sub>2026-11-27 · today</sub>

> **HyperFrames v0.9.104**
> Released on 2026-11-27.
> A sealed canvas drag keeps its drop again, sealed previews load as fast as open ones, and Studio's server stops blocking on waveform reads. Timeline clips load media only from their own project, and a busy preview reload retries after the server's wait.
> **Features**
> - **Core:** A frame-presented wait can be asked to run longer, up to 15 s ([4c92e37a7](https://github.com/heygen-com/hyperframes/commit/4c92e37a708662240c1a96d53d0565332a1aea8d), [#8976](https://github.com/heygen-com/hyperframes/pull/8976)).
> - **Parsers:** Export the size the renderer compiles a composition at ([a7cca1a2e](https://github.com/heygen-com/hyperframes/commit/a7cca1a2e47e7275de366623508e1cb075fa717f), [#8974](https://github.com/heygen-com/hyperframes/pull/8974)).
> …

### [v0.9.103](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.103)
<sub>2026-11-27 · today</sub>

> **HyperFrames v0.9.103**
> Released on 2026-11-27.
> Sealed previews can now hold stage acts, show removed elements as ghosts, and run Delete and arrow nudges in the frame. Cloud renders find files with percent-escaped names, and Windows renders no longer stall on long paths or a hung taskkill.
> **Features**
> - **Studio:** Let a host take presses in a sealed film during a text edit ([831e2ff12](https://github.com/heygen-com/hyperframes/commit/831e2ff1215a4e8aba571300743fdba82bcfd883), [#8968](https://github.com/heygen-com/hyperframes/pull/8968)).
> - **Core:** Stand a removed element back as a ghost in a sealed preview ([ad49fd5b9](https://github.com/heygen-com/hyperframes/commit/ad49fd5b933299b0fb76ac80e895869bd41dd920), [#8956](https://github.com/heygen-com/hyperframes/pull/8956)).
> …

### [v0.9.102](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.102)
<sub>2026-11-27 · yesterday</sub>

> **HyperFrames v0.9.102**
> Released on 2026-11-27.
> Studio stays responsive when a preview asks for paused frames or the disk holding a history lock stops answering. The CLI reports EPIPE crashes from browser pipes, and core starts safely when the page has no body yet.
> **Fixes**
> - **CLI:** Report non-stdio EPIPE crashes and guard launched browser pipes ([bd477dc45](https://github.com/heygen-com/hyperframes/commit/bd477dc45215c70d98879bb5f3cb9f170184e7e9), [#8949](https://github.com/heygen-com/hyperframes/pull/8949)).
> - **Studio Server:** A history lock on a disk that stops answering no longer freezes the app ([281db3bd6](https://github.com/heygen-com/hyperframes/commit/281db3bd6dfd0cb914f44c3bcfd6f752c86d9c4f), [#8948](https://github.com/heygen-com/hyperframes/pull/8948)).
> …

### [v0.9.101](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.101)
<sub>2026-11-26 · yesterday</sub>

> **HyperFrames v0.9.101**
> Released on 2026-11-26.
> Studio's crop frame, rotate handle and group outlines now move with the selection, and hosts can measure the preview stage. Renders read the right CPU quota and probe inline audio correctly.
> **Features**
> - **Core:** Measure preview stage layout and styles over the editing port ([f00e93479](https://github.com/heygen-com/hyperframes/commit/f00e93479546eca4c7d841859174fe32d53b2564), [#8937](https://github.com/heygen-com/hyperframes/pull/8937)).
> **Fixes**
> …

### [v0.9.100](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.100)
<sub>2026-11-26 · yesterday</sub>

> **HyperFrames v0.9.100**
> Released on 2026-11-26.
> Sealed group moves, resizes and rotations now update the preview right away, and selection outlines and handles stay lined up while dragging. Studio also stays responsive on oversized preview replies and logs whether a failed preview reload came from the project or Studio.
> **Features**
> - **Studio:** Export shownPreviewFrame so hosts read the promoted preview frame ([3152860f0](https://github.com/heygen-com/hyperframes/commit/3152860f0810dde65f38750b26bd3e4fe737b60d), [#8917](https://github.com/heygen-com/hyperframes/pull/8917)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [feat(studio): report preview requests that end without an answer (#9027)](https://github.com/heygen-com/hyperframes/commit/4ea027eb2887d032589ad89a00cef06b0597167a) | miguel-heygen |
| 2026-11-28 | [fix(studio): a sealed pointermove that steps forgets the raw update's…](https://github.com/heygen-com/hyperframes/commit/95fbc4fc9d217334201f90bd20bd688a3dfbc98f) | miguel-heygen |
| 2026-11-28 | [perf(studio): a sealed gesture steps each pointer position once, not …](https://github.com/heygen-com/hyperframes/commit/d8885713c3dc03836eaa879b491553cab6eb67a6) | miguel-heygen |
| 2026-11-28 | [fix(studio): a sealed resize shows its rescaled crop at once, not aft…](https://github.com/heygen-com/hyperframes/commit/a8332860c396e9224d42b7ea2a9cc8f42918c961) | miguel-heygen |
| 2026-11-28 | [fix(core): a sealed preview keeps a clip's picture while its lighter …](https://github.com/heygen-com/hyperframes/commit/aa1ed294dd87c9343843b8b8df425349f669b6f8) | miguel-heygen |
| 2026-11-28 | [fix(studio): a text edit opened while a panel change saves no longer …](https://github.com/heygen-com/hyperframes/commit/d25cdc2a5d03bb41b0edcc5963923260095e4448) | miguel-heygen |
| 2026-11-28 | [fix(cli): a team member's checkout signs in to their own workspace an…](https://github.com/heygen-com/hyperframes/commit/35d016b7fe4b9a1f948cd2f4938bb3bd854841dc) | miguel-heygen |
| 2026-11-28 | [test(studio): the deleted-clip check waits for the frame's list witho…](https://github.com/heygen-com/hyperframes/commit/4ca0d92ff5a03251c33182c88493e86431b1a438) | miguel-heygen |
| 2026-11-28 | [chore: release v0.9.105 (#9021)](https://github.com/heygen-com/hyperframes/commit/61392dbe2401bb45f1dc053af7e65c80fd3b1ae8) | miguel-heygen |
| 2026-11-28 | [fix(studio): a sealed agent resize draws on the frame, so a scaled bo…](https://github.com/heygen-com/hyperframes/commit/70266b2da556b614022ec4a08f085cf588a400d3) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
