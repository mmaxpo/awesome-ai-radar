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
| ⭐ **Stars** | 117.4k |
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [282](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.84](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.84) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 600.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.84](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.84)
<sub>2026-12-31 · today</sub>

> **HyperFrames v0.10.84**
> Released on 2026-12-31.
> More commands leave your source files intact. In Studio, undoing an edit leaves another writer's change in place.
> **Files**
> - Capturing a local page, transcription, background removal and media generation no longer replace the page, recording or media you give them. ([b850db437e](https://github.com/heygen-com/hyperframes/commit/b850db437ef90292cf2a84c7e74907497e09881d), [#11288](https://github.com/heygen-com/hyperframes/pull/11288))
> - Cloud render downloads, `measure frames` and `measure events` no longer replace your page, clips or source video. ([9f653559d0](https://github.com/heygen-com/hyperframes/commit/9f653559d0bc327d5f33e9bdb93ea06bb1ac2d4a), [#11289](https://github.com/heygen-com/hyperframes/pull/11289))
> …

### [v0.10.83](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.83)
<sub>2026-12-30 · today</sub>

> **HyperFrames v0.10.83**
> Released on 2026-12-30.
> Renders and snapshots leave your source files intact. In Studio, clips land where you drop them on long timelines, and preview audio plays through a split without a gap.
> **Files and sharing**
> - Renders, batches and comparisons preserve source files, frames and playlists. ([43b724697a](https://github.com/heygen-com/hyperframes/commit/43b724697ae11ba6959942b23bfd9c26a68c6a22), [#11286](https://github.com/heygen-com/hyperframes/pull/11286))
> - Snapshots preserve input pages and existing contact sheets. ([a25b04ae40](https://github.com/heygen-com/hyperframes/commit/a25b04ae40d2cc28b3e47722f4d36af6390b8458), [#11265](https://github.com/heygen-com/hyperframes/pull/11265))
> …

### [v0.10.82](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.82)
<sub>2026-12-30 · yesterday</sub>

> **HyperFrames v0.10.82**
> Released on 2026-12-29.
> Some renders on Windows no longer stop before the first frame.
> **Rendering**
> - Windows uses the system temporary folder again for render files and cached frames. Clearing that folder during a render can interrupt it. ([ec4e3d96d7](https://github.com/heygen-com/hyperframes/commit/ec4e3d96d728264019f76519f538403cb34a479e), [#11243](https://github.com/heygen-com/hyperframes/pull/11243))
> - If the browser page crashes during a render, HyperFrames retries the affected part of the video. ([9f96b4615d](https://github.com/heygen-com/hyperframes/commit/9f96b4615d1afdf2074f5b91f6d56a2f49356a90), [#10832](https://github.com/heygen-com/hyperframes/pull/10832))
> …

### [v0.10.81](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.81)
<sub>2026-12-29 · 2d ago</sub>

> **HyperFrames v0.10.81**
> Released on 2026-12-29.
> Studio keeps newly added pictures when you type in Code. PNG and HLS exports now keep files whose names fall outside the export’s naming patterns.
> **Studio**
> - If you add a picture with Code open, your next keystroke no longer removes it. Retrying a failed save keeps the picture too. ([41622fbc24](https://github.com/heygen-com/hyperframes/commit/41622fbc241384e547c81f9386d8616115a32138), [#11057](https://github.com/heygen-com/hyperframes/pull/11057))
> - When you reopen a project after an interrupted Undo, Studio keeps any newer file saved under the same name. ([11a0859323](https://github.com/heygen-com/hyperframes/commit/11a0859323e875622f03af2b214cf1be46cd0fe4), [#11156](https://github.com/heygen-com/hyperframes/pull/11156))
> …

### [v0.10.80](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.80)
<sub>2026-12-28 · 3d ago</sub>

> **HyperFrames v0.10.80**
> Released on 2026-12-28.
> Two renders started in the same second now get separate default filenames. Studio and the CLI also preserve edits made while a save or media check is in progress.
> **Breaking change for scripts**
> - Default render filenames now include a random suffix after the timestamp so simultaneous renders get separate files. If your script predicts the filename, pass `--output renders/final.mp4` instead. Give concurrent runs distinct paths. For a single background render, read `outputPath` from `--background --json`. ([d92ee43a66](https://github.com/heygen-com/hyperframes/commit/d92ee43a660fdd573ab11afe79436adedaadf991), [#11159](https://github.com/heygen-com/hyperframes/pull/11159))
> - `hyperframes diff` now writes each moment's cell, original and yours pictures to `worst-cells/` in the `--out` folder. The sheet stays at `worst.jpg`, and a run with no worst moments removes it. Read the paths from `worst[].cell.picture` and `sheet` in the `--json` result. Pictures left at the top level by earlier versions are not removed or updated. ([24d6e14a12](https://github.com/heygen-com/hyperframes/commit/24d6e14a12860d9c538c83027d4905c6eaa68d77), [#11153](https://github.com/heygen-com/hyperframes/pull/11153))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [chore(catalog): publish generated catalog (#11316)](https://github.com/heygen-com/hyperframes/commit/b091a57706427a78f4cd726f586db7e374536c82) | heygen-ci-sync[bot] |
| 2026-12-31 | [fix(docs): keep apostrophes in the catalog's copy-paste examples (#11…](https://github.com/heygen-com/hyperframes/commit/87c38af42a5fd093db01f893347548504372e987) | jrusso1020 |
| 2026-12-31 | [fix(docs): show the panel on catalog pages that only have a recorded …](https://github.com/heygen-com/hyperframes/commit/94bbc8d97f8870dcab361821a6e9a3b9d60bc3be) | jrusso1020 |
| 2026-12-31 | [fix(registry): show a plain apostrophe in the Chat Thread default mes…](https://github.com/heygen-com/hyperframes/commit/fac922613eaec94df92d3f48b697bea54fc1c4c5) | jrusso1020 |
| 2026-12-31 | [docs(determinism): say which frames can still differ between renders …](https://github.com/heygen-com/hyperframes/commit/28237ed7e82f60b412720f2ec8e76fe97b20c9ff) | miguel-heygen |
| 2026-12-31 | [chore: release v0.10.84 (#11314)](https://github.com/heygen-com/hyperframes/commit/4dd2af4ff563dc07decdb00600a71f67bc340331) | miguel-heygen |
| 2026-12-31 | [test(engine): stall page counts pass in any test order (#11309)](https://github.com/heygen-com/hyperframes/commit/0a49bfbf7d9ae8bfc3f9c3aea8672060382e93d0) | miguel-heygen |
| 2026-12-30 | [chore(catalog): publish generated catalog (#10718)](https://github.com/heygen-com/hyperframes/commit/0a4e9f54e12448b0d9e22de4dd6093311ac2f4b8) | heygen-ci-sync[bot] |
| 2026-12-30 | [fix(engine): make BeginFrame frames independent of the frames drawn b…](https://github.com/heygen-com/hyperframes/commit/fc0454cbdfb4ee45fcb635747dcab0e52152d846) | miguel-heygen |
| 2026-12-30 | [fix(docs): make catalog previews load in current player versions (#11…](https://github.com/heygen-com/hyperframes/commit/222131bce54207a36b24f393a3323dc616b210f2) | jrusso1020 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
