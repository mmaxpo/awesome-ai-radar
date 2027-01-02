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
| ⭐ **Stars** | 98.0k |
| 🍴 **Forks** | 12.3k |
| 🐞 **Open issues + PRs** | [2.9k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 560.6 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.34.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.34.0-pre) _(pre-release)_
<sub>2026-12-16 · 16d ago</sub>

> This week's release includes easier-to-scan C and C++ completions, fewer duplicate results in the agent's project-wide searches, and tooltips that show full thread titles in the Agent Sidebar.
> **Features**
> **AI**
> - Added a tooltip showing the full thread title when you hover over a thread in the Agent Sidebar. ([#67909](https://github.com/zed-industries/zed/pull/67909); thanks [Sheape](https://github.com/Sheape))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> - Improved the agent's project-wide `grep` searches by skipping symlinked files and directories to avoid duplicate matches. ([#68224](https://github.com/zed-industries/zed/pull/68224))
> …

### [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0)
<sub>2026-12-16 · 16d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> …

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 23d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 23d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 1mo ago</sub>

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
| 2027-01-02 | [project: Don't give agents the parent directories of single files (#6…](https://github.com/zed-industries/zed/commit/a2696d9a5769acdf8087a4d2a31b9df247bd9900) | scadra |
| 2027-01-02 | [Bump GPUI to aa8d29b8 (#68393)](https://github.com/zed-industries/zed/commit/c97a08ee6883887a432e04d2a4bd49e6150f00fb) | Veykril |
| 2027-01-02 | [settings_ui: Hide Reset for inherited fonts (#68623)](https://github.com/zed-industries/zed/commit/828f975dabea830742870fbd8e179ee4bf071a98) | AnkanMisra |
| 2027-01-02 | [settings: Map VS Code language IDs to Zed names in file_types import …](https://github.com/zed-industries/zed/commit/bf299a9805ecd0e5fdfec0eec574c6f24300f749) | funnyjacy |
| 2027-01-02 | [Fix Ctrl-Alt-Shift-O not opening remote projects on Linux (#68599)](https://github.com/zed-industries/zed/commit/8ab7e0f63454980952a8ddc68d85137026598b60) | Ali-Raza-Arain |
| 2027-01-02 | [C++: Fix inconsistent highlight names (#68654)](https://github.com/zed-industries/zed/commit/52e4c4deb25a7e3966636ad0cf6a5215d112f0b9) | chbk |
| 2027-01-02 | [Fix format-on-save for external formatters (#68647)](https://github.com/zed-industries/zed/commit/aff4c779aa42db393db9dbc174550c54ba522776) | loki1001 |
| 2027-01-02 | [Reuse the Namespace cache for Windows cross-compilation (#68674)](https://github.com/zed-industries/zed/commit/9e085372bd00dcf5013b2961a13a011a132b4cd2) | nathansobo |
| 2027-01-02 | [sidebar: Keep thread titles on a single line (#68544)](https://github.com/zed-industries/zed/commit/98ad5fb719edf616bbe680fa8eec13ca1c7dc8fe) | Sheape |
| 2027-01-01 | [Reduce Namespace storage for lightweight CI jobs (#68672)](https://github.com/zed-industries/zed/commit/c9d6447b5ef5485e753e6dcce54ecea91f43e505) | nathansobo |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
