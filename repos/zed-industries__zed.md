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
| ⭐ **Stars** | 96.4k |
| 🍴 **Forks** | 12.0k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 551.0 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 2d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 2d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 9d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 9d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 14d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [gpui_d3d11: Extract the GPUI D3D11 renderer into its own crate (#67885)](https://github.com/zed-industries/zed/commit/9ad6cc90cd3f943561d02b7221e1ccd1321a97a6) | Veykril |
| 2026-12-05 | [text: Skip fragments before the range in ranged edit queries (#67876)](https://github.com/zed-industries/zed/commit/36c5ebed81ffafb8593696b29364ec3daaf1ade5) | ptweezy |
| 2026-12-05 | [gpui_macos: Rebuild the view's display link when a window becomes vis…](https://github.com/zed-industries/zed/commit/0b8d056a5f11bb26f25ab3370523102612b20d84) | Anthony-Eid |
| 2026-12-05 | [Update Rust crate rsa to 0.10 [SECURITY] (#67872)](https://github.com/zed-industries/zed/commit/c486b4eb19163ba5718b8062cf1b2926adb55fec) | renovate[bot] |
| 2026-12-05 | [gpui_platform: Add realistic_ui and dashboard_table benchmarks (#67868)](https://github.com/zed-industries/zed/commit/1ea0c46595f24351cf461419e81367b8371133fe) | Anthony-Eid |
| 2026-12-05 | [markdown: Make mermaid code selectable and keep diagram placeholders …](https://github.com/zed-industries/zed/commit/76de8c16600ce7f21da4f74d3b6ac05ef759a08e) | Tahinli |
| 2026-12-04 | [xtask: Resolve git dependencies with existing forks during publishing…](https://github.com/zed-industries/zed/commit/b4936249a84b108eb641d059ed808ca8c50a5d79) | MrSubidubi |
| 2026-12-04 | [acp_thread: Fix memory leak from images in agent threads (#67824)](https://github.com/zed-industries/zed/commit/1a851b9fd32756e5652e08bbdf3677bc96ee58c0) | ptweezy |
| 2026-12-04 | [editor: Resolve only visible runnables for run indicators (#67826)](https://github.com/zed-industries/zed/commit/d21ee128d0220ded9d88b66ebe783b3950dcb89a) | ptweezy |
| 2026-12-04 | [gpui: Make window creation asynchronous (#66285)](https://github.com/zed-industries/zed/commit/2593960ff06b1f3e6ad5338b607400621e523d49) | Veykril |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
