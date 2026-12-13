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
| ⭐ **Stars** | 96.7k |
| 🍴 **Forks** | 12.1k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.2 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 4d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 4d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 11d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 11d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 18d ago</sub>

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
| 2026-12-13 | [Document GPT-6.3 Astra as a Zed-hosted model (#68205)](https://github.com/zed-industries/zed/commit/3c13985892fd12d6d262cc60500da974f4240baa) | tomhoule |
| 2026-12-13 | [collab: Match connection server ids in room and project lookups (#68197)](https://github.com/zed-industries/zed/commit/4e097e741f72836636768e2e17d3e634610e5b54) | SomeoneToIgnore |
| 2026-12-13 | [lsp: Declare gopls's semantic token modifiers in client capabilities …](https://github.com/zed-industries/zed/commit/42fb30949a644b13e03fd6bf3fa611c8e98c09e0) | lukilucs |
| 2026-12-13 | [editor: Fix uncommenting after multibyte characters (#68179)](https://github.com/zed-industries/zed/commit/e67381a803f66c832951f40a3b1759c3d5e7e59e) | sohan-bhat |
| 2026-12-13 | [Improve and simplify Windows installer (#68180)](https://github.com/zed-industries/zed/commit/7257a97d6b22b1f1c3776c5c7f1348bce1b1fcf9) | reflectronic |
| 2026-12-12 | [workspace: Fix error when dropping a directory onto a pane (#68170)](https://github.com/zed-industries/zed/commit/07bdb60c87f89c437caf2064da241397e8ed1c3a) | BeHuk-D |
| 2026-12-12 | [Add a screenshot of Zed to the README (#68166)](https://github.com/zed-industries/zed/commit/7d0c075aec33f8adcf0dd800eaf02e3ab7d1a586) | JosephTLyons |
| 2026-12-12 | [Add link to snap in Linux installation docs (#68055)](https://github.com/zed-industries/zed/commit/3e2624fd97a3af7744eb4413d8ebbc8598662722) | astrojuanlu |
| 2026-12-11 | [Clean up docs instructions, brand-writer skill, and agent system prom…](https://github.com/zed-industries/zed/commit/3eac46f51dbe8de1931d2d6a617278879551c5fd) | morgankrey |
| 2026-12-11 | [Document self-serve billing email updates (#68159)](https://github.com/zed-industries/zed/commit/84fc9dfd5544452651cd795c448e6ab23719661d) | morgankrey |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
