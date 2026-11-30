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
| ⭐ **Stars** | 96.1k |
| 🍴 **Forks** | 11.9k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2) — 2026-11-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 551.4 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 4d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 4d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 10d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

### [v1.29.3](https://github.com/zed-industries/zed/releases/tag/v1.29.3)
<sub>2026-11-20 · 10d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67252](https://github.com/zed-industries/zed/pull/67252))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67189](https://github.com/zed-industries/zed/pull/67189))

### [v1.30.1-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.1-pre) _(pre-release)_
<sub>2026-11-18 · 11d ago</sub>

> - Added an official Snap package for Linux ([#67163](https://github.com/zed-industries/zed/pull/67163))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [git_ui: Show staged or unstaged diff in solo diff view (#61507)](https://github.com/zed-industries/zed/commit/7ac54b354902618be46dccf90c06edffdf0b87dd) | ApplY3D |
| 2026-11-30 | [gpui_wgpu: Fix panic on OOM during surface configuration (#67655)](https://github.com/zed-industries/zed/commit/7bd9ab53a1de034e8d086a332b7cd7feda17bfd6) | osyvokon |
| 2026-11-30 | [Apply settings profiles only on confirmation by default (#67511)](https://github.com/zed-industries/zed/commit/cbe7f44373367c98f35bb944001f85cc074eb208) | karleone |
| 2026-11-30 | [cloud_api_types: Add the Delta plans to `Plan` (#67654)](https://github.com/zed-industries/zed/commit/90044a96850417fc8ffa2c119d092f7e797f47c9) | NeelChotai |
| 2026-11-30 | [gpui: Use four-space tab intervals on Windows and Apple (#66470)](https://github.com/zed-industries/zed/commit/7c1eaaa3677c91ea88af17b8d4700c7f02a7c01a) | Veykril |
| 2026-11-30 | [gpui: Reduce workspace dependencies (#67636)](https://github.com/zed-industries/zed/commit/579a992fa05b4e28a3c76f503ba9bd8abc63808c) | Veykril |
| 2026-11-30 | [db: Detect databases migrated by a newer version of Zed (#67494)](https://github.com/zed-industries/zed/commit/5e0441335b1c2f30a2473b77402b804de853559f) | ptweezy |
| 2026-11-30 | [Stop reporting every git failure as dubious ownership (#67538)](https://github.com/zed-industries/zed/commit/1dcf2e7fab80f735a8601348e6410fc49fbe8298) | SomeoneToIgnore |
| 2026-11-30 | [sandbox_linux: Add negation patterns (#67646)](https://github.com/zed-industries/zed/commit/66f903806ba73e19abe6a11333dd285bc6e8a124) | cameron1024 |
| 2026-11-30 | [Use native notifications for agent and terminal threads (#66287)](https://github.com/zed-industries/zed/commit/60de3892e87860401b8a9340918d6ec1113f85c7) | Veykril |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
