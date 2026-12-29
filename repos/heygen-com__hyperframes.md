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
| ⭐ **Stars** | 116.1k |
| 🍴 **Forks** | 11.2k |
| 🐞 **Open issues + PRs** | [311](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.81](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.81) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 594.0 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.81](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.81)
<sub>2026-12-29 · today</sub>

> **HyperFrames v0.10.81**
> Released on 2026-12-29.
> Studio keeps newly added pictures when you type in Code. PNG and HLS exports now keep files whose names fall outside the export’s naming patterns.
> **Studio**
> - If you add a picture with Code open, your next keystroke no longer removes it. Retrying a failed save keeps the picture too. ([41622fbc24](https://github.com/heygen-com/hyperframes/commit/41622fbc241384e547c81f9386d8616115a32138), [#11057](https://github.com/heygen-com/hyperframes/pull/11057))
> - When you reopen a project after an interrupted Undo, Studio keeps any newer file saved under the same name. ([11a0859323](https://github.com/heygen-com/hyperframes/commit/11a0859323e875622f03af2b214cf1be46cd0fe4), [#11156](https://github.com/heygen-com/hyperframes/pull/11156))
> …

### [v0.10.80](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.80)
<sub>2026-12-28 · yesterday</sub>

> **HyperFrames v0.10.80**
> Released on 2026-12-28.
> Two renders started in the same second now get separate default filenames. Studio and the CLI also preserve edits made while a save or media check is in progress.
> **Breaking change for scripts**
> - Default render filenames now include a random suffix after the timestamp so simultaneous renders get separate files. If your script predicts the filename, pass `--output renders/final.mp4` instead. Give concurrent runs distinct paths. For a single background render, read `outputPath` from `--background --json`. ([d92ee43a66](https://github.com/heygen-com/hyperframes/commit/d92ee43a660fdd573ab11afe79436adedaadf991), [#11159](https://github.com/heygen-com/hyperframes/pull/11159))
> - `hyperframes diff` now writes each moment's cell, original and yours pictures to `worst-cells/` in the `--out` folder. The sheet stays at `worst.jpg`, and a run with no worst moments removes it. Read the paths from `worst[].cell.picture` and `sheet` in the `--json` result. Pictures left at the top level by earlier versions are not removed or updated. ([24d6e14a12](https://github.com/heygen-com/hyperframes/commit/24d6e14a12860d9c538c83027d4905c6eaa68d77), [#11153](https://github.com/heygen-com/hyperframes/pull/11153))
> …

### [v0.10.79](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.79)
<sub>2026-12-27 · yesterday</sub>

> **HyperFrames v0.10.79**
> Released on 2026-12-27.
> Exports keep sound that is embedded in the page, the US, world and Spain map blocks no longer miss their map in an export when a download fails, and quick edits to an animation in Studio no longer replace each other. Repeated `snapshot` and `check` calls are faster.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

### [v0.10.78](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.78)
<sub>2026-12-27 · 2d ago</sub>

> **HyperFrames v0.10.78**
> Released on 2026-12-27.
> Distributed renders have a new option that draws the slow parts of a film in larger tiles. Scenes with a camera zoomed into strong glows can finish in about half the time.
> **New option**
> - **Render:** `renderChunk` and `renderChunkV2` accept `largeRasterTiles: true`. A part of a chunk is then drawn in larger tiles, and so is a whole chunk when it is tried again after its capture stalled. The option is off by default, and renders on your own computer do not use it ([8e8987097b](https://github.com/heygen-com/hyperframes/commit/8e8987097b96183d5635bb5c200e2ed1b0e70a0f), [#11064](https://github.com/heygen-com/hyperframes/pull/11064)).
> **Full changelog**
> …

### [v0.10.77](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.77)
<sub>2026-12-27 · 2d ago</sub>

> **HyperFrames v0.10.77**
> Released on 2026-12-27.
> `hyperframes check` no longer stops with "Attempted to use detached Frame" on projects with many or large videos when memory is short, exports keep the mutes, volumes and fades that a script sets, and WebM sound stays in sync when a clip is cut at a keyframe. Many fixes in this release come from the community.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [fix(lint): report a seek handler that waits on a timer (#11213)](https://github.com/heygen-com/hyperframes/commit/805304e79d619f880949bf9d41e0eb5991dd93bf) | jrusso1020 |
| 2026-12-29 | [test: keep one check for each repeated playback and rendering behavio…](https://github.com/heygen-com/hyperframes/commit/abdb1bdd463b6adc50e216b523f157af82c2b7a3) | miguel-heygen |
| 2026-12-29 | [fix(core): keep styles after titles with quotes, backslashes or line …](https://github.com/heygen-com/hyperframes/commit/6999dde72142f1ff7aacc467278e11c2749abfd6) | miguel-heygen |
| 2026-12-29 | [perf(studio-server): save layer reorders without reparsing every sibl…](https://github.com/heygen-com/hyperframes/commit/2422a05c4b247b6b9ae6c17e6a32a1fd411a094a) | miguel-heygen |
| 2026-12-29 | [test: remove duplicate checks and reuse render fixtures (#11179)](https://github.com/heygen-com/hyperframes/commit/b503ec1da2a786c3a853b171f5b6b542101913e5) | miguel-heygen |
| 2026-12-29 | [chore(producer): remove unused transcripts from two examples (#11195)](https://github.com/heygen-com/hyperframes/commit/ffe5b0575bdb924da8acb0cea7967397909d2119) | miguel-heygen |
| 2026-12-29 | [test(parsers): check each animation snapshot once (#11194)](https://github.com/heygen-com/hyperframes/commit/c2eddc2deaba5d5592096d518c4ef1546d558664) | miguel-heygen |
| 2026-12-29 | [chore: release v0.10.81 (#11196)](https://github.com/heygen-com/hyperframes/commit/c2ec3b856c6d822a892b0734c713e5dbca4a4605) | miguel-heygen |
| 2026-12-28 | [fix(studio): keep newly saved assets when typing in Code (#11057)](https://github.com/heygen-com/hyperframes/commit/41622fbc241384e547c81f9386d8616115a32138) | miguel-heygen |
| 2026-12-28 | [docs(changelog): weekly digest 2026-12-21–2026-12-28 (#11192)](https://github.com/heygen-com/hyperframes/commit/f02db1338e9a4c9ead4dd6132cd2658b6555841c) | jrusso1020 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
