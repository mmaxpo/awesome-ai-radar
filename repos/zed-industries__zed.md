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
| ⭐ **Stars** | 97.3k |
| 🍴 **Forks** | 12.2k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 557.0 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.34.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.34.0-pre) _(pre-release)_
<sub>2026-12-16 · 3d ago</sub>

> This week's release includes easier-to-scan C and C++ completions, fewer duplicate results in the agent's project-wide searches, and tooltips that show full thread titles in the Agent Sidebar.
> **Features**
> **AI**
> - Added a tooltip showing the full thread title when you hover over a thread in the Agent Sidebar. ([#67909](https://github.com/zed-industries/zed/pull/67909); thanks [Sheape](https://github.com/Sheape))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> - Improved the agent's project-wide `grep` searches by skipping symlinked files and directories to avoid duplicate matches. ([#68224](https://github.com/zed-industries/zed/pull/68224))
> …

### [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0)
<sub>2026-12-16 · 3d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> …

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 10d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 10d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 17d ago</sub>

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
| 2026-12-19 | [ui: Fix linear_gradient regressions caused by GPUI’s new stop orderin…](https://github.com/zed-industries/zed/commit/ea378e1a69fad0984c8507b5dfa1f3e126348d6c) | Anthony-Eid |
| 2026-12-18 | [search: Keep search input focused after running a project search (#61…](https://github.com/zed-industries/zed/commit/cb38974d3f5cce7decb41cb55cef34ee4ffad113) | saberoueslati |
| 2026-12-18 | [Move Zed service URL routing out of GPUI (#68374)](https://github.com/zed-industries/zed/commit/82c2690b36cd26636791e73126b94597a82556b4) | Veykril |
| 2026-12-18 | [Refresh the debugger Console on new output (#68373)](https://github.com/zed-industries/zed/commit/fb1b19c238bb2943041c92be3f6257e111d96a2f) | osiewicz |
| 2026-12-18 | [http_proxy: Improve address handling for sandboxed requests (#68370)](https://github.com/zed-industries/zed/commit/6e9772bc26d42ba4b3192eaca1fbbb5bb20c7395) | MrSubidubi |
| 2026-12-18 | [dap: Report download complete only after the adapter is downloaded (#…](https://github.com/zed-industries/zed/commit/19a29e344f5a187606f8ee865563b26dd458bfc3) | Dragon-GCS |
| 2026-12-18 | [docs: Update Ruby `language_servers` example for opt-in servers (#68360)](https://github.com/zed-industries/zed/commit/3db79f291a3d326ab8589d1aa6a81f87300154bb) | BajKasum |
| 2026-12-18 | [remote: Validate paths before SSH uploads (#68137)](https://github.com/zed-industries/zed/commit/b43872e6e7de06c5ec12ea23542b12ad81715baf) | MrSubidubi |
| 2026-12-18 | [Fix SSH process outliving Zed (#68347)](https://github.com/zed-industries/zed/commit/f01b078c08c0df933fc647acdee4cb23ce20977b) | ptweezy |
| 2026-12-18 | [agent: Protect project `.zed` and `.agents/skills` folders in the san…](https://github.com/zed-industries/zed/commit/e3fce01cb7a888311cad4489cbbac16914189b7c) | smitbarmase |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
