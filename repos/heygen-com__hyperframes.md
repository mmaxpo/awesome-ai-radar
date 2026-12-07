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
| ⭐ **Stars** | 97.0k |
| 🍴 **Forks** | 9.2k |
| 🐞 **Open issues + PRs** | [290](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.20](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.20) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 559.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.20](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.20)
<sub>2026-12-07 · today</sub>

> **HyperFrames v0.10.20**
> Released on 2026-12-07.
> A disabled aurora pill now holds still and shows no hover, so a button that can't be pressed doesn't invite a click.
> **Fixes**
> - **Studio:** A disabled aurora pill holds still and shows no hover ([98ef190ac7](https://github.com/heygen-com/hyperframes/commit/98ef190ac7d1598af29afa31aabb733274f6fc4c), [#9593](https://github.com/heygen-com/hyperframes/pull/9593)).
> **Full changelog**
> …

### [v0.10.19](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.19)
<sub>2026-12-07 · today</sub>

> **HyperFrames v0.10.19**
> Released on 2026-12-07.
> Apps can now give their own buttons Studio's glowing aurora pill with the new `AuroraPill` export. Sealed previews load sooner and show a picked element's box sooner, and a transition label marks the right clips when sub-compositions reuse an id. Scripts with many timelines and large components no longer stall the CLI.
> **Features**
> - **Studio:** The glowing aurora pill is a reusable `AuroraPill` button exported from `@hyperframes/studio/ui`, so an app can give its own buttons that look ([7e7798f507](https://github.com/heygen-com/hyperframes/commit/7e7798f5079c9dc31210554eaf9605dfad7e163f), [#9590](https://github.com/heygen-com/hyperframes/pull/9590)).
> **Fixes**
> …

### [v0.10.18](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.18)
<sub>2026-12-07 · today</sub>

> **HyperFrames v0.10.18**
> Released on 2026-12-07.
> Captions can now follow their clip through trims, speed changes and cuts. Studio has a timeline-model entry that reads its timeline data without its interface. The skills launcher now starts HyperFrames 0.10.17 or newer, and the published packages also load under Jest. Lint, check and render messages are clearer, and a stalled clip is given up once instead of every 8 seconds.
> **Features**
> - **Studio:** A timeline-model entry reads Studio's timeline data without its interface ([1d4c37db8a](https://github.com/heygen-com/hyperframes/commit/1d4c37db8a8dbf2ea0837c3f94b43785985fe0a8), [#9557](https://github.com/heygen-com/hyperframes/pull/9557)).
> - **Studio:** Captions can follow their clip through trims, speed and cuts ([f1c6312d0b](https://github.com/heygen-com/hyperframes/commit/f1c6312d0b647f94426a70f409bcb6e103ece2a9), [#9560](https://github.com/heygen-com/hyperframes/pull/9560)).
> …

### [v0.10.17](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.17)
<sub>2026-12-06 · today</sub>

> **HyperFrames v0.10.17**
> Released on 2026-12-06.
> This release follows v0.10.15. Version 0.10.16 was never published, so its changes are included here. Studio's preview now runs sealed by default, and scrubbing a film with video clips no longer keeps using more memory. Auto keeps what matters, swaps clips instead of deleting them, and places effects about every 4 seconds.
> **Features**
> - **CLI:** Auto places an effect about every 4 s and fits a smaller clip to the canvas ([7f94211ee](https://github.com/heygen-com/hyperframes/commit/7f94211ee7a656730ce8dd03d41fafe90412755f), [#9533](https://github.com/heygen-com/hyperframes/pull/9533)).
> - **Producer:** A render's perf summary says which encoder settings it ran with ([c09c1d2a6](https://github.com/heygen-com/hyperframes/commit/c09c1d2a6f7bd5205c437578b7e0f07f5bdd0cff), [#9519](https://github.com/heygen-com/hyperframes/pull/9519)).
> …

### [v0.10.15](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.15)
<sub>2026-12-04 · 3d ago</sub>

> **HyperFrames v0.10.15**
> Released on 2026-12-04.
> Films with no video clips now render faster on macOS. Auto now checks a clip the same way `check` and `snapshot` do.
> **Fixes**
> - **CLI:** Auto checks a clip the way check and snapshot do ([7ed0f702a](https://github.com/heygen-com/hyperframes/commit/7ed0f702a7f5f319029c73972ab54a167dfa705d), [#9386](https://github.com/heygen-com/hyperframes/pull/9386)).
> - **Studio Server:** A cut of a read-only file answers 403 permission, not 500 ([962efc1da](https://github.com/heygen-com/hyperframes/commit/962efc1da164f35e9f49f797b1c07602caaf7358), [#9374](https://github.com/heygen-com/hyperframes/pull/9374)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [test(aws-lambda): test uploads over the single-PUT limit with a 1 MiB…](https://github.com/heygen-com/hyperframes/commit/29d39ce15a48149a60fa4ff98818b6b7f3575255) | miguel-heygen |
| 2026-12-07 | [fix(cli): auto declares every font it sets, on effects and on caption…](https://github.com/heygen-com/hyperframes/commit/ce6f5675d00c6908454f2fb35e5e7c9baa2fc0b6) | WaterrrForever |
| 2026-12-07 | [fix(engine): extract opaque Chrome recordings as JPEG, whatever their…](https://github.com/heygen-com/hyperframes/commit/c02c58946d7f9fa85ea26dc192fc277a1adb90cb) | miguel-heygen |
| 2026-12-07 | [fix(producer): put every clip's volume back after the volume probe (#…](https://github.com/heygen-com/hyperframes/commit/882aaae59ce72802a2621d794083842399d49b42) | jrusso1020 |
| 2026-12-07 | [docs(cli): drop leftover "anonymous" from the sign-in merge sentence …](https://github.com/heygen-com/hyperframes/commit/76b56170cf1c75e48f02355ba5293ff53e713b10) | vanceingalls |
| 2026-12-07 | [docs(cli): call pre-sign-in usage pseudonymous, not anonymous (#9528)](https://github.com/heygen-com/hyperframes/commit/eba06fdbe9f2a76a4532cb8a4138ccfb65d3d1a7) | vanceingalls |
| 2026-12-07 | [fix(studio): the aurora ring places its canvas itself, so a lost clas…](https://github.com/heygen-com/hyperframes/commit/d9215b18a6972352c0e9c212a99b2ef319d332af) | miguel-heygen |
| 2026-12-07 | [ci(flake-gate): rerun each producer test file in its own lane, with t…](https://github.com/heygen-com/hyperframes/commit/89ca4ab28e7f1c9c2aad0ced7071d4f8339c859a) | miguel-heygen |
| 2026-12-07 | [perf(studio): an unchanged animation list no longer re-renders the ed…](https://github.com/heygen-com/hyperframes/commit/c686630c57137f7dd4a99bdbba76b8f28f0fccd9) | miguel-heygen |
| 2026-12-07 | [fix(cli): find music and sound effects with the HyperFrames sign-in (…](https://github.com/heygen-com/hyperframes/commit/d697881041a79211952865284b812e1dbd996fc1) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
