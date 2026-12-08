# zed-industries/zed

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/zed-industries/zed)

> Code at the speed of thought – Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Fast code editor with AI agents built in |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 96.5k |
| 🍴 **Forks** | 12.1k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 552.6 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 6d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 6d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 12d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 12d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 18d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [language_model: Support provider tool search for deferred tools (#67991)](https://github.com/zed-industries/zed/commit/6f7e232ea02dc46923c552e28fabb6b896bba0ad) | anantdgoel |
| 2026-12-08 | [rope: Skip empty pushes before updating the tree (#68016)](https://github.com/zed-industries/zed/commit/a8c488e54e7864f748b83728bd5e5684602c2d2e) | yashwanth1208 |
| 2026-12-08 | [Open the legacy Rules Library only during migration (#68013)](https://github.com/zed-industries/zed/commit/56a9b857580e74df3411d63afd608fd2dab34d7d) | benbrandt |
| 2026-12-08 | [gpui: Limit image bytes read from files and URLs (#68008)](https://github.com/zed-industries/zed/commit/8cfe0494c9c6352eed6865dceb3d6321f5c42ac4) | smitbarmase |
| 2026-12-08 | [Remove unused AI extension host hooks (#68011)](https://github.com/zed-industries/zed/commit/bfd215d8096f3d7fbcceb0e3e370b0781bc0bf85) | benbrandt |
| 2026-12-08 | [Update to ACP SDK 5.7.0 and enable stable auth status (#68004)](https://github.com/zed-industries/zed/commit/7abc5cfe5bdc22a4a980a98c75e14449cb1291de) | benbrandt |
| 2026-12-08 | [Remove unused language model helpers and file-edit intents (#68012)](https://github.com/zed-industries/zed/commit/7db02c06faffa9fbbaf92eb127d329b46f493e67) | benbrandt |
| 2026-12-08 | [gpui_linux: Highlight active IME segment and move cursor to it on Way…](https://github.com/zed-industries/zed/commit/b918b8eb8585e6bde4576d3ccbc18537355f1e73) | metintlhclk |
| 2026-12-07 | [xtask: Plan releases from the standalone GPUI repository (#67984)](https://github.com/zed-industries/zed/commit/278361180c07efbbe137a99321888c3c5a014aa4) | MrSubidubi |
| 2026-12-07 | [gpui_macos: End IME composition on mouse down (#67975)](https://github.com/zed-industries/zed/commit/fb4fcc2084f0fe9015d68f2abac6b162c85bfd93) | Veykril |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
