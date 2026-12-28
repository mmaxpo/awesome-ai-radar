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
| ⭐ **Stars** | 115.4k |
| 🍴 **Forks** | 11.1k |
| 🐞 **Open issues + PRs** | [303](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.80](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.80) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 592.1 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.80](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.80)
<sub>2026-12-28 · today</sub>

> **HyperFrames v0.10.80**
> Released on 2026-12-28.
> Two renders started in the same second now get separate default filenames. Studio and the CLI also preserve edits made while a save or media check is in progress.
> **Breaking change for scripts**
> - Default render filenames now include a random suffix after the timestamp so simultaneous renders get separate files. If your script predicts the filename, pass `--output renders/final.mp4` instead. Give concurrent runs distinct paths. For a single background render, read `outputPath` from `--background --json`. ([d92ee43a66](https://github.com/heygen-com/hyperframes/commit/d92ee43a660fdd573ab11afe79436adedaadf991), [#11159](https://github.com/heygen-com/hyperframes/pull/11159))
> - `hyperframes diff` now writes each moment's cell, original and yours pictures to `worst-cells/` in the `--out` folder. The sheet stays at `worst.jpg`, and a run with no worst moments removes it. Read the paths from `worst[].cell.picture` and `sheet` in the `--json` result. Pictures left at the top level by earlier versions are not removed or updated. ([24d6e14a12](https://github.com/heygen-com/hyperframes/commit/24d6e14a12860d9c538c83027d4905c6eaa68d77), [#11153](https://github.com/heygen-com/hyperframes/pull/11153))
> …

### [v0.10.79](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.79)
<sub>2026-12-27 · today</sub>

> **HyperFrames v0.10.79**
> Released on 2026-12-27.
> Exports keep sound that is embedded in the page, the US, world and Spain map blocks no longer miss their map in an export when a download fails, and quick edits to an animation in Studio no longer replace each other. Repeated `snapshot` and `check` calls are faster.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

### [v0.10.78](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.78)
<sub>2026-12-27 · yesterday</sub>

> **HyperFrames v0.10.78**
> Released on 2026-12-27.
> Distributed renders have a new option that draws the slow parts of a film in larger tiles. Scenes with a camera zoomed into strong glows can finish in about half the time.
> **New option**
> - **Render:** `renderChunk` and `renderChunkV2` accept `largeRasterTiles: true`. A part of a chunk is then drawn in larger tiles, and so is a whole chunk when it is tried again after its capture stalled. The option is off by default, and renders on your own computer do not use it ([8e8987097b](https://github.com/heygen-com/hyperframes/commit/8e8987097b96183d5635bb5c200e2ed1b0e70a0f), [#11064](https://github.com/heygen-com/hyperframes/pull/11064)).
> **Full changelog**
> …

### [v0.10.77](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.77)
<sub>2026-12-27 · yesterday</sub>

> **HyperFrames v0.10.77**
> Released on 2026-12-27.
> `hyperframes check` no longer stops with "Attempted to use detached Frame" on projects with many or large videos when memory is short, exports keep the mutes, volumes and fades that a script sets, and WebM sound stays in sync when a clip is cut at a keyframe. Many fixes in this release come from the community.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

### [v0.10.76](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.76)
<sub>2026-12-27 · yesterday</sub>

> **HyperFrames v0.10.76**
> Released on 2026-12-27.
> Text you type in Studio's preview is no longer cut off when a file of the project changes outside, long exports are not stopped while they still make progress, and a video's own background color, shadow and outline are in the export. Many fixes in this release come from the community.
> **Known issue**
> - **Check:** On projects with many or large videos, `hyperframes check` can stop with "Attempted to use detached Frame", mostly when the machine is short of memory. It was reported for 0.10.61 to 0.10.75, and this release does not fix it yet. A fix is planned for the next release ([#11052](https://github.com/heygen-com/hyperframes/issues/11052)).
> **Changes you may notice**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [fix(fonts): reject error pages before embedding downloaded fonts (#11…](https://github.com/heygen-com/hyperframes/commit/15f14933108dae49dc7bb3985a9189cd938aee26) | miguel-heygen |
| 2026-12-28 | [fix(ci): fail the flake check when Vitest cannot list changed tests (…](https://github.com/heygen-com/hyperframes/commit/9dffd39ebec373fdae072a4d35d2d2e0f387ead7) | miguel-heygen |
| 2026-12-28 | [test(studio-server): keep Undo for edits that leave file times unchan…](https://github.com/heygen-com/hyperframes/commit/bc34fac80cbb10a0ba00eadd008220af6259781e) | miguel-heygen |
| 2026-12-28 | [test(parsers): check all 213 registry blocks for missing content (#11…](https://github.com/heygen-com/hyperframes/commit/b5a0958a6f5a6fff0594f58a119b04ed3ff1d0e2) | miguel-heygen |
| 2026-12-28 | [test(cli): keep capture, share and render tests independent of run or…](https://github.com/heygen-com/hyperframes/commit/9dad161125faf32e480022137375187ed2bfad42) | miguel-heygen |
| 2026-12-28 | [test(cli): shorten the drawn label clip on slow Windows runners (#11115)](https://github.com/heygen-com/hyperframes/commit/408b524f927909a41027c9098afecc178d7b081d) | miguel-heygen |
| 2026-12-28 | [perf(lint): check large pages faster by sharing the parsed root (#11177)](https://github.com/heygen-com/hyperframes/commit/ece19e31e454f217e14bdaf92db9787de39317f3) | miguel-heygen |
| 2026-12-28 | [fix(cli): keep loaded styles in saved pages when a stylesheet downloa…](https://github.com/heygen-com/hyperframes/commit/152b2a024385f3eef92753f09e2b398dd3bb9ce8) | miguel-heygen |
| 2026-12-28 | [fix(media-use): keep generated files and show their path when import …](https://github.com/heygen-com/hyperframes/commit/a8be74670aaf56964653259d788e91106fa58f8a) | miguel-heygen |
| 2026-12-28 | [fix(studio): keep volume points when stretching a full lane (#11180)](https://github.com/heygen-com/hyperframes/commit/04ca710dd333e2767d151a506c5d306e30af835e) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
