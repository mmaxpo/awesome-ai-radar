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
| ⭐ **Stars** | 96.9k |
| 🍴 **Forks** | 12.1k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 556.4 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.32.0](https://github.com/zed-industries/zed/releases/tag/v1.32.0)
<sub>2026-12-09 · 5d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes without opening a new tab. ([#61507](https://github.com/zed-industries/zed/pull/61507), [#67661](https://github.com/zed-industries/zed/pull/67661); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.33.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.33.0-pre) _(pre-release)_
<sub>2026-12-09 · 5d ago</sub>

> This week's release adds experimental controls for when Zed can automatically download npm packages and run npm commands. It also includes macOS Quick Look in the Project Panel, a way to open terminal output in an editor tab, support for more Mermaid diagrams in Markdown preview, and faster editing in multibuffers.
> **Features**
> **AI**
> - Added the `agent.terminal_output_limit_bytes` setting to control how much output the agent's terminal tool returns. ([#62956](https://github.com/zed-industries/zed/pull/62956); thanks [lepalepa](https://github.com/lepalepa))
> - Added the `agents sidebar: import threads` command to open the agent thread import dialog. ([#67781](https://github.com/zed-industries/zed/pull/67781); thanks [seongheum-choi](https://github.com/seongheum-choi))
> - Improved performance while inline assists stream changes that replace existing lines. ([#67832](https://github.com/zed-industries/zed/pull/67832); thanks [ptweezy](https://github.com/ptweezy))
> …

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 12d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 12d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 19d ago</sub>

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
| 2026-12-14 | [sandbox_linux: Broker futimens and legacy utime syscalls (#68244)](https://github.com/zed-industries/zed/commit/635c316ad0416d98d06e4d6f2262bb8b85fc6e43) | kubkon |
| 2026-12-14 | [sidebar: Show the full thread title in a tooltip on hover (#67909)](https://github.com/zed-industries/zed/commit/890f6d5bb5294ecccbaa0967872fcda7afa15a80) | Sheape |
| 2026-12-14 | [collab: Reject requests from guests to restore trashed entries (#68095)](https://github.com/zed-industries/zed/commit/75db2194d57508d9feedd6ecba76f6349dc26360) | dinocosta |
| 2026-12-14 | [rpc: Bound RPC message decompression (#68237)](https://github.com/zed-industries/zed/commit/b30d01564ebc2dc6bdd6811d83fbe847e53d4289) | MrSubidubi |
| 2026-12-14 | [Bump gpui to latest (#68187)](https://github.com/zed-industries/zed/commit/8effd6096fada62fd9016ede0fda52918dbc1265) | SomeoneToIgnore |
| 2026-12-14 | [Move screen capture from GPUI into a Zed crate (#68151)](https://github.com/zed-industries/zed/commit/daca364c57608774074806fa17312c4aa4163a23) | Veykril |
| 2026-12-14 | [Handle fonts without a lowercase m glyph (#68189)](https://github.com/zed-industries/zed/commit/f02543d50dbbe430514cdde20d29979d2af93af5) | Veykril |
| 2026-12-14 | [language_models: Update OpenAI models (#68107)](https://github.com/zed-industries/zed/commit/ac62a72ccaca2d3f70a52c56cfb4929ab128dc03) | dinocosta |
| 2026-12-14 | [remote: Stage Unix remote commands over RPC instead of launcher argv …](https://github.com/zed-industries/zed/commit/142e32cc8affac66a028902c76e6fd3d2fcb2740) | SomeoneToIgnore |
| 2026-12-14 | [agent_ui: Extract shared registry UI components from the ACP registry…](https://github.com/zed-industries/zed/commit/b1984ab992c2821bbb820698257427d582f7b727) | benbrandt |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
