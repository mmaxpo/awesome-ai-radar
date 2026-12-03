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
| ⭐ **Stars** | 94.9k |
| 🍴 **Forks** | 8.9k |
| 🐞 **Open issues + PRs** | [315](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.10](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.10) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 552.0 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.11-alpha.0](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.11-alpha.0) _(pre-release)_
<sub>2026-12-02 · today</sub>

> **What's Changed**
> **Other Changes**
> * fix(cli): heygen generate keeps the voice asked for, one API base, checked inputs by @WaterrrForever in https://github.com/heygen-com/hyperframes/pull/9264
> * fix(cli): help shows each command's examples and every public command by @WaterrrForever in https://github.com/heygen-com/hyperframes/pull/9267
> * fix(cli): saving a frame over a file Windows is still sending waits and succeeds by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/9270
> * test(studio): the edit bench names an Escape that leaves the target selected by @miguel-heygen in https://github.com/heygen-com/hyperframes/pull/9257
> …

### [v0.10.10](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.10)
<sub>2026-12-02 · today</sub>

> **HyperFrames v0.10.10**
> Released on 2026-12-02.
> Studio keeps its preview copies working on Windows PCs where PowerShell is blocked, and keeps the length of films two hours or longer. Renders that will not fit on disk stream their frames instead.
> **Fixes**
> - **Parsers:** Keep composition roots on delete and skip inner roots in timeline ([0940201e8](https://github.com/heygen-com/hyperframes/commit/0940201e8bdb33ffba70453a8a91de98d60be20d), [#9223](https://github.com/heygen-com/hyperframes/pull/9223)).
> - **Studio:** A film that declares two hours or more keeps its length in the player ([acaf57775](https://github.com/heygen-com/hyperframes/commit/acaf57775f42b9d7b28b0988107f4ed2c548d23f), [#9250](https://github.com/heygen-com/hyperframes/pull/9250)).
> …

### [v0.10.9](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.9)
<sub>2026-12-02 · today</sub>

> **HyperFrames v0.10.9**
> Released on 2026-12-02.
> Studio no longer keeps every preview frame in memory during a long edit, and a quick pause stops the playhead where you paused. Cloud uploads carry files from dist and node_modules folders.
> **Features**
> - **CLI:** Open Studio once per folder, and remember preferences across projects ([d57a2a53c](https://github.com/heygen-com/hyperframes/commit/d57a2a53c180dd140882d345de27fea1fc98a7f4), [#9174](https://github.com/heygen-com/hyperframes/pull/9174)).
> - **CLI:** Warn when a nested layer's visibility breaks a scrubbed preview ([ea2acd0eb](https://github.com/heygen-com/hyperframes/commit/ea2acd0ebbb2502b5de4f08c77934d29c8472299), [#9241](https://github.com/heygen-com/hyperframes/pull/9241)).
> …

### [v0.10.8](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.8)
<sub>2026-12-02 · yesterday</sub>

> **HyperFrames v0.10.8**
> Released on 2026-12-02.
> Studio plays media reliably again when its disk cache holds a bad copy, and keeps project history inside its disk budget. Renders retry a refused screenshot in place. Editors and previews from different releases can edit together again.
> **Features**
> - **Studio Server:** Cap total project history and drop gone histories under low disk ([898a01573](https://github.com/heygen-com/hyperframes/commit/898a01573a1f59f5da3c91c095be240b8ebd0d37), [#9229](https://github.com/heygen-com/hyperframes/pull/9229)).
> **Fixes**
> …

### [v0.10.7](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.7)
<sub>2026-12-01 · yesterday</sub>

> **HyperFrames v0.10.7**
> Released on 2026-12-01.
> Bundling inline scripts now runs in-process without spawning esbuild, removing startup stalls on Windows. Browser check rechecks honor page-network rules, and global skills discovery now covers Antigravity's config directory.
> **Fixes**
> - **CLI:** Init replaces a link at a scaffold file's name ([e02366432](https://github.com/heygen-com/hyperframes/commit/e023664321483be50540828a5fe0ac72e32301c9), [#9193](https://github.com/heygen-com/hyperframes/pull/9193)).
> - **Registry:** Name hosted assets by their full digest and check the bytes ([7290329ae](https://github.com/heygen-com/hyperframes/commit/7290329ae7f90e6d2bd5f925db75984f3c8c5d97), [#9206](https://github.com/heygen-com/hyperframes/pull/9206)).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(producer): an MP4 render whose capture stops answering fails with…](https://github.com/heygen-com/hyperframes/commit/b7cbbb0ac6126d68a6962cbe9bb53715c0a22132) | miguel-heygen |
| 2026-12-03 | [fix(core): retry a refused font fetch four times and log what answere…](https://github.com/heygen-com/hyperframes/commit/0910e94cef779b7abdfdfe24880e2dd33512e16b) | jrusso1020 |
| 2026-12-03 | [fix(engine): a sub-composition timeline registered during a slow answ…](https://github.com/heygen-com/hyperframes/commit/989605d037e9e35351c0d95db73929a66b53d95d) | jrusso1020 |
| 2026-12-03 | [fix(engine): a page that became ready during a slow answer is not fai…](https://github.com/heygen-com/hyperframes/commit/f2ab9e823f13bb53ae1d0d641c3c3318a56dd8fc) | jrusso1020 |
| 2026-12-03 | [fix(cli): auto writes only real files in its work folder and project …](https://github.com/heygen-com/hyperframes/commit/eafdff53b0373a23b24af5c79ea53170d60a6114) | miguel-heygen |
| 2026-12-03 | [fix(cli): auto finds the transcript it had written for a clip below t…](https://github.com/heygen-com/hyperframes/commit/5f03aa8057281fc0554c806424b8e19ab160d515) | WaterrrForever |
| 2026-12-03 | [test(studio): wait for a sealed preview to draw a handle drag before …](https://github.com/heygen-com/hyperframes/commit/988b890909199aa3064422a46477b36b9569f7b4) | miguel-heygen |
| 2026-12-03 | [test(studio): keep each missed drag's frame errors and trace in the b…](https://github.com/heygen-com/hyperframes/commit/9b0de325de142a22f6ffdefe1257904a46533d7a) | miguel-heygen |
| 2026-12-03 | [perf(studio): timeline clips under 8px draw as a bare box (#9296)](https://github.com/heygen-com/hyperframes/commit/f8faea80ccb75831c2c81c1efac1b65664ed7a54) | miguel-heygen |
| 2026-12-03 | [test: ten packages run their CI tests ten years ahead (#8380)](https://github.com/heygen-com/hyperframes/commit/cab2eed773a55216d46994de7c648f7c8f3d928c) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
