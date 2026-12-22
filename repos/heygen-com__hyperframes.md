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
| ⭐ **Stars** | 111.9k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [312](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.61](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.61) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 582.5 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.61](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.61)
<sub>2026-12-22 · today</sub>

> **HyperFrames v0.10.61**
> Released on 2026-12-22.
> Exports accept more screen recordings whose last picture stays on screen, and `render`, `check` and `snapshot` start sooner in projects with large footage. Splitting a clip keeps its fades, speed ramp and volume, and HDR exports play sped-up clips at the right speed.
> **Changes you may notice**
> - **SDK:** `addElement` refuses HTML whose root cannot be edited, such as `<style>`, `<link>` or `<template>`, and a `<script>` inside a `<template>` ([5a3cd6541a](https://github.com/heygen-com/hyperframes/commit/5a3cd6541ad755eda770f46209687e4c4edde603), [#10610](https://github.com/heygen-com/hyperframes/pull/10610)).
> - **CLI:** `check` can take longer when it suspects a picture that stands still, and can report `hold_unverified` as information ([29ba3cc4a3](https://github.com/heygen-com/hyperframes/commit/29ba3cc4a3921cc6ede702d7eacaf81a1a64eaaa), [#10592](https://github.com/heygen-com/hyperframes/pull/10592)).
> …

### [v0.10.60](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.60)
<sub>2026-12-22 · today</sub>

> **HyperFrames v0.10.60**
> Released on 2026-12-22.
> Space plays and pauses again after you click a clip in the Studio timeline, and trim, split and drag keep working. Distributed renders no longer copy large footage, so they need far less disk space. Checks finish faster on cards with many short lines, and review videos and cloud render ZIPs can be up to 3 GiB.
> **Changes you may notice**
> - **Studio:** `useClipboard` no longer takes `waitForPendingDomEditSaves`: remove it when you upgrade. Copy and paste now wait on their own for saves Studio knows about, so an app with its own save queue must wait for that queue before it calls them ([9f07a2765a](https://github.com/heygen-com/hyperframes/commit/9f07a2765a7494b777b8d511827e158edbd3394b), [#10618](https://github.com/heygen-com/hyperframes/pull/10618)).
> - **Producer:** A saved v2 plan on the same disk now shares its project's video, audio and image files. If you edit one in place, the plan no longer renders, so plan again. An edit during a render fails it with `SOURCE_FILE_CHANGED`. To change a clip and keep the plan, write a new file and rename it over the old one ([368cc09054](https://github.com/heygen-com/hyperframes/commit/368cc09054650d2027cf3bfdf539c83ce23a1fa2), [#10624](https://github.com/heygen-com/hyperframes/pull/10624)).
> …

### [v0.10.59](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.59)
<sub>2026-12-21 · today</sub>

> **HyperFrames v0.10.59**
> Released on 2026-12-21.
> Local previews now require a Studio link to start a session, and links match the preview server address. Lint runs faster on long timelines, and HDR renders use less memory for 16-bit RGB images.
> **Changes you may notice**
> - **CLI:** Local previews now require a Studio link to start a session. Unauthenticated requests return HTTP 401. Link codes expire after an hour. After a restart, get a fresh link with `hyperframes preview --status --json` ([690fe87d7e](https://github.com/heygen-com/hyperframes/commit/690fe87d7ec3e0944914eba558af1d8394d5d2d4), [#10368](https://github.com/heygen-com/hyperframes/pull/10368)).
> **Features**
> …

### [v0.10.58](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.58)
<sub>2026-12-20 · yesterday</sub>

> **HyperFrames v0.10.58**
> Released on 2026-12-20.
> Use `--background-output plate.png` when removing a still image’s background to save the cutout and background separately. The background has a transparent hole where the subject was so you can layer text behind the subject.
> **Fixes**
> - **CLI:** Export a PNG background plate alongside a still cutout ([a784bad052](https://github.com/heygen-com/hyperframes/commit/a784bad052dde4912725867c09f490ff6160881c), [#10560](https://github.com/heygen-com/hyperframes/pull/10560)).
> - **CLI:** Keep VTT cues separate across padded blank lines ([d80272f2a8](https://github.com/heygen-com/hyperframes/commit/d80272f2a8d8053245dc0f438dc50d1488ac0523), [#10559](https://github.com/heygen-com/hyperframes/pull/10559)).
> …

### [v0.10.57](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.57)
<sub>2026-12-20 · yesterday</sub>

> **HyperFrames v0.10.57**
> Released on 2026-12-20.
> On iOS, jumping to the end of a paused clip could leave the screen black. The player now restarts loading if the first frame stalls.
> **Fixes**
> - **Core:** Resume loading on iOS if a paused video has loaded only its metadata when you seek ([9efb869036](https://github.com/heygen-com/hyperframes/commit/9efb86903641a8e0c18a3874bdf3659e1bf30106), [#10544](https://github.com/heygen-com/hyperframes/pull/10544)).
> - **CLI:** Show large sizes in GB. Use MB when rounding would make an oversized upload look the same size as the limit ([a06b2f699b](https://github.com/heygen-com/hyperframes/commit/a06b2f699b83fe53d987c3158f31c94f91ee1a5c), [#10543](https://github.com/heygen-com/hyperframes/pull/10543)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [fix(cli): a drawing with tags in its title no longer ends a website c…](https://github.com/heygen-com/hyperframes/commit/a7735dba5dfd6a8a2a87d4bd3fcae2b26f3dca49) | miguel-heygen |
| 2026-12-22 | [fix(core): keep simultaneous starts in order on forward nested cuts (…](https://github.com/heygen-com/hyperframes/commit/9bacd2b814c74b69f9579ab034af095b6d3a1d88) | xuanruli |
| 2026-12-22 | [fix(cli): snapshot says why a video frame could not be drawn, and no …](https://github.com/heygen-com/hyperframes/commit/2bffc7c9138ccdce94da086310e04de72d84db48) | miguel-heygen |
| 2026-12-22 | [fix(studio): hold a canvas press from the "Add keyframe" click (#10665)](https://github.com/heygen-com/hyperframes/commit/e94b4f7bbd48b71e6244873dbbb87f9002d7712d) | jrusso1020 |
| 2026-12-22 | [test(studio): score a drag frame against the pointer step before it (…](https://github.com/heygen-com/hyperframes/commit/d617022aa4369d274f5d51f855db69e12d93ee39) | jrusso1020 |
| 2026-12-22 | [fix(cli): a render that runs out of memory says what to do about it, …](https://github.com/heygen-com/hyperframes/commit/da9d680ae5b32a02faba80d8cc5504b0cb39ec10) | miguel-heygen |
| 2026-12-22 | [fix(core): publish timeline edits without waiting for off-screen vide…](https://github.com/heygen-com/hyperframes/commit/d5ae16dcc8f18e45594d0face4a82ac0d1d40e42) | xuanruli |
| 2026-12-22 | [fix(engine): keep intentional hides out of capture reports (#10659)](https://github.com/heygen-com/hyperframes/commit/93f24b7977d05eee5afaf8f4d464290beb78628a) | xuanruli |
| 2026-12-22 | [fix(core): respect simultaneous fromTo starts on the rewind frame (#1…](https://github.com/heygen-com/hyperframes/commit/644bee76701bbcc1dd6c8533155f41c17ac9171e) | xuanruli |
| 2026-12-22 | [chore: release v0.10.61 (#10651)](https://github.com/heygen-com/hyperframes/commit/aca7fd5b48a679db321d52a27e2a72d231efea8e) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
