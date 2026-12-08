# heygen-com/hyperframes

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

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
| ⭐ **Stars** | 97.4k |
| 🍴 **Forks** | 9.3k |
| 🐞 **Open issues + PRs** | [269](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.23](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.23) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 561.4 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.23](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.23)
<sub>2026-12-08 · today</sub>

> **HyperFrames v0.10.23**
> Released on 2026-12-08.
> `hyperframes auto` refuses more edits that would add something to load or run, and Studio's audio tools read only the open project's files. Shader transitions render faster and keep their transparency.
> **Features**
> - **Core:** Preview counts blank, silent and stuck playback, drift, media errors and late copies ([df14ef905f](https://github.com/heygen-com/hyperframes/commit/df14ef905fb6d2d28290c4ee2ac449a21c68bd19), [#9648](https://github.com/heygen-com/hyperframes/pull/9648)).
> **Fixes**
> …

### [v0.10.22](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.22)
<sub>2026-12-08 · today</sub>

> **HyperFrames v0.10.22**
> Released on 2026-12-08.
> Chunked renders blend shader transitions as single-pass renders do, and a render reads a timeline's labels, vars and data as preview does. Studio says why a failed timeline edit failed, and preview no longer samples every clip's volume when one tween writes it.
> **Fixes**
> - **Producer:** A chunked render blends shader transitions as a single-pass render does ([3bf33d1a00](https://github.com/heygen-com/hyperframes/commit/3bf33d1a00fc930ce8a8079c1b6603c4bb67838a), [#9628](https://github.com/heygen-com/hyperframes/pull/9628)).
> - **Studio:** A failed timeline move, trim or delete tells the host why ([2cdcab67a7](https://github.com/heygen-com/hyperframes/commit/2cdcab67a72befc063e7e274b904d9e984851ded), [#9635](https://github.com/heygen-com/hyperframes/pull/9635)).
> …

### [v0.10.21](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.21)
<sub>2026-12-07 · today</sub>

> **HyperFrames v0.10.21**
> Released on 2026-12-07.
> Distributed renders whose chunks pass 2 GiB, such as long transparent .mov exports, no longer fail. Audio volume sampling is faster for many clips and no longer fails when a clip goes above full volume, and Studio's split keeps the right half whole.
> **Features**
> - **Core:** Studio's cut, its split route, the freeze frame and the CLI share one split, and the right half keeps new ids and its styles whole ([04bd7ff099](https://github.com/heygen-com/hyperframes/commit/04bd7ff0990478efb88ecb56d509f53c23a378a4), [#9584](https://github.com/heygen-com/hyperframes/pull/9584)).
> **Fixes**
> …

### [v0.10.20](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.20)
<sub>2026-12-07 · yesterday</sub>

> **HyperFrames v0.10.20**
> Released on 2026-12-07.
> A disabled aurora pill now holds still and shows no hover, so a button that can't be pressed doesn't invite a click.
> **Fixes**
> - **Studio:** A disabled aurora pill holds still and shows no hover ([98ef190ac7](https://github.com/heygen-com/hyperframes/commit/98ef190ac7d1598af29afa31aabb733274f6fc4c), [#9593](https://github.com/heygen-com/hyperframes/pull/9593)).
> **Full changelog**
> …

### [v0.10.19](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.19)
<sub>2026-12-07 · yesterday</sub>

> **HyperFrames v0.10.19**
> Released on 2026-12-07.
> Apps can now give their own buttons Studio's glowing aurora pill with the new `AuroraPill` export. Sealed previews load sooner and show a picked element's box sooner, and a transition label marks the right clips when sub-compositions reuse an id. Scripts with many timelines and large components no longer stall the CLI.
> **Features**
> - **Studio:** The glowing aurora pill is a reusable `AuroraPill` button exported from `@hyperframes/studio/ui`, so an app can give its own buttons that look ([7e7798f507](https://github.com/heygen-com/hyperframes/commit/7e7798f5079c9dc31210554eaf9605dfad7e163f), [#9590](https://github.com/heygen-com/hyperframes/pull/9590)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(cli): auto's cut-outs line up with the footage frame for frame (#…](https://github.com/heygen-com/hyperframes/commit/ca7744fd14c3d2ac246f9ddfa6e3e2c6af0df9ef) | WaterrrForever |
| 2026-12-08 | [fix(producer): reuse a stored object only when S3's own checksum is i…](https://github.com/heygen-com/hyperframes/commit/2da7ec8861266a9007a1616c3d5342c2a9bd3c49) | miguel-heygen |
| 2026-12-08 | [fix(engine): a page load that times out names the requests it waited …](https://github.com/heygen-com/hyperframes/commit/c66c3e82474065a4c150fa12be00712320cbc9d3) | miguel-heygen |
| 2026-12-08 | [fix(distributed): the Lambda and Cloud Run adapters carry each chunk'…](https://github.com/heygen-com/hyperframes/commit/06ddfa1432984cdbea29dd24d0b8bc5f6887088a) | miguel-heygen |
| 2026-12-08 | [fix(distributed): each chunk reports the mode its browsers launched i…](https://github.com/heygen-com/hyperframes/commit/c340be0ef605c5a8728f536a015609d98f4b09bb) | miguel-heygen |
| 2026-12-08 | [perf(studio): an <audio> on a video file plays its sound-only copy, n…](https://github.com/heygen-com/hyperframes/commit/679fd0de9d41ae8d9d5def1753b4a635d54912c5) | miguel-heygen |
| 2026-12-08 | [fix(ci): the flake gate finishes within its job when a PR touches slo…](https://github.com/heygen-com/hyperframes/commit/96ba6924347b0d8c6505f109ee94a1bcbe97d5eb) | miguel-heygen |
| 2026-12-08 | [fix(release): a release can be prepared when the previous one has lat…](https://github.com/heygen-com/hyperframes/commit/bc6640f61d264c01ae9d66c3c7b6cab4a6d6f926) | miguel-heygen |
| 2026-12-08 | [feat(player): a previewtiming event reports how the preview loaded an…](https://github.com/heygen-com/hyperframes/commit/b9aca3361e18e150f57eb7069c4d59f91d49e436) | miguel-heygen |
| 2026-12-08 | [fix(parsers): a tween a helper builds has one id for reading and edit…](https://github.com/heygen-com/hyperframes/commit/c614db8948375b386a6de14a2a57f6488eb2bc77) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
