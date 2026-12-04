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
| ⭐ **Stars** | 95.5k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [293](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.13](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.13) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 555.0 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.13](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.13)
<sub>2026-12-04 · today</sub>

> **HyperFrames v0.10.13**
> Released on 2026-12-04.
> The installed CLI now runs `hyperframes auto next`, one Auto round at a time. Renders with colour-graded images no longer slow down once a graded shot ends.
> **Features**
> - **CLI:** The installed CLI runs `hyperframes auto next`, one Auto round at a time ([b0e785d0a](https://github.com/heygen-com/hyperframes/commit/b0e785d0afdb7abf9c52ab3938f063410a7fe804), [#9355](https://github.com/heygen-com/hyperframes/pull/9355)).
> **Fixes**
> …

### [v0.10.12](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.12)
<sub>2026-12-04 · today</sub>

> **HyperFrames v0.10.12**
> Released on 2026-12-04.
> `hyperframes auto next` runs Auto a round at a time for a server, and WebM and MOV exports carry MP4's colour tags. Hosted 4K renders of 1.5x compositions need the hosted renderer on this release.
> **Features**
> - **Engine:** An env flag opts Windows into BeginFrame capture, behind the probe ([306c1823a](https://github.com/heygen-com/hyperframes/commit/306c1823a15781daf363b7b62467dffa1e5213cb), [#9354](https://github.com/heygen-com/hyperframes/pull/9354)).
> - **CLI:** Auto next runs Desktop's Auto run a round at a time for a server ([c98153320](https://github.com/heygen-com/hyperframes/commit/c981533202a273350ae23189d7abe397b5789b83), [#9337](https://github.com/heygen-com/hyperframes/pull/9337)).
> …

### [v0.10.11](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11)
<sub>2026-12-03 · today</sub>

> **HyperFrames v0.10.11**
> Released on 2026-12-03.
> Films with many compositions open faster, and an MP4 render whose capture stops answering now fails within minutes instead of hanging. Mono voice clips read at their real loudness, and the new `hyperframes auto` adds effects and captions across a talking-head clip.
> **Features**
> - **Share:** A host can hold a copied review folder until Share connects it ([b1c25366e](https://github.com/heygen-com/hyperframes/commit/b1c25366eb04beb6293ed05d9daaba6e91a69ca0), [#9345](https://github.com/heygen-com/hyperframes/pull/9345)).
> - **CLI:** Auto transcribes a clip on HeyGen's speech model ([fe8714d29](https://github.com/heygen-com/hyperframes/commit/fe8714d291b134846eeba9fb48b25395e8de1ba1), [#9316](https://github.com/heygen-com/hyperframes/pull/9316)).
> …

### [v0.10.11-alpha.2](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11-alpha.2) _(pre-release)_
<sub>2026-12-03 · yesterday</sub>

> **What's Changed**
> **Other Changes**
> * fix(ci): a publish rerun after a partial publish skips the check for tarballs npm already holds by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/8329
> * fix(engine): a render starts when an image, dialog or font never answers by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/9151
> * ci: stacked pull requests run the same checks as ones into main by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/8217
> * fix(producer): give a root page with no head one before compiling by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/8292
> …

### [v0.10.11-alpha.0](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11-alpha.0) _(pre-release)_
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> **Other Changes**
> * fix(cli): heygen generate keeps the voice asked for, one API base, checked inputs by @WaterrrForever in https://github.com/heygen-com/hyperframes/pull/9264
> * fix(cli): help shows each command's examples and every public command by @WaterrrForever in https://github.com/heygen-com/hyperframes/pull/9267
> * fix(cli): saving a frame over a file Windows is still sending waits and succeeds by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/9270
> * test(studio): the edit bench names an Escape that leaves the target selected by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/9257
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [chore: release v0.10.13 (#9370)](https://github.com/heygen-com/hyperframes/commit/efac71828e5e636fef8ee5af0636e009e1273e30) | miguel-heygen |
| 2026-12-04 | [feat(cli): hyperframes auto next from the installed CLI (#9355)](https://github.com/heygen-com/hyperframes/commit/b0e785d0afdb7abf9c52ab3938f063410a7fe804) | WaterrrForever |
| 2026-12-04 | [fix(core): a graded image whose shot has ended stops costing every la…](https://github.com/heygen-com/hyperframes/commit/9a07c95bb926b07d9652e390684e47f61b6f7a47) | miguel-heygen |
| 2026-12-04 | [chore: release v0.10.12 (#9367)](https://github.com/heygen-com/hyperframes/commit/6672e8ed841b177cbe41c8282f1bfa61d9e068fc) | miguel-heygen |
| 2026-12-04 | [fix(engine): webm and mov exports carry the same bt709 colour tags as…](https://github.com/heygen-com/hyperframes/commit/f1d035389c0073a30467fc56a2d94a91407c19ed) | miguel-heygen |
| 2026-12-04 | [feat(engine): an env flag opts Windows into BeginFrame capture, behin…](https://github.com/heygen-com/hyperframes/commit/306c1823a15781daf363b7b62467dffa1e5213cb) | miguel-heygen |
| 2026-12-04 | [fix(cli): auto's last step re-checks the head after moves, and overla…](https://github.com/heygen-com/hyperframes/commit/c119acc3702a56ac1175d61bbad43b0027b1735f) | WaterrrForever |
| 2026-12-04 | [docs: answer four questions from issues where readers look for them (…](https://github.com/heygen-com/hyperframes/commit/3758d915b23c6827e94d1b2cd66702e52ba8d7b5) | miguel-heygen |
| 2026-12-04 | [fix(lint): warn when a sub-composition mount keeps a size other than …](https://github.com/heygen-com/hyperframes/commit/c3d1a3e2eed44203f40abed58a14b0e796394789) | miguel-heygen |
| 2026-12-04 | [fix(render): render 1080p compositions to 1440p, and any preset of th…](https://github.com/heygen-com/hyperframes/commit/62fb33ccf5edb56606ca15c56161fb75814a5d25) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
