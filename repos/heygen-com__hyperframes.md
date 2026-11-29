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
| ⭐ **Stars** | 92.4k |
| 🍴 **Forks** | 8.6k |
| 🐞 **Open issues + PRs** | [331](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.9.106](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.106) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 549.3 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.9.106](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.106)
<sub>2026-11-29 · today</sub>

> **HyperFrames v0.9.106**
> Released on 2026-11-29.
> Sealed previews now edit like open ones: drags, resizes and crops move with the layer and save the same box. This release also carries every change made for 0.9.105, which was never published. Editors and preview runtimes from different releases edit together, as in every published release.
> **Features**
> - **Core:** Log one line of font counts per compile ([569be9173](https://github.com/heygen-com/hyperframes/commit/569be9173e861fe4852a96a58c65a23e1a3f9ff0), [#9045](https://github.com/heygen-com/hyperframes/pull/9045)).
> - **Studio:** A host can prepare a reloaded preview before it is shown ([a7782f663](https://github.com/heygen-com/hyperframes/commit/a7782f663c9a7c913590233bb1912e186e1c1dc7), [#9042](https://github.com/heygen-com/hyperframes/pull/9042)).
> …

### [v0.9.104](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.104)
<sub>2026-11-27 · yesterday</sub>

> **HyperFrames v0.9.104**
> Released on 2026-11-27.
> A sealed canvas drag keeps its drop again, sealed previews load as fast as open ones, and Studio's server stops blocking on waveform reads. Timeline clips load media only from their own project, and a busy preview reload retries after the server's wait.
> **Features**
> - **Core:** A frame-presented wait can be asked to run longer, up to 15 s ([4c92e37a7](https://github.com/heygen-com/hyperframes/commit/4c92e37a708662240c1a96d53d0565332a1aea8d), [#8976](https://github.com/heygen-com/hyperframes/pull/8976)).
> - **Parsers:** Export the size the renderer compiles a composition at ([a7cca1a2e](https://github.com/heygen-com/hyperframes/commit/a7cca1a2e47e7275de366623508e1cb075fa717f), [#8974](https://github.com/heygen-com/hyperframes/pull/8974)).
> …

### [v0.9.103](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.103)
<sub>2026-11-27 · yesterday</sub>

> **HyperFrames v0.9.103**
> Released on 2026-11-27.
> Sealed previews can now hold stage acts, show removed elements as ghosts, and run Delete and arrow nudges in the frame. Cloud renders find files with percent-escaped names, and Windows renders no longer stall on long paths or a hung taskkill.
> **Features**
> - **Studio:** Let a host take presses in a sealed film during a text edit ([831e2ff12](https://github.com/heygen-com/hyperframes/commit/831e2ff1215a4e8aba571300743fdba82bcfd883), [#8968](https://github.com/heygen-com/hyperframes/pull/8968)).
> - **Core:** Stand a removed element back as a ghost in a sealed preview ([ad49fd5b9](https://github.com/heygen-com/hyperframes/commit/ad49fd5b933299b0fb76ac80e895869bd41dd920), [#8956](https://github.com/heygen-com/hyperframes/pull/8956)).
> …

### [v0.9.102](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.102)
<sub>2026-11-27 · 2d ago</sub>

> **HyperFrames v0.9.102**
> Released on 2026-11-27.
> Studio stays responsive when a preview asks for paused frames or the disk holding a history lock stops answering. The CLI reports EPIPE crashes from browser pipes, and core starts safely when the page has no body yet.
> **Fixes**
> - **CLI:** Report non-stdio EPIPE crashes and guard launched browser pipes ([bd477dc45](https://github.com/heygen-com/hyperframes/commit/bd477dc45215c70d98879bb5f3cb9f170184e7e9), [#8949](https://github.com/heygen-com/hyperframes/pull/8949)).
> - **Studio Server:** A history lock on a disk that stops answering no longer freezes the app ([281db3bd6](https://github.com/heygen-com/hyperframes/commit/281db3bd6dfd0cb914f44c3bcfd6f752c86d9c4f), [#8948](https://github.com/heygen-com/hyperframes/pull/8948)).
> …

### [v0.9.101](https://github.com/heygen-com/hyperframes/releases/tag/v0.9.101)
<sub>2026-11-26 · 2d ago</sub>

> **HyperFrames v0.9.101**
> Released on 2026-11-26.
> Studio's crop frame, rotate handle and group outlines now move with the selection, and hosts can measure the preview stage. Renders read the right CPU quota and probe inline audio correctly.
> **Features**
> - **Core:** Measure preview stage layout and styles over the editing port ([f00e93479](https://github.com/heygen-com/hyperframes/commit/f00e93479546eca4c7d841859174fe32d53b2564), [#8937](https://github.com/heygen-com/hyperframes/pull/8937)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [fix(studio-server): a same-size clip copied over with its time kept g…](https://github.com/heygen-com/hyperframes/commit/c679dff75ab1231689773271a750aaf6ccf28020) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts a clip list read again gi…](https://github.com/heygen-com/hyperframes/commit/05b34df828e49a622e492cdf2d5c4e745ae205f7) | miguel-heygen |
| 2026-11-29 | [ci: a sealed parity row can read chosen edit accuracy cases, and scal…](https://github.com/heygen-com/hyperframes/commit/a7d1496255dc1daea16b1060a7484c87129440d0) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts an undo that adds, remove…](https://github.com/heygen-com/hyperframes/commit/915ea43110c095f83eab15308458bc7c865f90c4) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts timeline thumbnails in bo…](https://github.com/heygen-com/hyperframes/commit/556d44929e964f04f7e38a96f3d09832e6a4f5e2) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts a selected layer's canvas…](https://github.com/heygen-com/hyperframes/commit/1f4a9b758887755e17247fa89aafa2aa435a5f6f) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts redo and undo of a timing…](https://github.com/heygen-com/hyperframes/commit/38d8d29885e8e51457f6050cc28401bf8f265958) | miguel-heygen |
| 2026-11-29 | [ci: the merge queue measures edit accuracy in a sealed preview too, a…](https://github.com/heygen-com/hyperframes/commit/436c0b62ebfd30f03002353f8517b614cea4ae62) | miguel-heygen |
| 2026-11-29 | [test(studio): the sealed parity gate counts move, resize and rotate h…](https://github.com/heygen-com/hyperframes/commit/6c6c1474eb84066393e21a6f5d13c00eb2290ae0) | miguel-heygen |
| 2026-11-29 | [fix(cli): check measures its screenshots outside the composition's pa…](https://github.com/heygen-com/hyperframes/commit/511edaee740dd6a9fb4f80bb4299d595baea7f7c) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
