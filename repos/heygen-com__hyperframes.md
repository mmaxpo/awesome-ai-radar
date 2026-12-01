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
| ⭐ **Stars** | 94.1k |
| 🍴 **Forks** | 8.8k |
| 🐞 **Open issues + PRs** | [324](https://github.com/heygen-com/hyperframes/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `animation` `ffmpeg` `gsap` `html` `mcp` `puppeteer` `rendering` `typescript` `ai-agents` `claude-code` `html-to-video` `motion-graphics` `video-editor` `agent-skills` `ai-video` `ai-video-editor` `remotion-alternative` `video-editing` `video-generation` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-03-10 |
| 📦 **Latest release** | [v0.10.7](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.7) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 550.9 MB |
| 🌐 **Website** | https://hyperframes.studio |

## 📦 Recent releases

### [v0.10.7](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.7)
<sub>2026-12-01 · today</sub>

> **HyperFrames v0.10.7**
> Released on 2026-12-01.
> Bundling inline scripts now runs in-process without spawning esbuild, removing startup stalls on Windows. Browser check rechecks honor page-network rules, and global skills discovery now covers Antigravity's config directory.
> **Fixes**
> - **CLI:** Init replaces a link at a scaffold file's name ([e02366432](https://github.com/heygen-com/hyperframes/commit/e023664321483be50540828a5fe0ac72e32301c9), [#9193](https://github.com/heygen-com/hyperframes/pull/9193)).
> - **Registry:** Name hosted assets by their full digest and check the bytes ([7290329ae](https://github.com/heygen-com/hyperframes/commit/7290329ae7f90e6d2bd5f925db75984f3c8c5d97), [#9206](https://github.com/heygen-com/hyperframes/pull/9206)).
> …

### [v0.10.6](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.6)
<sub>2026-12-01 · today</sub>

> **HyperFrames v0.10.6**
> Released on 2026-12-01.
> Renders no longer freeze on an earlier scene after a clip-path reveal, and retrying a Studio preview no longer crashes it. A failed composition script now has its own error code.
> **Features**
> - **Studio:** Tooltips show their shortcut as key chips ([b77323908](https://github.com/heygen-com/hyperframes/commit/b7732390817871e6391ef80023fabe11fc22451c), [#9184](https://github.com/heygen-com/hyperframes/pull/9184)).
> **Fixes**
> …

### [v0.10.4](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.4)
<sub>2026-11-30 · yesterday</sub>

> **HyperFrames v0.10.4**
> Released on 2026-11-30.
> Avatar videos can now render on Avatar 6 with `--model`, and Avatar IV stays the default. Render logs also show how long the warm-up frames took, and naming an element with very long text is faster.
> **Features**
> - **Media Use:** Avatar videos can render on Avatar 6 or Avatar 6 Turbo with `--model`. Avatar IV stays the default ([ef8726bc3](https://github.com/heygen-com/hyperframes/commit/ef8726bc39a62f735b013b8f8b935f0ce6261990), [#7403](https://github.com/heygen-com/hyperframes/pull/7403)).
> **Fixes**
> …

### [v0.10.2](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.2)
<sub>2026-11-30 · yesterday</sub>

> **HyperFrames v0.10.2**
> Released on 2026-11-30.
> A held edit that arrives late no longer blanks the page you are looking at. The preview also keeps playing while a muted 4K clip's own file loads.
> **Fixes**
> - **Studio:** A held edit answered too late never blanks a page already shown ([e204ae232](https://github.com/heygen-com/hyperframes/commit/e204ae232c4f73cc7ed0f538a86e96a796ab1b46), [#9087](https://github.com/heygen-com/hyperframes/pull/9087)).
> - **CLI:** Debian and Ubuntu users get the .deb from the app download link ([8a0295a4f](https://github.com/heygen-com/hyperframes/commit/8a0295a4f0bedae7469fd4afd57fa4428cdd6265), [#9136](https://github.com/heygen-com/hyperframes/pull/9136)).
> …

### [v0.10.1](https://github.com/heygen-com/hyperframes/releases/tag/v0.10.1)
<sub>2026-11-30 · yesterday</sub>

> **HyperFrames v0.10.1**
> Released on 2026-11-30.
> A sealed preview keeps drags, presses and colour compare working when it takes the keyboard or reloads. A held clip's still shows the moment it comes on screen.
> **Features**
> - **Producer:** Log a chunk's capture worker sizing ([245dc8034](https://github.com/heygen-com/hyperframes/commit/245dc803475ce87e7a7166643e28aa8d548fcf12), [#9119](https://github.com/heygen-com/hyperframes/pull/9119)).
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(engine): retry transient screenshot refusals in place (#9219)](https://github.com/heygen-com/hyperframes/commit/d1b98a94cb4d40786cef14248b56dd6bc79ab1a3) | miguel-heygen |
| 2026-12-01 | [feat(studio): add Desktop app showcase card, Catalog upsell, and Desk…](https://github.com/heygen-com/hyperframes/commit/e1e37774e5fee4638a4390d2f98418eeceb8888b) | miguel-heygen |
| 2026-12-01 | [fix(share): use forward-slash snapshot keys across platforms (#9203)](https://github.com/heygen-com/hyperframes/commit/f4b7164f1a7b56dfaf9661cad8931d5c39ac79e6) | miguel-heygen |
| 2026-12-01 | [refactor(cli): list avatar looks through the generated client (#9224)](https://github.com/heygen-com/hyperframes/commit/69e670991adcb888e880783b674351e81338f277) | jrusso1020 |
| 2026-12-01 | [fix(cli): carry from=cli on every HyperFrames pricing and upgrade lin…](https://github.com/heygen-com/hyperframes/commit/45fd35dcc40359b8006eb3f086759c5856314707) | miguel-heygen |
| 2026-12-01 | [fix(studio-server): serve sandboxed preview pages on the token path (…](https://github.com/heygen-com/hyperframes/commit/7245de27fb9eeffa2fc0c6e6d8050c441d008c5f) | jrusso1020 |
| 2026-12-01 | [fix(engine): run a few system lookup helpers at a time and remember w…](https://github.com/heygen-com/hyperframes/commit/c0c7e16727532fcad533db467d54e85685f0fd33) | jrusso1020 |
| 2026-12-01 | [fix(core): scope a selector with a long run of spaces or timing attri…](https://github.com/heygen-com/hyperframes/commit/2d9d5f08312a29b0392257cab8c1b412b5aae011) | jrusso1020 |
| 2026-12-01 | [fix(cli): read the account before a browser sign-in is stored (#9198)](https://github.com/heygen-com/hyperframes/commit/65e0c03445c27bde98edee4cd629d393b219845a) | jrusso1020 |
| 2026-12-01 | [chore: release v0.10.7 (#9209)](https://github.com/heygen-com/hyperframes/commit/194cb4cd56f6f0d38787bdf4b43578903398de0e) | miguel-heygen |

[See all commits ↗](https://github.com/heygen-com/hyperframes/commits)

## ⬇️ Get it

```bash
git clone https://github.com/heygen-com/hyperframes.git
```
