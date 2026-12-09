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
| ⭐ **Stars** | 97.9k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [261](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.29](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.29) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 561.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.29](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.29)
<sub>2026-12-09 · today</sub>

> **HyperFrames v0.10.29**
> Released on 2026-12-09.
> Renders run on one worker when Chrome has no WebGL, instead of refusing to start. Auto runs get past a silent clip, and Studio makes preview copies faster on bigger machines.
> **Features**
> - Agents that read `.agents/plugins/marketplace.json` can install the HyperFrames plugin and skills from this repo ([1a027bf5d3](https://github.com/heygen-com/hyperframes/commit/1a027bf5d3e93dc8ac9770a372248b72fdd70cf9), [#9195](https://github.com/heygen-com/hyperframes/pull/9195)).
> - **Core:** Timeline rows come from one lane packer that also works without a player ([1302343e59](https://github.com/heygen-com/hyperframes/commit/1302343e59bd3222c14ddbbe3b61b30821673cdd), [#9763](https://github.com/heygen-com/hyperframes/pull/9763)).
> …

### [v0.10.28](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.28)
<sub>2026-12-09 · today</sub>

> **HyperFrames v0.10.28**
> Released on 2026-12-09.
> Timeline edits in a sealed preview find their clip even when the page copy never arrives. Blurred grows and turns render at the right size, and a reload no longer waits on a hidden preview.
> **Fixes**
> - **Producer:** A failed probe's stack reaches the debug log ([fa007f68b9](https://github.com/heygen-com/hyperframes/commit/fa007f68b9287a02c43dc31e4d5cfd3c43b97023), [#9750](https://github.com/heygen-com/hyperframes/pull/9750)).
> - **Studio:** A sealed preview's timeline edits find their clip when the page copy does not come ([08b30730da](https://github.com/heygen-com/hyperframes/commit/08b30730da086eba9a26a07c2e5c64dad2fd9708), [#9749](https://github.com/heygen-com/hyperframes/pull/9749)).
> …

### [v0.10.27](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.27)
<sub>2026-12-09 · today</sub>

> **HyperFrames v0.10.27**
> Released on 2026-12-09.
> Audio reads wait up to a minute for a fresh upload, so stems no longer fail right after it lands. HDR renders keep the transparency of videos with alpha.
> **Fixes**
> - **CLI:** Stems wait for a just-uploaded asset instead of failing with asset_not_found ([f2aa3c60e](https://github.com/heygen-com/hyperframes/commit/f2aa3c60e2860f37228a0c7b0405189e52304f60), [#9739](https://github.com/heygen-com/hyperframes/pull/9739)).
> - **Producer:** A resumed forced-drawElement retry keeps its checkpoints until its mode is known ([009733315](https://github.com/heygen-com/hyperframes/commit/009733315ae3367df643bbba9c104a38ccc5701f), [#9737](https://github.com/heygen-com/hyperframes/pull/9737)).
> …

### [v0.10.26](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.26)
<sub>2026-12-09 · today</sub>

> **HyperFrames v0.10.26**
> Released on 2026-12-09.
> Renders that pull in remote media keep one copy of each download while planning, so large projects need about half the disk. A capture page that stops responding now fails in seconds, by name. Local preview servers answer page loads only from their own origin.
> **Features**
> - **Check:** Report a scene that blocks the page when it starts ([21aa49b48f](https://github.com/heygen-com/hyperframes/commit/21aa49b48f153a6140ecea6e516b391d4e3a7b61), [#9712](https://github.com/heygen-com/hyperframes/pull/9712)).
> - **CLI:** Auto run names why it refused on its error line ([9beead7f56](https://github.com/heygen-com/hyperframes/commit/9beead7f56b447f1f12812cc89e50d39a8367e3a), [#9719](https://github.com/heygen-com/hyperframes/pull/9719)).
> …

### [v0.10.25](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.25)
<sub>2026-12-08 · yesterday</sub>

> **HyperFrames v0.10.25**
> Released on 2026-12-08.
> `hyperframes auto` cut-outs now line up with the footage frame for frame. Playlist entries reached through links stay inside the playlist folder, and stalled renders and timed-out page loads say what they were waiting on.
> **Features**
> - **Player:** A previewtiming event reports how the preview loaded and played ([b9aca3361e](https://github.com/heygen-com/hyperframes/commit/b9aca3361e18e150f57eb7069c4d59f91d49e436), [#9667](https://github.com/heygen-com/hyperframes/pull/9667)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [test(producer): the FFmpeg guard's test decides in-process instead of…](https://github.com/heygen-com/hyperframes/commit/66c4118583958f660fcbf54098413536b321afd7) | miguel-heygen |
| 2026-12-09 | [fix(producer): an HDR render warns which CSS effects on HDR video it …](https://github.com/heygen-com/hyperframes/commit/ee78358fc5c953902e80aff22eb92404ed6f5e3e) | miguel-heygen |
| 2026-12-09 | [fix(cli): auto values stay inside the attribute a template writes the…](https://github.com/heygen-com/hyperframes/commit/1f5cb7289c884786491a4318d4414a98a87a5908) | WaterrrForever |
| 2026-12-09 | [chore: release v0.10.29 (#9779)](https://github.com/heygen-com/hyperframes/commit/e13cd59d410cae63cd22e0dc73d1b3d70cf77e35) | miguel-heygen |
| 2026-12-09 | [chore(codegen): resync cloud client from EF 26d0f20a (#9713)](https://github.com/heygen-com/hyperframes/commit/167c26130624cd7d88f13d09caed60cd6955dfba) | heygen-ci-sync[bot] |
| 2026-12-09 | [test(producer): cover the other pages that report a passed compositio…](https://github.com/heygen-com/hyperframes/commit/118ede47cfa79035361435758086ff4728ddd1d7) | jrusso1020 |
| 2026-12-09 | [fix(core): signed URL redaction reads long text in time proportional …](https://github.com/heygen-com/hyperframes/commit/01015863d3798c5f01d295dfacb0c91375573785) | miguel-heygen |
| 2026-12-09 | [fix(lint): keep separate count-up objects apart in the repeated fromT…](https://github.com/heygen-com/hyperframes/commit/36f43bcce165783239d4901e1c0782534a8b3005) | wonjangcloud9 |
| 2026-12-09 | [fix(cli): keep generated transcript word IDs distinct (#9674)](https://github.com/heygen-com/hyperframes/commit/0256761c54787ce65e5f8d92bb6dca9972693d84) | Horse-Plus7 |
| 2026-12-09 | [docs(sdk): explain file listing for multi-file persistence adapters (…](https://github.com/heygen-com/hyperframes/commit/43bf51c2c3d7b9daa5574bea7ebbb7134b20c328) | stevef24 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
