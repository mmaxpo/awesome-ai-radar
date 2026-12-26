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
| ⭐ **Stars** | 114.1k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [381](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.74](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.74) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 589.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.74](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.74)
<sub>2026-12-26 · today</sub>

> **HyperFrames v0.10.74**
> Released on 2026-12-26.
> A move you saved for an element stays when the element animates into view. A long film is written once after its last frame, so a render on a slow disk is there sooner and stands still for less time near its end.
> **Fixes**
> - **Editing:** A saved move no longer disappears when the element enters with a GSAP `from()` tween. That holds in the preview, in Studio and in the rendered film ([f257da5a0a](https://github.com/heygen-com/hyperframes/commit/f257da5a0a1ec7eacede11673889d3bed8ecdeeb), [#10923](https://github.com/heygen-com/hyperframes/pull/10923)).
> **Performance**
> …

### [v0.10.73](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.73)
<sub>2026-12-26 · today</sub>

> **HyperFrames v0.10.73**
> Released on 2026-12-26.
> A split clip keeps a CSS animation that is set by a rule on its id. Editing a page that leaves out its `<head>` or `<body>` no longer writes empty tags into the film. In Studio an edit shows sooner in most cases while the film plays, and a dropped clip stays where you dropped it. In Safari a film whose fonts are there no longer waits for its videos before it shows, except with Google Fonts. An undo cut off by a crash no longer loses a clip. On Windows a finished film with a new name is kept when the last rename is refused.
> **Features**
> - **Studio server:** A host app can ask it to let go of one project's files before it moves or deletes the folder: `releaseProjectFiles`, from `@hyperframes/studio-server/proxy-transcoder` ([7d703f8b39](https://github.com/heygen-com/hyperframes/commit/7d703f8b39165f4be1f81213583ad2a3fdc32dfd), [#10433](https://github.com/heygen-com/hyperframes/pull/10433)).
> - **Producer:** `compileProject` compiles a project without capturing it, for hosts that read its HTML, media and geometry ([15e7560191](https://github.com/heygen-com/hyperframes/commit/15e7560191f77954e6200b73623c5625277255e5), [#10524](https://github.com/heygen-com/hyperframes/pull/10524)).
> …

### [v0.10.72](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.72)
<sub>2026-12-25 · today</sub>

> **HyperFrames v0.10.72**
> Released on 2026-12-25.
> An HDR clip labelled `bt2020c` no longer fails the whole export. In Safari a clip's picture no longer falls back to its start while the film plays. A film that ends with a clip cut out of a longer video rests on that clip's last picture. In a paused film Studio shows an edit at once also when it moved the playhead, and a preview reload always ends. On Windows a command's last usage events are usually sent by the next command.
> **Fixes**
> - **Render:** A film with an HDR clip labelled `bt2020c` (constant luminance) renders; before, the whole render failed. The clip is read as `bt2020nc`. That is exactly right when only the label is wrong. A clip that really is constant luminance comes out much too red, so the render gives the warning `hdr_colour_label_guessed`. Known gaps: a render split over several machines writes it only to its log, and a clip whose label changes to `bt2020c` partway still fails ([a89c127c7e](https://github.com/heygen-com/hyperframes/commit/a89c127c7eb0e144ebbe8a3d8787fa3c1f666d1b), [#10891](https://github.com/heygen-com/hyperframes/pull/10891)).
> - **Player:** In Safari a clip no longer shows its first picture again in the middle of playback. Measured on a Mac and in an iPhone simulator, not on a real iPhone ([57775cb918](https://github.com/heygen-com/hyperframes/commit/57775cb9184c280d9e5f18ea458e0f01975a751b), [#10899](https://github.com/heygen-com/hyperframes/pull/10899)).
> …

### [v0.10.71](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.71)
<sub>2026-12-25 · yesterday</sub>

> **HyperFrames v0.10.71**
> Released on 2026-12-25.
> The history keeps the last copy of every file that Undo, Redo or going back takes out of the project. A jump in a paused film lands at once when its clip is moved or trimmed while it waits. A host that runs the history itself can make a drop into the project one undo step. The check now names volume curves and audio effects the export would refuse.
> **Features**
> - **Studio server:** A host that runs the history itself can hold one gesture that saves in several parts as one whole step in the history, with `whole: true` on its claims. One undo then takes all of it, also when another program saves a file in between. The host must end the step ([c2820b949c](https://github.com/heygen-com/hyperframes/commit/c2820b949c9d7883ad145b62c7b65fdf6f715c2f), [#10810](https://github.com/heygen-com/hyperframes/pull/10810)).
> **Fixes**
> …

### [v0.10.70](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.70)
<sub>2026-12-25 · yesterday</sub>

> **HyperFrames v0.10.70**
> Released on 2026-12-25.
> A jump shows its picture sooner in Chrome, cuts to a trimmed clip no longer stop on black, and a film no longer stands for seconds although the clip is there. In Studio, Space counts while the preview still loads. The CLI can render in the background.
> **Changes you may notice**
> - **Lint:** More than three timed elements in one file is information now, not a warning, so `lint` lists it only with `--verbose` ([581cae3582](https://github.com/heygen-com/hyperframes/commit/581cae3582d06a8559ba78f94186ae91ce84d4a6), [#10830](https://github.com/heygen-com/hyperframes/pull/10830)).
> - **Lint:** A closing tag without an opening tag is reported. It is an error when it leaves a timed element outside the composition root ([351eac1470](https://github.com/heygen-com/hyperframes/commit/351eac1470c5a959c00007dc60d99b5819380921), [#10831](https://github.com/heygen-com/hyperframes/pull/10831)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [chore: release v0.10.75 (#10976)](https://github.com/heygen-com/hyperframes/commit/66d3055dbf854e28baa6567b6c9781dfc1a25957) | miguel-heygen |
| 2026-12-26 | [fix(studio-server): a drop stays one undo step while another page sav…](https://github.com/heygen-com/hyperframes/commit/a407c084a6075ca87f1cbca4b59f9b30b5b8f303) | miguel-heygen |
| 2026-12-26 | [fix(engine): keep late audio in sync when mixing transport streams (#…](https://github.com/heygen-com/hyperframes/commit/be9cd8bdd2ec3dde107f2512179af15ed0226b72) | miguel-heygen |
| 2026-12-26 | [test(player): the scrub speed check no longer fails by chance on slow…](https://github.com/heygen-com/hyperframes/commit/7b3522df643f9bb76f272895e946809a20f523e6) | miguel-heygen |
| 2026-12-26 | [fix(studio): pressing Play past the first clip no longer waits eight …](https://github.com/heygen-com/hyperframes/commit/9ca2be640a3e681be8b434a54a8c74c6d95e60f4) | miguel-heygen |
| 2026-12-26 | [fix(studio): show edits sooner when several video frames load slowly …](https://github.com/heygen-com/hyperframes/commit/57355bc6c9d268e9685c45ab5f6829d1c51eb2aa) | miguel-heygen |
| 2026-12-26 | [fix(core): wait for slow video seeks before taking check pictures (#1…](https://github.com/heygen-com/hyperframes/commit/8c47122434be26cf8791784df21ea5df50d5cfa9) | miguel-heygen |
| 2026-12-26 | [fix(studio): a file changed from outside no longer takes the caret fr…](https://github.com/heygen-com/hyperframes/commit/7a85afb234bd534f1ecaa152014390feab81278f) | miguel-heygen |
| 2026-12-26 | [fix(producer): a Windows render keeps its work files when the temp fo…](https://github.com/heygen-com/hyperframes/commit/0b5788b77b0d3e3b65960ef3c16f3012ed9b89df) | miguel-heygen |
| 2026-12-26 | [fix(cli): flag empty audio tracks without dropping sound that starts …](https://github.com/heygen-com/hyperframes/commit/bef78779a8007a5b77ef89f8686b2cc2897f593e) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
