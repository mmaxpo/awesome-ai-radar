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
| ⭐ **Stars** | 114.7k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [290](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.78](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.78) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 591.4 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.78](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.78)
<sub>2026-12-27 · today</sub>

> **HyperFrames v0.10.78**
> Released on 2026-12-27.
> Distributed renders have a new option that draws the slow parts of a film in larger tiles. Scenes with a camera zoomed into strong glows can finish in about half the time.
> **New option**
> - **Render:** `renderChunk` and `renderChunkV2` accept `largeRasterTiles: true`. A part of a chunk is then drawn in larger tiles, and so is a whole chunk when it is tried again after its capture stalled. The option is off by default, and renders on your own computer do not use it ([8e8987097b](https://github.com/heygen-com/hyperframes/commit/8e8987097b96183d5635bb5c200e2ed1b0e70a0f), [#11064](https://github.com/heygen-com/hyperframes/pull/11064)).
> **Full changelog**
> …

### [v0.10.77](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.77)
<sub>2026-12-27 · today</sub>

> **HyperFrames v0.10.77**
> Released on 2026-12-27.
> `hyperframes check` no longer stops with "Attempted to use detached Frame" on projects with many or large videos when memory is short, exports keep the mutes, volumes and fades that a script sets, and WebM sound stays in sync when a clip is cut at a keyframe. Many fixes in this release come from the community.
> **Known issues**
> - **Render:** If a cut starts in a gap where the source file has no sound, the next sound can play early in the export. It was found in the review of [#11059](https://github.com/heygen-com/hyperframes/pull/11059).
> - **Editing:** When an image is added to a file that is open in the Code editor, typing there next can remove the image again. A fix is under review ([#11057](https://github.com/heygen-com/hyperframes/pull/11057)).
> …

### [v0.10.76](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.76)
<sub>2026-12-27 · today</sub>

> **HyperFrames v0.10.76**
> Released on 2026-12-27.
> Text you type in Studio's preview is no longer cut off when a file of the project changes outside, long exports are not stopped while they still make progress, and a video's own background color, shadow and outline are in the export. Many fixes in this release come from the community.
> **Known issue**
> - **Check:** On projects with many or large videos, `hyperframes check` can stop with "Attempted to use detached Frame", mostly when the machine is short of memory. It was reported for 0.10.61 to 0.10.75, and this release does not fix it yet. A fix is planned for the next release ([#11052](https://github.com/heygen-com/hyperframes/issues/11052)).
> **Changes you may notice**
> …

### [v0.10.75](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.75)
<sub>2026-12-26 · yesterday</sub>

> **HyperFrames v0.10.75**
> Released on 2026-12-26.
> In Studio, Play past the first clip no longer stands still for eight seconds, and a file changed from outside no longer takes the caret out of the field you type in. On Windows a render keeps its work files when another program clears the temp folder.
> **Features**
> - **Share:** A host of `@hyperframes/share` can list the files a composition needs with `compositionDependencies`, including missing ones named in HTML, CSS or static imports, and hears from `addVersion` through `onAttempt` and `onOutcome` how an upload went ([2b5799d1cf](https://github.com/heygen-com/hyperframes/commit/2b5799d1cf55653f255270aab5abd642130dda1d), [#10919](https://github.com/heygen-com/hyperframes/pull/10919)).
> **Fixes**
> …

### [v0.10.74](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.74)
<sub>2026-12-26 · yesterday</sub>

> **HyperFrames v0.10.74**
> Released on 2026-12-26.
> A move you saved for an element stays when the element animates into view. A long film is written once after its last frame, so a render on a slow disk is there sooner and stands still for less time near its end.
> **Fixes**
> - **Editing:** A saved move no longer disappears when the element enters with a GSAP `from()` tween. That holds in the preview, in Studio and in the rendered film ([f257da5a0a](https://github.com/heygen-com/hyperframes/commit/f257da5a0a1ec7eacede11673889d3bed8ecdeeb), [#10923](https://github.com/heygen-com/hyperframes/pull/10923)).
> **Performance**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(media-use): count untimed voice lines when placing music dips (#1…](https://github.com/heygen-com/hyperframes/commit/55959eea129d9506489b5c655094ccc9daf52daa) | miguel-heygen |
| 2026-12-27 | [fix(cli): keep existing pictures when making a contact sheet (#11103)](https://github.com/heygen-com/hyperframes/commit/5746b1ee366bd5f4d4452a32f911dc5ae93b39f2) | miguel-heygen |
| 2026-12-27 | [fix(studio): keep quoted ratios with a space or no label (#11104)](https://github.com/heygen-com/hyperframes/commit/a0814315dc599708c0a0120cbd73af3e512bab2a) | miguel-heygen |
| 2026-12-27 | [fix(cli): keep existing project images when importing from Figma (#11…](https://github.com/heygen-com/hyperframes/commit/3c10adcc2f8eaa3e2403d351cb2e8d8390ed8cba) | miguel-heygen |
| 2026-12-27 | [test(scripts): use path.resolve in package-subpaths alias test for Wi…](https://github.com/heygen-com/hyperframes/commit/fd13e8ede36c3569fd310c83b6282276501cd31e) | ab069 |
| 2026-12-27 | [test(parsers): let the ffBinaries tests run on Windows (#9287)](https://github.com/heygen-com/hyperframes/commit/434fcf95a1eb71dbae419a0b0f4c66d8659e811a) | mudassirboss |
| 2026-12-27 | [fix(media-use): name the voice line when word timings fail (#11100)](https://github.com/heygen-com/hyperframes/commit/c139892845fd6ed1a806e155db05a715db2b9a91) | miguel-heygen |
| 2026-12-27 | [fix(studio): return the slider to the saved value after a failed edit…](https://github.com/heygen-com/hyperframes/commit/c54166b4437dee29a9e6e793d86479d2cd646053) | miguel-heygen |
| 2026-12-27 | [fix(aws-lambda): deduplicate identical video files by sha256 during s…](https://github.com/heygen-com/hyperframes/commit/b538b719ed71c80875832bcf215b7234de10bb8d) | AksharP5 |
| 2026-12-27 | [docs(lint): joined_script_split_by_letter also covers Bengali and Dev…](https://github.com/heygen-com/hyperframes/commit/8d9041c75cb42bb27ab52a0537b119e77404ddfd) | mintlify[bot] |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
