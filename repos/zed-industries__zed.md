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
| ⭐ **Stars** | 97.0k |
| 🍴 **Forks** | 12.2k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.7 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 6d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 6d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 13d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 13d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 20d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [open_ai: Report Responses cache-write tokens (#68315)](https://github.com/zed-industries/zed/commit/2d6ca04bffad7e77b9596c20194eefaf0e5834f8) | NeelChotai |
| 2026-12-16 | [Bump Zed to v1.35.0 (#68314)](https://github.com/zed-industries/zed/commit/2a8cadb1810dcad67712ddf3503324cc4cb377d7) | zed-zippy[bot] |
| 2026-12-16 | [util: Allow callers to set a child process signal mask on macOS (#68309)](https://github.com/zed-industries/zed/commit/65ac535d8a1cc1f6170dccb74dd6b16625d2df1d) | MartinYe1234 |
| 2026-12-16 | [dev_container: Fail startup when initializeCommand exits non-zero (#6…](https://github.com/zed-industries/zed/commit/94963a084a8d8af389f44932d9ae0f967212548b) | cleissonom |
| 2026-12-16 | [copilot: Fix invalid anchor panic after edits with no net text change…](https://github.com/zed-industries/zed/commit/04053f427af87860e905853da35869d640669094) | Zebraine |
| 2026-12-16 | [Update to ACP SDK 5.9.0 and fix forking without history replay (#68302)](https://github.com/zed-industries/zed/commit/56fe3b83ad355691f8b891ad5dda83c0ea615547) | benbrandt |
| 2026-12-16 | [agent_ui: Improve safeguards for prompts imported via deeplinks (#68235)](https://github.com/zed-industries/zed/commit/db0cc69ec88580378734c3e869c4cf404a32ea32) | dinocosta |
| 2026-12-16 | [fs: Open worktree handles on the background executor (#68221)](https://github.com/zed-industries/zed/commit/71c3c746abc944c0f6d4913f30475d51dc117f20) | Veykril |
| 2026-12-16 | [Fix a crash during incremental JSON parsing (#68294)](https://github.com/zed-industries/zed/commit/617112c2a4a9a00037640d758179c4c8f223012e) | bennetbo |
| 2026-12-16 | [cpp: put name first in C and C++ completions and type after (#68215)](https://github.com/zed-industries/zed/commit/e54bdaf07fefc7d263736e1a83fba32b43296fd5) | yskim308 |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
