# heygen-com/hyperframes

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.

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
| ⭐ **Stars** | 112.6k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [323](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.64](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.64) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 584.7 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.64](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.64)
<sub>2026-12-23 · today</sub>

> **HyperFrames v0.10.64**
> Released on 2026-12-23.
> Cuts are cleaner: no black frame between two clips, and a clip split inside a fade keeps its loudness. Arrow keys pressed while a keyframe is still saving are no longer lost. In the EU, the EEA, the UK and Switzerland, usage data is now off until you turn it on.
> **Changes you may notice**
> - **Core:** A scene file with no `data-composition-id` on an element inside its body now stays empty in the preview, as it already did in the finished video. Put the id on an element inside the body. An SVG element no longer loads a scene file: use a `div` ([fad85485fb](https://github.com/heygen-com/hyperframes/commit/fad85485fb3ab694480467263624e113993cffde), [#10732](https://github.com/heygen-com/hyperframes/pull/10732)).
> - **CLI:** `hyperframes usage` now asks once per coding tool before it reads that tool's sign-in, in a terminal too. An older yes no longer counts, an older no still does. With `--json`, or when an agent runs it, it does not ask and reads nothing until you have said yes, for example with `hyperframes usage --harness codex --allow` ([dcac78eaed](https://github.com/heygen-com/hyperframes/commit/dcac78eaeddcce1afe9c54656ce7e97d10af7093), [#10731](https://github.com/heygen-com/hyperframes/pull/10731)).
> …

### [v0.10.63](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.63)
<sub>2026-12-22 · today</sub>

> **HyperFrames v0.10.63**
> Released on 2026-12-22.
> `hyperframes check` no longer spends seconds on a still stretch it cannot verify, playback waits 20 seconds at most for a clip whose data only drips in, and suggested commands work for folder names with quotes or special characters.
> **Changes you may notice**
> - **Player:** On a very slow connection a clip can stand still and silent while the film plays on. It comes back when its data has caught up, or after a jump ([8739e07f82](https://github.com/heygen-com/hyperframes/commit/8739e07f82412314ba4fc0292300d9dd8cc8bea6), [#10668](https://github.com/heygen-com/hyperframes/pull/10668)).
> **Fixes**
> …

### [v0.10.62](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.62)
<sub>2026-12-22 · today</sub>

> **HyperFrames v0.10.62**
> Released on 2026-12-22.
> Every command says what to do when a project's `index.html` is empty, and `snapshot` no longer reports success when a video could not be drawn. The first picture after a cut follows the order you wrote your animations in.
> **Changes you may notice**
> - **CLI:** `snapshot` ends with an error where it used to succeed with a black video ([2bffc7c913](https://github.com/heygen-com/hyperframes/commit/2bffc7c9138ccdce94da086310e04de72d84db48), [#10655](https://github.com/heygen-com/hyperframes/pull/10655)).
> - **Core:** Where several animations start at the same cut, the first picture can differ from 0.10.61 ([9bacd2b814](https://github.com/heygen-com/hyperframes/commit/9bacd2b814c74b69f9579ab034af095b6d3a1d88), [#10662](https://github.com/heygen-com/hyperframes/pull/10662)).
> …

### [v0.10.61](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.61)
<sub>2026-12-22 · yesterday</sub>

> **HyperFrames v0.10.61**
> Released on 2026-12-22.
> Exports accept more screen recordings whose last picture stays on screen, and `render`, `check` and `snapshot` start sooner in projects with large footage. Splitting a clip keeps its fades, speed ramp and volume, and HDR exports play sped-up clips at the right speed.
> **Changes you may notice**
> - **SDK:** `addElement` refuses HTML whose root cannot be edited, such as `<style>`, `<link>` or `<template>`, and a `<script>` inside a `<template>` ([5a3cd6541a](https://github.com/heygen-com/hyperframes/commit/5a3cd6541ad755eda770f46209687e4c4edde603), [#10610](https://github.com/heygen-com/hyperframes/pull/10610)).
> - **CLI:** `check` can take longer when it suspects a picture that stands still, and can report `hold_unverified` as information ([29ba3cc4a3](https://github.com/heygen-com/hyperframes/commit/29ba3cc4a3921cc6ede702d7eacaf81a1a64eaaa), [#10592](https://github.com/heygen-com/hyperframes/pull/10592)).
> …

### [v0.10.60](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.60)
<sub>2026-12-22 · yesterday</sub>

> **HyperFrames v0.10.60**
> Released on 2026-12-22.
> Space plays and pauses again after you click a clip in the Studio timeline, and trim, split and drag keep working. Distributed renders no longer copy large footage, so they need far less disk space. Checks finish faster on cards with many short lines, and review videos and cloud render ZIPs can be up to 3 GiB.
> **Changes you may notice**
> - **Studio:** `useClipboard` no longer takes `waitForPendingDomEditSaves`: remove it when you upgrade. Copy and paste now wait on their own for saves Studio knows about, so an app with its own save queue must wait for that queue before it calls them ([9f07a2765a](https://github.com/heygen-com/hyperframes/commit/9f07a2765a7494b777b8d511827e158edbd3394b), [#10618](https://github.com/heygen-com/hyperframes/pull/10618)).
> - **Producer:** A saved v2 plan on the same disk now shares its project's video, audio and image files. If you edit one in place, the plan no longer renders, so plan again. An edit during a render fails it with `SOURCE_FILE_CHANGED`. To change a clip and keep the plan, write a new file and rename it over the old one ([368cc09054](https://github.com/heygen-com/hyperframes/commit/368cc09054650d2027cf3bfdf539c83ce23a1fa2), [#10624](https://github.com/heygen-com/hyperframes/pull/10624)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(core): a scene file with no composition id shows again (#10744)](https://github.com/heygen-com/hyperframes/commit/cb0ab1baae2ba4e1ab75863c2def628dc407e501) | miguel-heygen |
| 2026-12-23 | [chore(mcp): registry listing icon and new description (server.json 1.…](https://github.com/heygen-com/hyperframes/commit/01f1e42a20b64bc46abca2d28c327c4b74cbfb26) | ukimsanov |
| 2026-12-23 | [fix(cli): snapshot draws shader transitions as the render does (#10735)](https://github.com/heygen-com/hyperframes/commit/78212eb8bda226f63417c624bc307fdf12e3d888) | miguel-heygen |
| 2026-12-23 | [fix(studio): a folder swapped during a recording shows its new files …](https://github.com/heygen-com/hyperframes/commit/bf2e53ba0bf2be3cb532d166e0502099d1e140f7) | miguel-heygen |
| 2026-12-23 | [fix(cli): remove ASS override tags when importing SRT captions (#10558)](https://github.com/heygen-com/hyperframes/commit/23cba480dd759ee05897ab95271e6b9f28c783ff) | miguel-heygen |
| 2026-12-23 | [chore: release v0.10.64 (#10737)](https://github.com/heygen-com/hyperframes/commit/c0a47f10f427f87c9b08ce7f035fbf15b81329e5) | miguel-heygen |
| 2026-12-23 | [fix(core,cli): load only compositions as sub-compositions (#10732)](https://github.com/heygen-com/hyperframes/commit/fad85485fb3ab694480467263624e113993cffde) | jrusso1020 |
| 2026-12-23 | [fix(cli): ask per coding tool before usage reads its sign-in (#10731)](https://github.com/heygen-com/hyperframes/commit/dcac78eaeddcce1afe9c54656ce7e97d10af7093) | vanceingalls |
| 2026-12-23 | [fix(sdk): keep an odd variable id from changing other root styles (#1…](https://github.com/heygen-com/hyperframes/commit/420e6d5096a1b97f5a5118c4501034f54455672b) | jrusso1020 |
| 2026-12-23 | [chore(github): telemetry code needs a maintainer's review, and PRs as…](https://github.com/heygen-com/hyperframes/commit/75bee638ed274197d31ada73945b4f3e055acb32) | vanceingalls |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
