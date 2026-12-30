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
| ⭐ **Stars** | 116.7k |
| 🍴 **Forks** | 11.3k |
| 🐞 **Open issues + PRs** | [277](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.82](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.82) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 596.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.82](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.82)
<sub>2026-12-30 · today</sub>

> **HyperFrames v0.10.82**
> Released on 2026-12-29.
> Some renders on Windows no longer stop before the first frame.
> **Rendering**
> - Windows uses the system temporary folder again for render files and cached frames. Clearing that folder during a render can interrupt it. ([ec4e3d96d7](https://github.com/heygen-com/hyperframes/commit/ec4e3d96d728264019f76519f538403cb34a479e), [#11243](https://github.com/heygen-com/hyperframes/pull/11243))
> - If the browser page crashes during a render, HyperFrames retries the affected part of the video. ([9f96b4615d](https://github.com/heygen-com/hyperframes/commit/9f96b4615d1afdf2074f5b91f6d56a2f49356a90), [#10832](https://github.com/heygen-com/hyperframes/pull/10832))
> …

### [v0.10.81](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.81)
<sub>2026-12-29 · yesterday</sub>

> **HyperFrames v0.10.81**
> Released on 2026-12-29.
> Studio keeps newly added pictures when you type in Code. PNG and HLS exports now keep files whose names fall outside the export’s naming patterns.
> **Studio**
> - If you add a picture with Code open, your next keystroke no longer removes it. Retrying a failed save keeps the picture too. ([41622fbc24](https://github.com/heygen-com/hyperframes/commit/41622fbc241384e547c81f9386d8616115a32138), [#11057](https://github.com/heygen-com/hyperframes/pull/11057))
> - When you reopen a project after an interrupted Undo, Studio keeps any newer file saved under the same name. ([11a0859323](https://github.com/heygen-com/hyperframes/commit/11a0859323e875622f03af2b214cf1be46cd0fe4), [#11156](https://github.com/heygen-com/hyperframes/pull/11156))
> …

### [v0.10.80](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.80)
<sub>2026-12-28 · 2d ago</sub>

> **HyperFrames v0.10.80**
> Released on 2026-12-28.
> Two renders started in the same second now get separate default filenames. Studio and the CLI also preserve edits made while a save or media check is in progress.
> **Breaking change for scripts**
> - Default render filenames now include a random suffix after the timestamp so simultaneous renders get separate files. If your script predicts the filename, pass `--output renders/final.mp4` instead. Give concurrent runs distinct paths. For a single background render, read `outputPath` from `--background --json`. ([d92ee43a66](https://github.com/heygen-com/hyperframes/commit/d92ee43a660fdd573ab11afe79436adedaadf991), [#11159](https://github.com/heygen-com/hyperframes/pull/11159))
> - `hyperframes diff` now writes each moment's cell, original and yours pictures to `worst-cells/` in the `--out` folder. The sheet stays at `worst.jpg`, and a run with no worst moments removes it. Read the paths from `worst[].cell.picture` and `sheet` in the `--json` result. Pictures left at the top level by earlier versions are not removed or updated. ([24d6e14a12](https://github.com/heygen-com/hyperframes/commit/24d6e14a12860d9c538c83027d4905c6eaa68d77), [#11153](https://github.com/heygen-com/hyperframes/pull/11153))
> …

### [v0.10.79](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.79)
<sub>2026-12-27 · 2d ago</sub>

> **HyperFrames v0.10.79**
> Released on 2026-12-27.
> Exports keep sound that is embedded in the page, the US, world and Spain map blocks no longer miss their map in an export when a download fails, and quick edits to an animation in Studio no longer replace each other. Repeated `snapshot` and `check` calls are faster.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

### [v0.10.78](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.78)
<sub>2026-12-27 · 3d ago</sub>

> **HyperFrames v0.10.78**
> Released on 2026-12-27.
> Distributed renders have a new option that draws the slow parts of a film in larger tiles. Scenes with a camera zoomed into strong glows can finish in about half the time.
> **New option**
> - **Render:** `renderChunk` and `renderChunkV2` accept `largeRasterTiles: true`. A part of a chunk is then drawn in larger tiles, and so is a whole chunk when it is tried again after its capture stalled. The option is off by default, and renders on your own computer do not use it ([8e8987097b](https://github.com/heygen-com/hyperframes/commit/8e8987097b96183d5635bb5c200e2ed1b0e70a0f), [#11064](https://github.com/heygen-com/hyperframes/pull/11064)).
> **Full changelog**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(registry): keep the carousel and three titles in sync when they s…](https://github.com/heygen-com/hyperframes/commit/5f22c7d692a1ab2b87de4f9c2e947c8c8fa002ec) | miguel-heygen |
| 2026-12-30 | [fix(studio): no "unused" label when a film loads its own script file …](https://github.com/heygen-com/hyperframes/commit/c33f653f5146baad01a14b9cef55fde40893a546) | jrusso1020 |
| 2026-12-30 | [fix(studio): capture and thumbnails show the previewed variable value…](https://github.com/heygen-com/hyperframes/commit/d6f417fc95850f240224cd8ed9587d57a2294530) | jrusso1020 |
| 2026-12-30 | [fix(cli): preserve page edits when auto next refuses a saved library …](https://github.com/heygen-com/hyperframes/commit/de701303120ce83e764c34655252328c76adbf18) | miguel-heygen |
| 2026-12-30 | [fix(studio-server): retry a failed video probe once before delaying p…](https://github.com/heygen-com/hyperframes/commit/e436c62a95511c9364b64ce2d50333019d1adf51) | miguel-heygen |
| 2026-12-30 | [test(producer): check rendered color patches against their authored v…](https://github.com/heygen-com/hyperframes/commit/620520197a508a69633a0101cb00784b63d1bb3d) | miguel-heygen |
| 2026-12-30 | [fix(core): let charts load after a D3 transition is interrupted (#11279)](https://github.com/heygen-com/hyperframes/commit/e4fa012cf2e768c83b9f755b9a7ef9e97815be29) | miguel-heygen |
| 2026-12-30 | [fix(lint): keep small labels out of the full-screen flash warning (#1…](https://github.com/heygen-com/hyperframes/commit/752b829427523e5da28c5e02c63b3b5936119214) | miguel-heygen |
| 2026-12-30 | [fix(registry): draw each Exploded Stack on its own canvas (#11281)](https://github.com/heygen-com/hyperframes/commit/427caa5ee81a01bec85a3a4a3f1d0ca20b3a78e5) | miguel-heygen |
| 2026-12-30 | [test(cli): reuse identical clip reads in segment comparisons (#11278)](https://github.com/heygen-com/hyperframes/commit/043c5a8586a1db56f03a33b323cfab67f56203d7) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
