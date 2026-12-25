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
| ⭐ **Stars** | 113.6k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [364](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.71](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.71) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 589.2 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.71](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.71)
<sub>2026-12-25 · today</sub>

> **HyperFrames v0.10.71**
> Released on 2026-12-25.
> The history keeps the last copy of every file that Undo, Redo or going back takes out of the project. A jump in a paused film lands at once when its clip is moved or trimmed while it waits. A host that runs the history itself can make a drop into the project one undo step. The check now names volume curves and audio effects the export would refuse.
> **Features**
> - **Studio server:** A host that runs the history itself can hold one gesture that saves in several parts as one whole step in the history, with `whole: true` on its claims. One undo then takes all of it, also when another program saves a file in between. The host must end the step ([c2820b949c](https://github.com/heygen-com/hyperframes/commit/c2820b949c9d7883ad145b62c7b65fdf6f715c2f), [#10810](https://github.com/heygen-com/hyperframes/pull/10810)).
> **Fixes**
> …

### [v0.10.70](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.70)
<sub>2026-12-25 · today</sub>

> **HyperFrames v0.10.70**
> Released on 2026-12-25.
> A jump shows its picture sooner in Chrome, cuts to a trimmed clip no longer stop on black, and a film no longer stands for seconds although the clip is there. In Studio, Space counts while the preview still loads. The CLI can render in the background.
> **Changes you may notice**
> - **Lint:** More than three timed elements in one file is information now, not a warning, so `lint` lists it only with `--verbose` ([581cae3582](https://github.com/heygen-com/hyperframes/commit/581cae3582d06a8559ba78f94186ae91ce84d4a6), [#10830](https://github.com/heygen-com/hyperframes/pull/10830)).
> - **Lint:** A closing tag without an opening tag is reported. It is an error when it leaves a timed element outside the composition root ([351eac1470](https://github.com/heygen-com/hyperframes/commit/351eac1470c5a959c00007dc60d99b5819380921), [#10831](https://github.com/heygen-com/hyperframes/pull/10831)).
> …

### [v0.10.69](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.69)
<sub>2026-12-24 · today</sub>

> **HyperFrames v0.10.69**
> Released on 2026-12-24.
> Cuts, jumps and deleting a clip no longer flash black or a wrong picture in the player on iPhone. A film with a silent clip renders, a WebM with Opus sound shows the right frame, and a cloud render reads a linked file again when its server fails for a moment.
> **Changes you may notice**
> - **CLI:** On a computer set to UTC, usage data now waits for `hyperframes telemetry enable`, as in Europe. Servers and containers often run in UTC. `HYPERFRAMES_TELEMETRY_REGION=other` keeps the CLI there as it was ([388f809fc5](https://github.com/heygen-com/hyperframes/commit/388f809fc52e8c99c5eb4136ef350cf19f65f2de), [#10801](https://github.com/heygen-com/hyperframes/pull/10801)).
> - **Docker:** Update the machines that render parts before those that plan. A part from an older version refuses a new plan with an HDR clip and is not tried again. Plans without HDR clips are not affected ([ecc32d7819](https://github.com/heygen-com/hyperframes/commit/ecc32d78194e8aab597ff0bf57aff3cdab361bef), [#10805](https://github.com/heygen-com/hyperframes/pull/10805)).
> …

### [v0.10.68](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.68)
<sub>2026-12-24 · yesterday</sub>

> **HyperFrames v0.10.68**
> Released on 2026-12-24.
> `check`, `snapshot` and `render` answer quickly in a folder full of large videos, and on Windows they start far fewer helper processes. Play starts sooner in the middle of a film, and `publish` also leaves the location out of the film inside a motion photo.
> **Changes you may notice**
> - **Docker:** Let running distributed renders finish before you switch images. A chunk refuses a plan made with another FFmpeg version and is not tried again ([2e4f61fad1](https://github.com/heygen-com/hyperframes/commit/2e4f61fad1d6810fa77e59689dbef2b0b26ab292), [#10783](https://github.com/heygen-com/hyperframes/pull/10783)).
> - **Render:** In distributed renders, a video that is linked by URL under an `img` that loads lazily and never comes into view now stops the render. Before, it passed ([e413783b3d](https://github.com/heygen-com/hyperframes/commit/e413783b3de250806ea56a58fdee6ddd641b19f6), [#10786](https://github.com/heygen-com/hyperframes/pull/10786)).
> …

### [v0.10.67](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.67)
<sub>2026-12-23 · yesterday</sub>

> **HyperFrames v0.10.67**
> Released on 2026-12-23.
> Typing in a text on the picture no longer costs the words around it their design, and the design panel no longer deletes them from the file. A title that enters twice stands in the right place however many workers render the film, and `publish` leaves the location out of your photos and videos.
> **Changes you may notice**
> - **Render:** A film whose title or other element enters twice on the same property can look different from an earlier export: the element now stands in its right place in every frame ([8fd5917f4f](https://github.com/heygen-com/hyperframes/commit/8fd5917f4f3712fd6d1ff44cf89decf8426f0974), [#10770](https://github.com/heygen-com/hyperframes/pull/10770)).
> - **Render:** Files from `--crf 0` with `--gpu` get much larger on NVIDIA, Intel and Linux (VAAPI), as their quality is now the highest ([1fded828f0](https://github.com/heygen-com/hyperframes/commit/1fded828f0513447392f8eb5e12d3817a74c58bf), [#10765](https://github.com/heygen-com/hyperframes/pull/10765)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [ci(publish): a release upload that hangs or breaks off is tried again…](https://github.com/heygen-com/hyperframes/commit/b3bc6ecdf96412a23ed1e7cb600ebc7950b93649) | miguel-heygen |
| 2026-12-25 | [ci(windows): a job list GitHub does not give for a moment no longer f…](https://github.com/heygen-com/hyperframes/commit/b6aca40673a63809ba77131e3961fe4862550f14) | miguel-heygen |
| 2026-12-25 | [test(cli): the drawn-element comparison is two tests, so a slow machi…](https://github.com/heygen-com/hyperframes/commit/9fc783518e8f5b8b653e489f7215480ab8f338fc) | miguel-heygen |
| 2026-12-25 | [fix(core): a film ends on its last picture, not on the one after the …](https://github.com/heygen-com/hyperframes/commit/8ea00b41e9684ffd116bf431a5ac1b9de3bc2fd6) | miguel-heygen |
| 2026-12-25 | [fix(cli): on Windows a command's last usage events are sent by the ne…](https://github.com/heygen-com/hyperframes/commit/9b27b79e5d524de3dfdb70fe03622945300f01f5) | miguel-heygen |
| 2026-12-25 | [test(cli): the lifecycle tests pass in any order (#10896)](https://github.com/heygen-com/hyperframes/commit/6e59bbfd9c4456038a12dcf98121b5e4a9d7835b) | miguel-heygen |
| 2026-12-25 | [docs: the 0.10.71 notes name every file the history keeps (#10895)](https://github.com/heygen-com/hyperframes/commit/7c09b18988346d5a7d28bf47c5b6b4b5bfd6149a) | miguel-heygen |
| 2026-12-25 | [fix(core): on iPhone a cut clip starts at its cut also when the page …](https://github.com/heygen-com/hyperframes/commit/1f987d053b4b4367a594b40a049d613e8ffe0d64) | miguel-heygen |
| 2026-12-25 | [fix(studio): a preview reload always ends, also when the page starts …](https://github.com/heygen-com/hyperframes/commit/c8f5d5fd0ff649393c85dc96c7ca01f1a1b0c4ea) | miguel-heygen |
| 2026-12-25 | [docs(skills): add an optional softer hard cut for footage (#10890)](https://github.com/heygen-com/hyperframes/commit/1f87be1a38011fd722efe129112037f3acf52352) | vanceingalls |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
