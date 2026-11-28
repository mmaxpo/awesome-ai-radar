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
| ⭐ **Stars** | 95.9k |
| 🍴 **Forks** | 11.9k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2) — 2026-11-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 549.7 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 2d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 2d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 7d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

### [v1.29.3](https://github.com/zed-industries/zed/releases/tag/v1.29.3)
<sub>2026-11-20 · 7d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67252](https://github.com/zed-industries/zed/pull/67252))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67189](https://github.com/zed-industries/zed/pull/67189))

### [v1.30.1-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.1-pre) _(pre-release)_
<sub>2026-11-18 · 9d ago</sub>

> - Added an official Snap package for Linux ([#67163](https://github.com/zed-industries/zed/pull/67163))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [language_core: Break reference cycle in the text highlight cache (#67…](https://github.com/zed-industries/zed/commit/0f009536a0262b3c0e1e10d25ad87162bab43a7f) | ptweezy |
| 2026-11-28 | [livekit_client: Reuse the pixel buffer pool for remote video frames (…](https://github.com/zed-industries/zed/commit/f99301cdff929ec9f499e1dbd951e471d11e17f1) | ptweezy |
| 2026-11-28 | [worktree: Remove unused PathEntry::is_ignored (#67572)](https://github.com/zed-industries/zed/commit/82f4d197c848804207c2850f6771f2cbe22aa888) | ptweezy |
| 2026-11-28 | [editor: Compute sort-lines keys once per line (#67570)](https://github.com/zed-industries/zed/commit/d1db0e7288eb1865d3a12e22f5a5342745b30c09) | ptweezy |
| 2026-11-28 | [editor: Sync git blame once per buffer in blame_for_rows (#67574)](https://github.com/zed-industries/zed/commit/b0aa2a9a4104a5df9208b503dea19d1192cf55f7) | ptweezy |
| 2026-11-28 | [Update `Pyrefly` documentation (#67575)](https://github.com/zed-industries/zed/commit/8795f8f3b0af7af6be60555314196c4bbe065ae3) | lingyaochu |
| 2026-11-27 | [editor: Reduce frame time with many cursors (#67549)](https://github.com/zed-industries/zed/commit/11e4141daab052916566e2f617f128b15b5b7d1c) | smitbarmase |
| 2026-11-27 | [editor: Improved performance of multi cursor edits within tsx/jsx fil…](https://github.com/zed-industries/zed/commit/72bad71c4125e0d5ae84f03df91cb05f786501dd) | RemcoSmitsDev |
| 2026-11-27 | [remote: Upload dev container files as the remote user (#67528)](https://github.com/zed-industries/zed/commit/e5f67788a86a3b9981e3b26e4c29ae93060b3d9a) | SomeoneToIgnore |
| 2026-11-27 | [gpui_macos: Replace CAMetalDisplayLink with CADisplayLink (#67486)](https://github.com/zed-industries/zed/commit/da3a2740330a76c4c5985a4e34186962b5486db4) | Anthony-Eid |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
