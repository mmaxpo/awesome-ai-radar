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
| 🕒 **Last activity** | 2026-12-29 (yesterday) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 558.3 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.34.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.34.0-pre) _(pre-release)_
<sub>2026-12-16 · 14d ago</sub>

> This week's release includes easier-to-scan C and C++ completions, fewer duplicate results in the agent's project-wide searches, and tooltips that show full thread titles in the Agent Sidebar.
> **Features**
> **AI**
> - Added a tooltip showing the full thread title when you hover over a thread in the Agent Sidebar. ([#67909](https://github.com/zed-industries/zed/pull/67909); thanks [Sheape](https://github.com/Sheape))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> - Improved the agent's project-wide `grep` searches by skipping symlinked files and directories to avoid duplicate matches. ([#68224](https://github.com/zed-industries/zed/pull/68224))
> …

### [v1.33.0](https://github.com/zed-industries/zed/releases/tag/v1.33.0)
<sub>2026-12-16 · 14d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved safeguards for prompts imported via `zed://agent`. Zed now collapses consecutive blank lines and requires you to scroll to the end of long prompts before sending them. ([#68235](https://github.com/zed-industries/zed/pull/68235))
> …

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 21d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 21d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 28d ago</sub>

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
| 2026-12-29 | [Preserve prompt prefixes when tools change on Anthropic and OpenAI (#…](https://github.com/zed-industries/zed/commit/a83ce67129ca2ba66addf5f5707cd2aa775f9f5b) | nathansobo |
| 2026-12-28 | [repl: Shrink image outputs to fit a narrow notebook or editor (#64349)](https://github.com/zed-industries/zed/commit/d86112499f2eb84b38d7641587cae3d9a2126b10) | harrywang |
| 2026-12-25 | [Switch Windows releases to Linux cross-compilation with Corgi (#68507)](https://github.com/zed-industries/zed/commit/653d9b9fb1201edc55902db5996e190e260f720c) | nathansobo |
| 2026-12-24 | [Include nested base keymaps in Corgi builds (#68522)](https://github.com/zed-industries/zed/commit/51241d4560e98778bbf56a645655652b45993e96) | nathansobo |
| 2026-12-23 | [remote: Accept SSH -L arguments in Connect New Server (#68005)](https://github.com/zed-industries/zed/commit/61d40031a8a0ff4e5ed3cdecdcdc406c4a4336c5) | dudeperf3ct |
| 2026-12-23 | [Select the Windows release builder without changing the default (#68506)](https://github.com/zed-industries/zed/commit/bc21df235e6a8e76420f0ec1ad9fc93d3cbd68bb) | nathansobo |
| 2026-12-23 | [Update ACP SDK to 5.10.0 (#68509)](https://github.com/zed-industries/zed/commit/d1bef1b40ccca70c10f9412689617d30fcd66cfd) | benbrandt |
| 2026-12-23 | [Rehearse Windows upgrades across all release channels (#68505)](https://github.com/zed-industries/zed/commit/62e2c49adb55cf69fb547fa6d0851c02a85ee44c) | nathansobo |
| 2026-12-23 | [Support prebuilt Windows binaries for each release channel (#68504)](https://github.com/zed-industries/zed/commit/1cf0a131d1ad194378a1ef5da57bb08919a82a0c) | nathansobo |
| 2026-12-23 | [vim: Add missing Helix `space-w` window operations (#63698)](https://github.com/zed-industries/zed/commit/c50266eb764b94ceef92e23f4bf52567f3e15ab8) | cmdr-chara |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
