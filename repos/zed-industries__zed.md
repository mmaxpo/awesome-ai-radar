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
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 552.9 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · 5d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · 5d ago</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 11d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 11d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 17d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [gpui_macos: End IME composition on mouse down (#67975)](https://github.com/zed-industries/zed/commit/fb4fcc2084f0fe9015d68f2abac6b162c85bfd93) | Veykril |
| 2026-12-07 | [Restore public system Node discovery (#67979)](https://github.com/zed-industries/zed/commit/a0ff17c7fc123215fd9d2af191ba678755f99ffe) | benbrandt |
| 2026-12-07 | [gpui_wgpu: Use the wgpu and Naga 31.0.1 releases (#67966)](https://github.com/zed-industries/zed/commit/283998a867daa1bb5b817221de6c6e1105d5a1c2) | benbrandt |
| 2026-12-07 | [gpui: Add per-window glyph cache (#67917)](https://github.com/zed-industries/zed/commit/1734436932805c50e79f7961661ca4add705f3ab) | Anthony-Eid |
| 2026-12-07 | [Render all Mermaid diagram families with the editor theme (#67920)](https://github.com/zed-industries/zed/commit/ee81223d903a756a4b815a463bfc27bc18a0c9bd) | maruschin |
| 2026-12-07 | [Use the oo7 0.7 release for Linux credentials (#67960)](https://github.com/zed-industries/zed/commit/5c1065061f35ed3761fcc1338fbad0a07047aa9d) | benbrandt |
| 2026-12-07 | [Use the async-task 4.8 release (#67955)](https://github.com/zed-industries/zed/commit/7cf61283a2e82ae62502233bb95b206b18eea586) | benbrandt |
| 2026-12-07 | [tests: Ignore tabs_separate_rows_and_keep_footer_visible test in rele…](https://github.com/zed-industries/zed/commit/0b4d57c2d5c9dc3a57c4200ad9a203ceb19db469) | schembriaiden |
| 2026-12-07 | [Drop the local scratch crate patch (#67965)](https://github.com/zed-industries/zed/commit/a17a89be9de583ff59e6ef603d7a3d3e411f6df9) | benbrandt |
| 2026-12-07 | [Fix centered number field overflow (#60933)](https://github.com/zed-industries/zed/commit/02ca32e83cf35cf412dba615b9de773c137c7ae7) | saberoueslati |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
