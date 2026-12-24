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
| ⭐ **Stars** | 113.2k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [330](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.68](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.68) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 586.6 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.68](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.68)
<sub>2026-12-24 · today</sub>

> **HyperFrames v0.10.68**
> Released on 2026-12-24.
> `check`, `snapshot` and `render` answer quickly in a folder full of large videos, and on Windows they start far fewer helper processes. Play starts sooner in the middle of a film, and `publish` also leaves the location out of the film inside a motion photo.
> **Changes you may notice**
> - **Docker:** Let running distributed renders finish before you switch images. A chunk refuses a plan made with another FFmpeg version and is not tried again ([2e4f61fad1](https://github.com/heygen-com/hyperframes/commit/2e4f61fad1d6810fa77e59689dbef2b0b26ab292), [#10783](https://github.com/heygen-com/hyperframes/pull/10783)).
> - **Render:** In distributed renders, a video that is linked by URL under an `img` that loads lazily and never comes into view now stops the render. Before, it passed ([e413783b3d](https://github.com/heygen-com/hyperframes/commit/e413783b3de250806ea56a58fdee6ddd641b19f6), [#10786](https://github.com/heygen-com/hyperframes/pull/10786)).
> …

### [v0.10.67](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.67)
<sub>2026-12-23 · today</sub>

> **HyperFrames v0.10.67**
> Released on 2026-12-23.
> Typing in a text on the picture no longer costs the words around it their design, and the design panel no longer deletes them from the file. A title that enters twice stands in the right place however many workers render the film, and `publish` leaves the location out of your photos and videos.
> **Changes you may notice**
> - **Render:** A film whose title or other element enters twice on the same property can look different from an earlier export: the element now stands in its right place in every frame ([8fd5917f4f](https://github.com/heygen-com/hyperframes/commit/8fd5917f4f3712fd6d1ff44cf89decf8426f0974), [#10770](https://github.com/heygen-com/hyperframes/pull/10770)).
> - **Render:** Files from `--crf 0` with `--gpu` get much larger on NVIDIA, Intel and Linux (VAAPI), as their quality is now the highest ([1fded828f0](https://github.com/heygen-com/hyperframes/commit/1fded828f0513447392f8eb5e12d3817a74c58bf), [#10765](https://github.com/heygen-com/hyperframes/pull/10765)).
> …

### [v0.10.66](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.66)
<sub>2026-12-23 · today</sub>

> **HyperFrames v0.10.66**
> Released on 2026-12-23.
> A scene that ends over a video no longer leaves a black frame, a fault in 0.10.64 and 0.10.65. Long films with a slow page can be exported again, and Studio keeps the panels you leave open.
> **Changes you may notice**
> - **Core:** A scene now ends exactly when it says, as in 0.10.63. If the next scene starts a hundredth of a second later and no full picture lies below, the background shows for one frame between them, on a dark page a black frame. 0.10.64 and 0.10.65 closed some of these gaps. Let the next scene start where the last one ends ([5b19191832](https://github.com/heygen-com/hyperframes/commit/5b19191832a4d377c1a75485862cf90fbca76724), [#10756](https://github.com/heygen-com/hyperframes/pull/10756)).
> - **Studio:** Studio opens every project with the panels you left open last, not with all of them. **Window > Reset layout** brings every panel back, for all projects ([6fc9c2d04f](https://github.com/heygen-com/hyperframes/commit/6fc9c2d04f1fea1355eee8e0114b7e3850db2a35), [#10740](https://github.com/heygen-com/hyperframes/pull/10740)).
> …

### [v0.10.65](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.65)
<sub>2026-12-23 · today</sub>

> **HyperFrames v0.10.65**
> Released on 2026-12-23.
> A scene that a script adds to the page shows again when its file has no composition id, in the preview and in the finished video. A snapshot in the middle of a shader transition now shows what the video shows.
> **Changes you may notice**
> - **Core:** A scene file with no `data-composition-id` in its content shows in the preview again, also when its host is written in the page. An export still refuses a film whose page names such a file: put the id on an element inside the file's body ([cb0ab1baae](https://github.com/heygen-com/hyperframes/commit/cb0ab1baae2ba4e1ab75863c2def628dc407e501), [#10744](https://github.com/heygen-com/hyperframes/pull/10744)).
> **Fixes**
> …

### [v0.10.64](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.64)
<sub>2026-12-23 · yesterday</sub>

> **HyperFrames v0.10.64**
> Released on 2026-12-23.
> Cuts are cleaner: no black frame between two clips, and a clip split inside a fade keeps its loudness. Arrow keys pressed while a keyframe is still saving are no longer lost. In the EU, the EEA, the UK and Switzerland, usage data is now off until you turn it on.
> **Changes you may notice**
> - **Core:** A scene file with no `data-composition-id` on an element inside its body now stays empty in the preview, as it already did in the finished video. Put the id on an element inside the body. An SVG element no longer loads a scene file: use a `div` ([fad85485fb](https://github.com/heygen-com/hyperframes/commit/fad85485fb3ab694480467263624e113993cffde), [#10732](https://github.com/heygen-com/hyperframes/pull/10732)).
> - **CLI:** `hyperframes usage` now asks once per coding tool before it reads that tool's sign-in, in a terminal too. An older yes no longer counts, an older no still does. With `--json`, or when an agent runs it, it does not ask and reads nothing until you have said yes, for example with `hyperframes usage --harness codex --allow` ([dcac78eaed](https://github.com/heygen-com/hyperframes/commit/dcac78eaeddcce1afe9c54656ce7e97d10af7093), [#10731](https://github.com/heygen-com/hyperframes/pull/10731)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(core): on iPhone a cut in the player no longer flashes black (#10…](https://github.com/heygen-com/hyperframes/commit/d0c96cb60d8c83783ff49b0837c5fd13f59e276f) | miguel-heygen |
| 2026-12-24 | [fix(core): a jump on iPhone no longer loads the next clip a second ti…](https://github.com/heygen-com/hyperframes/commit/10def708f10b225f43243c1076ce219ebb77c9b6) | miguel-heygen |
| 2026-12-24 | [fix(core): the preview ends on what the last exported frame shows (#1…](https://github.com/heygen-com/hyperframes/commit/f7cb90a5038a55a2b53cca67df39b21aa0b484d0) | miguel-heygen |
| 2026-12-24 | [fix(engine): a WebM with Opus sound shows the right frame and plays i…](https://github.com/heygen-com/hyperframes/commit/ab4bf9d4391720faef98674d382ef9ddc8955e7c) | jrusso1020 |
| 2026-12-24 | [fix(telemetry): a computer set to UTC waits for a yes like an unknown…](https://github.com/heygen-com/hyperframes/commit/388f809fc52e8c99c5eb4136ef350cf19f65f2de) | vanceingalls |
| 2026-12-24 | [fix(core): the last clip stays on screen when film and clip end a hai…](https://github.com/heygen-com/hyperframes/commit/fd414fe4b59adb167f17e8ffa2abfae8182c3efb) | miguel-heygen |
| 2026-12-24 | [fix(studio-server): a project's history knows its owner without Power…](https://github.com/heygen-com/hyperframes/commit/2764aa484ee55c6b6179f0f9eb4d6e0ff4e610b7) | miguel-heygen |
| 2026-12-24 | [fix(producer): render a film whose silent clip sits under an audio el…](https://github.com/heygen-com/hyperframes/commit/a8d30d9c51ac8d176232377f297a970ff8815d0a) | miguel-heygen |
| 2026-12-24 | [chore: release v0.10.68 (#10791)](https://github.com/heygen-com/hyperframes/commit/70963e1af75e6aef9b1d295c8ee556b172ad962a) | miguel-heygen |
| 2026-12-24 | [fix(cli): a command no longer waits a second for a project that is op…](https://github.com/heygen-com/hyperframes/commit/c3a02bc6efdff303b8d18d56399493cce6443bf2) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
