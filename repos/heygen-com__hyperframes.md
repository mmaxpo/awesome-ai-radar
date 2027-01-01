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
| ⭐ **Stars** | 117.9k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [261](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.85](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.85) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 600.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.85](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.85)
<sub>2026-12-31 · today</sub>

> **HyperFrames v0.10.85**
> Released on 2026-12-31.
> On Windows, preview no longer misses saves when many files change at once. Installing every skill no longer copies the docs folder.
> **Preview**
> - On Windows, preview no longer misses saves when many files change at once. Before, an open tab could keep showing the old version. ([55c9292a83](https://github.com/heygen-com/hyperframes/commit/55c9292a833dfe36bfc8c906b252c5450185b479), [#11329](https://github.com/heygen-com/hyperframes/pull/11329))
> - On Windows, preview also notices files saved, deleted or renamed while it is starting up. This gap was found by reading the code and simulating it, and was not measured on Windows. ([e988adeedc](https://github.com/heygen-com/hyperframes/commit/e988adeedce2405a4b464cc926f246ccdea631b6), [#11332](https://github.com/heygen-com/hyperframes/pull/11332))
> …

### [v0.10.84](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.84)
<sub>2026-12-31 · yesterday</sub>

> **HyperFrames v0.10.84**
> Released on 2026-12-31.
> More commands leave your source files intact. In Studio, undoing an edit leaves another writer's change in place.
> **Files**
> - Capturing a local page, transcription, background removal and media generation no longer replace the page, recording or media you give them. ([b850db437e](https://github.com/heygen-com/hyperframes/commit/b850db437ef90292cf2a84c7e74907497e09881d), [#11288](https://github.com/heygen-com/hyperframes/pull/11288))
> - Cloud render downloads, `measure frames` and `measure events` no longer replace your page, clips or source video. ([9f653559d0](https://github.com/heygen-com/hyperframes/commit/9f653559d0bc327d5f33e9bdb93ea06bb1ac2d4a), [#11289](https://github.com/heygen-com/hyperframes/pull/11289))
> …

### [v0.10.83](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.83)
<sub>2026-12-30 · yesterday</sub>

> **HyperFrames v0.10.83**
> Released on 2026-12-30.
> Renders and snapshots leave your source files intact. In Studio, clips land where you drop them on long timelines, and preview audio plays through a split without a gap.
> **Files and sharing**
> - Renders, batches and comparisons preserve source files, frames and playlists. ([43b724697a](https://github.com/heygen-com/hyperframes/commit/43b724697ae11ba6959942b23bfd9c26a68c6a22), [#11286](https://github.com/heygen-com/hyperframes/pull/11286))
> - Snapshots preserve input pages and existing contact sheets. ([a25b04ae40](https://github.com/heygen-com/hyperframes/commit/a25b04ae40d2cc28b3e47722f4d36af6390b8458), [#11265](https://github.com/heygen-com/hyperframes/pull/11265))
> …

### [v0.10.82](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.82)
<sub>2026-12-30 · 2d ago</sub>

> **HyperFrames v0.10.82**
> Released on 2026-12-29.
> Some renders on Windows no longer stop before the first frame.
> **Rendering**
> - Windows uses the system temporary folder again for render files and cached frames. Clearing that folder during a render can interrupt it. ([ec4e3d96d7](https://github.com/heygen-com/hyperframes/commit/ec4e3d96d728264019f76519f538403cb34a479e), [#11243](https://github.com/heygen-com/hyperframes/pull/11243))
> - If the browser page crashes during a render, HyperFrames retries the affected part of the video. ([9f96b4615d](https://github.com/heygen-com/hyperframes/commit/9f96b4615d1afdf2074f5b91f6d56a2f49356a90), [#10832](https://github.com/heygen-com/hyperframes/pull/10832))
> …

### [v0.10.81](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.81)
<sub>2026-12-29 · 3d ago</sub>

> **HyperFrames v0.10.81**
> Released on 2026-12-29.
> Studio keeps newly added pictures when you type in Code. PNG and HLS exports now keep files whose names fall outside the export’s naming patterns.
> **Studio**
> - If you add a picture with Code open, your next keystroke no longer removes it. Retrying a failed save keeps the picture too. ([41622fbc24](https://github.com/heygen-com/hyperframes/commit/41622fbc241384e547c81f9386d8616115a32138), [#11057](https://github.com/heygen-com/hyperframes/pull/11057))
> - When you reopen a project after an interrupted Undo, Studio keeps any newer file saved under the same name. ([11a0859323](https://github.com/heygen-com/hyperframes/commit/11a0859323e875622f03af2b214cf1be46cd0fe4), [#11156](https://github.com/heygen-com/hyperframes/pull/11156))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(cli): a render with a browser no longer waits for another Chrome …](https://github.com/heygen-com/hyperframes/commit/b458ab34d1acc6dd497383ac9dd2ccfca9172247) | miguel-heygen |
| 2027-01-01 | [fix(parsers): match quoted CSS urls that contain parentheses or the o…](https://github.com/heygen-com/hyperframes/commit/871057d253e35c28b66082717dfb49ccb37e9592) | kevin9327 |
| 2027-01-01 | [test(ci): play a new project's preview in Chrome and fail on an error…](https://github.com/heygen-com/hyperframes/commit/c0bbaa3378f49d4e98899d44aa98d01d72a2ba69) | miguel-heygen |
| 2027-01-01 | [fix(studio): the gradient strip shows its own colours to the edge (#1…](https://github.com/heygen-com/hyperframes/commit/ef0547fe2781e0638bcbc7d31df343ffc00ed5cf) | miguel-heygen |
| 2027-01-01 | [ci(skills): fail when an installable skill is over 5 MB (#11328)](https://github.com/heygen-com/hyperframes/commit/867d8934b75c9e68930372dff6af028aa9ebd692) | miguel-heygen |
| 2027-01-01 | [perf(cli): check walks one page through a still stretch before replay…](https://github.com/heygen-com/hyperframes/commit/e797a9f6846c4124bb9d648eeed5809e108f9a44) | jrusso1020 |
| 2027-01-01 | [fix(sdk): locate system Chrome for browser tests (#11333)](https://github.com/heygen-com/hyperframes/commit/fc432fcf74e412c4b86f7f32dd6f01c092f63a88) | Prakhar007Pathak |
| 2027-01-01 | [fix(lint): allow scripts to compare currentTime and muted (#11069)](https://github.com/heygen-com/hyperframes/commit/010bcf21d60a6ec30d92c62e7f8438060615e582) | lorenzespinosa |
| 2027-01-01 | [fix(producer,lint): keep a page that starts with a comment as its own…](https://github.com/heygen-com/hyperframes/commit/7bd3fdd4435d363d0abbd973fa922eca0facb134) | lorenzespinosa |
| 2027-01-01 | [fix(lint): stop reading text-transform and fill-opacity as transform …](https://github.com/heygen-com/hyperframes/commit/ad43eea6e716fac8f17712d518669482fae9eae1) | taheerahmed |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
