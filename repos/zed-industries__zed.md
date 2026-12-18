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
| ⭐ **Stars** | 97.2k |
| 🍴 **Forks** | 12.2k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.9 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.34.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.34.0-pre) _(pre-release)_
<sub>2026-12-16 · yesterday</sub>

> This week's release includes easier-to-scan C and C++ completions, fewer duplicate results in the agent's project-wide searches, and tooltips that show full thread titles in the Agent Sidebar.
> **Features**
> **AI**
> - Added a tooltip showing the full thread title when you hover over a thread in the Agent Sidebar. ([#67909](https://github.com/zed-industries/zed/pull/67909); thanks [Sheape](https://github.com/Sheape))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> - Improved the agent's project-wide `grep` searches by skipping symlinked files and directories to avoid duplicate matches. ([#68224](https://github.com/zed-industries/zed/pull/68224))
> …

### [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0)
<sub>2026-12-16 · yesterday</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> …

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 8d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 8d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 15d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [remote: Validate paths before SSH uploads (#68137)](https://github.com/zed-industries/zed/commit/b43872e6e7de06c5ec12ea23542b12ad81715baf) | MrSubidubi |
| 2026-12-18 | [Fix SSH process outliving Zed (#68347)](https://github.com/zed-industries/zed/commit/f01b078c08c0df933fc647acdee4cb23ce20977b) | ptweezy |
| 2026-12-18 | [agent: Protect project `.zed` and `.agents/skills` folders in the san…](https://github.com/zed-industries/zed/commit/e3fce01cb7a888311cad4489cbbac16914189b7c) | smitbarmase |
| 2026-12-18 | [Fix relative line numbers across folded excerpts (#68111)](https://github.com/zed-industries/zed/commit/11f973cc2d2beaa15fd5f9eeffedd231446927f3) | IbrahimKhan12 |
| 2026-12-17 | [sandbox_linux: Reference docs and related tests (#68344)](https://github.com/zed-industries/zed/commit/856708cfac338492c57521653b22585a462ccdc1) | cameron1024 |
| 2026-12-17 | [collab: Prevent project-defined MCP servers from running on guests (#…](https://github.com/zed-industries/zed/commit/729ff577c89b4a54253cd8cde5fa253e7a0c6c88) | dinocosta |
| 2026-12-17 | [cloud_api_types: Rename Delta plans (#68336)](https://github.com/zed-industries/zed/commit/153e5d35993894a81706a7b4d70db13d21ec1727) | NeelChotai |
| 2026-12-17 | [Fix host library search in snap (#68129)](https://github.com/zed-industries/zed/commit/9ebc3feecb79e900b67a577dab38eec35f4b5433) | astrojuanlu |
| 2026-12-17 | [Respect GPUI publish settings and use per-minor release branches (#68…](https://github.com/zed-industries/zed/commit/8670954e482a0dd1718129db65e17374db697c40) | MrSubidubi |
| 2026-12-17 | [repl: Honor kernelspec environment variables for local Python environ…](https://github.com/zed-industries/zed/commit/71f1c50f1c1986e252728e8a2151b97be1a2dd68) | 000jas |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
