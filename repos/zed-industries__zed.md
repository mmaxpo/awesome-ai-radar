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
| 🍴 **Forks** | 12.0k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 552.5 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 3d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 3d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 10d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 10d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 15d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [context_server: Send notifications/cancelled when request times out (…](https://github.com/zed-industries/zed/commit/344bcda06a42124147911e689684d48a8853ef6b) | zaidrain06 |
| 2026-12-06 | [gpui_windows: Apply mouse wheel setting changes without restarting (#…](https://github.com/zed-industries/zed/commit/a8167781ba7d1da68baa180feb89355b3c532f0a) | Yugveer06 |
| 2026-12-06 | [gpui_d3d11: Always compile shaders at build time (#67926)](https://github.com/zed-industries/zed/commit/288137fe58bfb84f320720a321fb31de04c4ebcc) | reflectronic |
| 2026-12-06 | [quick_action_bar: Attach code actions menu to its button (#67870)](https://github.com/zed-industries/zed/commit/f721a93a71ff682ce3a183e5c6967d3235a1a251) | Yugveer06 |
| 2026-12-06 | [gpui: Fix local anchored elements jumping when switching anchors (#67…](https://github.com/zed-industries/zed/commit/4934a63c0a0bfb0bd84981a46fcb67fd26cdeff8) | Yugveer06 |
| 2026-12-06 | [editor: Skip the block map sync when unfolding buffers that aren't fo…](https://github.com/zed-industries/zed/commit/2a9371cbfc3b2a16b0eaa0e943355cd467336680) | ptweezy |
| 2026-12-06 | [text: Fix fragment IDs growing with every backward edit (#67907)](https://github.com/zed-industries/zed/commit/a89384d877a4d89096de0b44895799154bebea01) | ptweezy |
| 2026-12-06 | [sandbox: Use Git Bash as the agent's shell when possible (#67922)](https://github.com/zed-industries/zed/commit/b21f7e9d6703ae971b8c253ccfbbf349ac377089) | reflectronic |
| 2026-12-06 | [gpui: Add GPU measurements to benchmarks (#66396)](https://github.com/zed-industries/zed/commit/ce8287d2db6a529656c58b26161187b499652caf) | Anthony-Eid |
| 2026-12-05 | [terminal: Build the selection text on demand (#67896)](https://github.com/zed-industries/zed/commit/7c643f4538453dab53a963456a0eed06f12fc8c2) | ptweezy |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
