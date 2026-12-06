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
| ⭐ **Stars** | 96.5k |
| 🍴 **Forks** | 9.2k |
| 🐞 **Open issues + PRs** | [326](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.15](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.15) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.6 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.15](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.15)
<sub>2026-12-04 · 2d ago</sub>

> **HyperFrames v0.10.15**
> Released on 2026-12-04.
> Films with no video clips now render faster on macOS. Auto now checks a clip the same way `check` and `snapshot` do.
> **Fixes**
> - **CLI:** Auto checks a clip the way check and snapshot do ([7ed0f702a](https://github.com/heygen-com/hyperframes/commit/7ed0f702a7f5f319029c73972ab54a167dfa705d), [#9386](https://github.com/heygen-com/hyperframes/pull/9386)).
> - **Studio Server:** A cut of a read-only file answers 403 permission, not 500 ([962efc1da](https://github.com/heygen-com/hyperframes/commit/962efc1da164f35e9f49f797b1c07602caaf7358), [#9374](https://github.com/heygen-com/hyperframes/pull/9374)).
> …

### [v0.10.14](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.14)
<sub>2026-12-04 · 2d ago</sub>

> **HyperFrames v0.10.14**
> Released on 2026-12-04.
> The inspector no longer freezes on a file with many adjacent snippets, because it reads each merged range once. Studio's failed cut and delete toasts now tell the host why.
> **Features**
> - **Studio:** Cut and delete failure toasts tell the host why, as closed codes ([748d1251b](https://github.com/heygen-com/hyperframes/commit/748d1251be1655de174b655a0508ebba77a26461), [#9372](https://github.com/heygen-com/hyperframes/pull/9372)).
> **Performance**
> …

### [v0.10.13](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.13)
<sub>2026-12-04 · 2d ago</sub>

> **HyperFrames v0.10.13**
> Released on 2026-12-04.
> The installed CLI now runs `hyperframes auto next`, one Auto round at a time. Renders with colour-graded images no longer slow down once a graded shot ends.
> **Features**
> - **CLI:** The installed CLI runs `hyperframes auto next`, one Auto round at a time ([b0e785d0a](https://github.com/heygen-com/hyperframes/commit/b0e785d0afdb7abf9c52ab3938f063410a7fe804), [#9355](https://github.com/heygen-com/hyperframes/pull/9355)).
> **Fixes**
> …

### [v0.10.12](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.12)
<sub>2026-12-04 · 2d ago</sub>

> **HyperFrames v0.10.12**
> Released on 2026-12-04.
> `hyperframes auto next` runs Auto a round at a time for a server, and WebM and MOV exports carry MP4's colour tags. Hosted 4K renders of 1.5x compositions need the hosted renderer on this release.
> **Features**
> - **Engine:** An env flag opts Windows into BeginFrame capture, behind the probe ([306c1823a](https://github.com/heygen-com/hyperframes/commit/306c1823a15781daf363b7b62467dffa1e5213cb), [#9354](https://github.com/heygen-com/hyperframes/pull/9354)).
> - **CLI:** Auto next runs Desktop's Auto run a round at a time for a server ([c98153320](https://github.com/heygen-com/hyperframes/commit/c981533202a273350ae23189d7abe397b5789b83), [#9337](https://github.com/heygen-com/hyperframes/pull/9337)).
> …

### [v0.10.11](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11)
<sub>2026-12-03 · 2d ago</sub>

> **HyperFrames v0.10.11**
> Released on 2026-12-03.
> Films with many compositions open faster, and an MP4 render whose capture stops answering now fails within minutes instead of hanging. Mono voice clips read at their real loudness, and the new `hyperframes auto` adds effects and captions across a talking-head clip.
> **Features**
> - **Share:** A host can hold a copied review folder until Share connects it ([b1c25366e](https://github.com/heygen-com/hyperframes/commit/b1c25366eb04beb6293ed05d9daaba6e91a69ca0), [#9345](https://github.com/heygen-com/hyperframes/pull/9345)).
> - **CLI:** Auto transcribes a clip on HeyGen's speech model ([fe8714d29](https://github.com/heygen-com/hyperframes/commit/fe8714d291b134846eeba9fb48b25395e8de1ba1), [#9316](https://github.com/heygen-com/hyperframes/pull/9316)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [fix(cli): auto's bounds pass writes a shift in the scaled effect box'…](https://github.com/heygen-com/hyperframes/commit/1fc9d60cd00bfe33f15e2b1b48d27ed937de78de) | WaterrrForever |
| 2026-12-06 | [fix(studio): a preview attempt always ends as loaded, failed or timed…](https://github.com/heygen-com/hyperframes/commit/3e874ae1aca039a2e45c67313645a47ab891c237) | miguel-heygen |
| 2026-12-06 | [feat(cli): auto places an effect about every 4 s and fits a smaller c…](https://github.com/heygen-com/hyperframes/commit/7f94211ee7a656730ce8dd03d41fafe90412755f) | WaterrrForever |
| 2026-12-06 | [test(studio): the edit bench says what a preview that never loaded wa…](https://github.com/heygen-com/hyperframes/commit/35eee87eb55ce46983201612ce8ee9e079a5bc3e) | miguel-heygen |
| 2026-12-06 | [feat(producer): a render's perf summary says which encoder settings i…](https://github.com/heygen-com/hyperframes/commit/c09c1d2a6f7bd5205c437578b7e0f07f5bdd0cff) | miguel-heygen |
| 2026-12-06 | [fix(studio-server): a cached proxy is never removed once a request ha…](https://github.com/heygen-com/hyperframes/commit/9ff5d718b696ff4bd96e7467ece9140168f8034a) | miguel-heygen |
| 2026-12-06 | [test(studio): thumbnail disk tests wait for the cache's own writes, n…](https://github.com/heygen-com/hyperframes/commit/2f274569192da64c567f4918789065bb5128efc3) | miguel-heygen |
| 2026-12-06 | [fix(core): keep caller fallbacks out of cached clip start times (#9437)](https://github.com/heygen-com/hyperframes/commit/06e658d6b390b74a3fcf21ce9204d57d2784eed6) | AksharP5 |
| 2026-12-06 | [fix(skills): the plugin launcher also checks npm's package folders an…](https://github.com/heygen-com/hyperframes/commit/bf0cec0abf1f921a4da599a64e7b77a950776090) | miguel-heygen |
| 2026-12-06 | [perf(cli): index craft tracks by frame to avoid quadratic scans (#9217)](https://github.com/heygen-com/hyperframes/commit/f6770c5d40f8ea0d67cf080477edc9b70ea3fe7b) | bunnyloop7 |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
