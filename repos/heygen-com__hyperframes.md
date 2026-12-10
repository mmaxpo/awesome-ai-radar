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
| ⭐ **Stars** | 98.4k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [321](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.32](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.32) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 563.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.32](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.32)
<sub>2026-12-10 · today</sub>

> **HyperFrames v0.10.32**
> Released on 2026-12-10.
> You can now sign in to HyperFrames from ChatGPT and Codex cloud sandboxes. This release also tightens Auto's edit check and keeps Studio preview editing working when a page sets its own policy meta.
> **Fixes**
> - **Core:** A page's own policy meta after the runtime keeps the preview's editing ([221e7ce5fe](https://github.com/heygen-com/hyperframes/commit/221e7ce5fe2a79fe3d23cfb86aac122c4f796a07), [#9884](https://github.com/heygen-com/hyperframes/pull/9884)).
> - **CLI:** Sign in from ChatGPT and Codex cloud sandboxes ([0582d14217](https://github.com/heygen-com/hyperframes/commit/0582d14217dd18dde02a66a3194a6649e0997f99), [#9877](https://github.com/heygen-com/hyperframes/pull/9877)).
> …

### [v0.10.31](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.31)
<sub>2026-12-10 · today</sub>

> **HyperFrames v0.10.31**
> Released on 2026-12-10.
> Snapshot now takes a single HTML file, and Studio no longer re-checks a clip it cannot read on every preview request. Renders spend less time on repeated browser checks.
> **Breaking Changes**
> - **Core:** `@hyperframes/parsers/timeline-lanes-html` moved to `@hyperframes/core/timeline-lanes-html`. `laneClipsOfHtml` now places clips with the runtime's own timing, so its rows match the timeline ([de023acce7](https://github.com/heygen-com/hyperframes/commit/de023acce7a42788c020f663f9c42a55fcea87e2), [#9791](https://github.com/heygen-com/hyperframes/pull/9791)).
> **Fixes**
> …

### [v0.10.30](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.30)
<sub>2026-12-10 · today</sub>

> **HyperFrames v0.10.30**
> Released on 2026-12-10.
> HDR renders now apply clip-path and mask-image on HDR video and keep it visible through shader transitions. Cloud renders unpack large projects more reliably, and lint warns when Arabic text is split letter by letter.
> **Features**
> - **Parsers:** `laneClipsOfHtml` reads a page's timeline rows from its HTML ([e90fdecbf9](https://github.com/heygen-com/hyperframes/commit/e90fdecbf96dd8d2297bcce56e2229640940b421), [#9813](https://github.com/heygen-com/hyperframes/pull/9813)).
> - **Lint:** Warns when Arabic, Persian or Urdu text is split into one element per letter, which shows its letters unjoined ([1856ec7e5e](https://github.com/heygen-com/hyperframes/commit/1856ec7e5ee113a967309536ea53aad2af478885), [#9812](https://github.com/heygen-com/hyperframes/pull/9812)).
> …

### [v0.10.29](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.29)
<sub>2026-12-09 · yesterday</sub>

> **HyperFrames v0.10.29**
> Released on 2026-12-09.
> Renders run on one worker when Chrome has no WebGL, instead of refusing to start. Auto runs get past a silent clip, and Studio makes preview copies faster on bigger machines.
> **Features**
> - Agents that read `.agents/plugins/marketplace.json` can install the HyperFrames plugin and skills from this repo ([1a027bf5d3](https://github.com/heygen-com/hyperframes/commit/1a027bf5d3e93dc8ac9770a372248b72fdd70cf9), [#9195](https://github.com/heygen-com/hyperframes/pull/9195)).
> - **Core:** Timeline rows come from one lane packer that also works without a player ([1302343e59](https://github.com/heygen-com/hyperframes/commit/1302343e59bd3222c14ddbbe3b61b30821673cdd), [#9763](https://github.com/heygen-com/hyperframes/pull/9763)).
> …

### [v0.10.28](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.28)
<sub>2026-12-09 · yesterday</sub>

> **HyperFrames v0.10.28**
> Released on 2026-12-09.
> Timeline edits in a sealed preview find their clip even when the page copy never arrives. Blurred grows and turns render at the right size, and a reload no longer waits on a hidden preview.
> **Fixes**
> - **Producer:** A failed probe's stack reaches the debug log ([fa007f68b9](https://github.com/heygen-com/hyperframes/commit/fa007f68b9287a02c43dc31e4d5cfd3c43b97023), [#9750](https://github.com/heygen-com/hyperframes/pull/9750)).
> - **Studio:** A sealed preview's timeline edits find their clip when the page copy does not come ([08b30730da](https://github.com/heygen-com/hyperframes/commit/08b30730da086eba9a26a07c2e5c64dad2fd9708), [#9749](https://github.com/heygen-com/hyperframes/pull/9749)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [perf(engine): use aligned Uint16Array views in HDR pixel compositing …](https://github.com/heygen-com/hyperframes/commit/6f5856ca2ef5aea57d08fde507266589bfe87c10) | miguel-heygen |
| 2026-12-10 | [feat(lint): warn when an RTL inline-block or flex word row lacks dir …](https://github.com/heygen-com/hyperframes/commit/fdae4dc21a562f3be7b47cb92fed92d9648aab08) | miguel-heygen |
| 2026-12-10 | [fix(studio-server): a slow disk no longer freezes the server while a …](https://github.com/heygen-com/hyperframes/commit/9d375a49bf9446c74fabdb329193fc9ef8bb6c7d) | miguel-heygen |
| 2026-12-10 | [perf(studio): split preview gesture hold out of previewChannel so ui …](https://github.com/heygen-com/hyperframes/commit/535ad410f264610d6bc4a9ce1ad62d6bcca0eb7c) | miguel-heygen |
| 2026-12-10 | [fix(studio): close paused video frame host when preview iframe unmoun…](https://github.com/heygen-com/hyperframes/commit/2e7ea2f498026c66de67d8a2ac213dea14f3941e) | miguel-heygen |
| 2026-12-10 | [perf(producer): stream multi-worker BeginFrame WebM renders directly …](https://github.com/heygen-com/hyperframes/commit/2bd7d0a8fdf69c212a0694bbd39054352bd1440b) | miguel-heygen |
| 2026-12-10 | [perf(core): fetch Google Font woff2 files and text chunks concurrentl…](https://github.com/heygen-com/hyperframes/commit/7e6928fa02360b67e7b40b29f68f9d303e4af027) | miguel-heygen |
| 2026-12-10 | [perf(studio): preempt in-flight video thumbnail decodes when playback…](https://github.com/heygen-com/hyperframes/commit/24fae1270359cd68202ad276e500f1b64d84c09d) | miguel-heygen |
| 2026-12-10 | [fix(core): a right-click on another element during a text edit opens …](https://github.com/heygen-com/hyperframes/commit/598e36d2b1953edf231bff4147f95f9f80863def) | miguel-heygen |
| 2026-12-10 | [perf(engine): header-only image HDR color-space probing (#9890)](https://github.com/heygen-com/hyperframes/commit/f76fa2709c58834683fc1c422deff71dfc92b28a) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
