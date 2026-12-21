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
| ⭐ **Stars** | 111.4k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [303](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.58](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.58) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 580.2 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.58](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.58)
<sub>2026-12-20 · today</sub>

> **HyperFrames v0.10.58**
> Released on 2026-12-20.
> Use `--background-output plate.png` when removing a still image’s background to save the cutout and background separately. The background has a transparent hole where the subject was so you can layer text behind the subject.
> **Fixes**
> - **CLI:** Export a PNG background plate alongside a still cutout ([a784bad052](https://github.com/heygen-com/hyperframes/commit/a784bad052dde4912725867c09f490ff6160881c), [#10560](https://github.com/heygen-com/hyperframes/pull/10560)).
> - **CLI:** Keep VTT cues separate across padded blank lines ([d80272f2a8](https://github.com/heygen-com/hyperframes/commit/d80272f2a8d8053245dc0f438dc50d1488ac0523), [#10559](https://github.com/heygen-com/hyperframes/pull/10559)).
> …

### [v0.10.57](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.57)
<sub>2026-12-20 · today</sub>

> **HyperFrames v0.10.57**
> Released on 2026-12-20.
> On iOS, jumping to the end of a paused clip could leave the screen black. The player now restarts loading if the first frame stalls.
> **Fixes**
> - **Core:** Resume loading on iOS if a paused video has loaded only its metadata when you seek ([9efb869036](https://github.com/heygen-com/hyperframes/commit/9efb86903641a8e0c18a3874bdf3659e1bf30106), [#10544](https://github.com/heygen-com/hyperframes/pull/10544)).
> - **CLI:** Show large sizes in GB. Use MB when rounding would make an oversized upload look the same size as the limit ([a06b2f699b](https://github.com/heygen-com/hyperframes/commit/a06b2f699b83fe53d987c3158f31c94f91ee1a5c), [#10543](https://github.com/heygen-com/hyperframes/pull/10543)).
> …

### [v0.10.56](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.56)
<sub>2026-12-20 · yesterday</sub>

> **HyperFrames v0.10.56**
> Released on 2026-12-20.
> On iOS, the picture stays visible as you step through a paused clip and when playback ends.
> **Fixes**
> - **Core:** Keep the current frame visible on iOS until the next or previous frame is ready ([14c2fe8afd](https://github.com/heygen-com/hyperframes/commit/14c2fe8afdcccb983931e715e537f392cc127f9b), [#10535](https://github.com/heygen-com/hyperframes/pull/10535)).
> - **Studio Server:** Record external edits in project history after you replace a project folder and when you run Studio with Vite ([0d3311732f](https://github.com/heygen-com/hyperframes/commit/0d3311732fed7533ec5594e64daf9b20efc52fae), [#10537](https://github.com/heygen-com/hyperframes/pull/10537)).
> …

### [v0.10.55](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.55)
<sub>2026-12-20 · yesterday</sub>

> **HyperFrames v0.10.55**
> Released on 2026-12-20.
> On iOS, paused videos could go blank after you scrubbed or switched apps. The player now keeps a copy of the paused frame behind the video.
> **Fixes**
> - On iOS, the player keeps a paused video frame visible when WebKit stops drawing it after a seek or an app switch ([7733ec53f0](https://github.com/heygen-com/hyperframes/commit/7733ec53f0abf7130a5a2bcdf7fcb3fe07b6a462)).
> - Auto groups preset captions into one clip on the timeline ([056901199b](https://github.com/heygen-com/hyperframes/commit/056901199b77ad99387606b2bc94cd01ca0941c8)).
> …

### [v0.10.54](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.54)
<sub>2026-12-20 · yesterday</sub>

> **HyperFrames v0.10.54**
> Released on 2026-12-19.
> Repeated snapshots start faster, and the player keeps the picture visible when you seek back to a clip. This release includes the changes from v0.10.53, which did not reach npm.
> **Features**
> - The producer reports when a rendered video is one frame short ([59f0388f57](https://github.com/heygen-com/hyperframes/commit/59f0388f573eba910c8e624174395651c2cc64b7)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(skills): keep the launcher rules reference inside each skill fold…](https://github.com/heygen-com/hyperframes/commit/78a0dea70297f70025aa852c665f801e70549bf3) | ukimsanov |
| 2026-12-21 | [feat(share): optional host hook to extend a fresh export body (#10590)](https://github.com/heygen-com/hyperframes/commit/59f8b5040bc9b0ebcd7a24cd7b6f853b33d9ec6b) | terencecho |
| 2026-12-21 | [docs: stop blocking /_next/ in robots.txt (#10555)](https://github.com/heygen-com/hyperframes/commit/b9c201737a7bb17cbef37eb00f79937ab266fee3) | ukimsanov |
| 2026-12-21 | [fix(studio): follow-ups to pending edit ids (#10589)](https://github.com/heygen-com/hyperframes/commit/e7cc030091f15c9faabcf5372e2495af0ee665bc) | xuanruli |
| 2026-12-21 | [fix(studio): load timeline clips in browsers without URL.canParse (#1…](https://github.com/heygen-com/hyperframes/commit/8fc8907f6b62c041173272555c8cafc97810bebd) | xuanruli |
| 2026-12-21 | [feat(cli): another app can ask a preview to undo exactly one named st…](https://github.com/heygen-com/hyperframes/commit/148faad757026b1a9cd9308c43c0d9bd1d762058) | xuanruli |
| 2026-12-21 | [feat(studio): give each pending edit an id and send it with its histo…](https://github.com/heygen-com/hyperframes/commit/0ca08e124e088b3bd7ef69c1b1717d630ba8c6de) | xuanruli |
| 2026-12-21 | [test(cli): cover the history hand-over's holder checks, and rewrite t…](https://github.com/heygen-com/hyperframes/commit/599116e8bfd9e3956de9daff364ff1819b3ebb9d) | xuanruli |
| 2026-12-21 | [feat(share): path policy v14, the render receipt travels (#10580)](https://github.com/heygen-com/hyperframes/commit/0230f1d2ffffdbd2444eb73cad2e8aec22df3031) | terencecho |
| 2026-12-21 | [perf(engine): avoid a second full-frame buffer for 16-bit RGB PNGs (#…](https://github.com/heygen-com/hyperframes/commit/d60ce3794926a53bbc874e65ba7a9d714e182d22) | AksharP5 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
