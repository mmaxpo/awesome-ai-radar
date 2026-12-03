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
| ⭐ **Stars** | 96.3k |
| 🍴 **Forks** | 12.0k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 551.3 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.31.0](https://github.com/zed-industries/zed/releases/tag/v1.31.0)
<sub>2026-12-02 · today</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.32.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.32.0-pre) _(pre-release)_
<sub>2026-12-02 · today</sub>

> This week's release includes a quick way to compare new themes with your current one as you browse the theme picker, a way to switch between staged and unstaged changes in a single-file Git diff, and performance improvements across the app, from more responsive editing and rendering to lower memory use in large projects.
> **Features**
> **Git**
> - Improved single-file diffs opened from the Git Panel to show staged or unstaged changes based on the selected section. The diff toolbar now has a picker for switching between uncommitted, unstaged, and staged changes. ([#61507](https://github.com/zed-industries/zed/pull/61507); thanks [ApplY3D](https://github.com/ApplY3D))
> - Improved scrolling performance with the Git blame gutter visible. ([#67574](https://github.com/zed-industries/zed/pull/67574); thanks [ptweezy](https://github.com/ptweezy))
> **Collaboration**
> …

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 7d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 7d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 12d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [editor: Keep hunk controls off the cursor line (#67752)](https://github.com/zed-industries/zed/commit/0ad6d70f1b520918cffe20dd1a4816a10a702023) | smitbarmase |
| 2026-12-02 | [task: Fix launch.json imports with trailing commas (#66816)](https://github.com/zed-industries/zed/commit/c991672024ecefcf99e9b6ac552e8b6a9eadf0be) | IbrahimKhan12 |
| 2026-12-02 | [remote: Detect a missing server binary when SSH reports exit status 0…](https://github.com/zed-industries/zed/commit/14f6074079fc621e2612dba255f17324be2c9761) | MarvinJWendt |
| 2026-12-02 | [gpui_apple: Reuse sized CTFonts across layout_line calls (#67600)](https://github.com/zed-industries/zed/commit/0c0ff0988182a63fdb393835503f442ad5b3f604) | mingo023 |
| 2026-12-02 | [Isolate Git panel list keybindings from picker input (#67695)](https://github.com/zed-industries/zed/commit/80d66a3b035207e37ec72aed8c86143bcddfd366) | Yugveer06 |
| 2026-12-02 | [git_ui: Show additional Git graph references when space permits (#66932)](https://github.com/zed-industries/zed/commit/27c23f82fff819c5084677e3a6c4fbd526b3c35c) | manavkdubey |
| 2026-12-02 | [tab_switcher: Fix open in active pane when file is opened in a multib…](https://github.com/zed-industries/zed/commit/aa63306ff9f090a8fe2c8c046a9c9b3462021629) | dinocosta |
| 2026-12-02 | [Retry ChatGPT Subscription model discovery after network failures (#6…](https://github.com/zed-industries/zed/commit/a95b361b224c3066dedbe6a08a55de2807076af7) | 0x12th |
| 2026-12-02 | [git: Fix blame for files in non-UTF-8 encodings (#66953)](https://github.com/zed-industries/zed/commit/1dc3387568519e65b46b550ce50ecdce9558037c) | dmytrodanilenkov |
| 2026-12-02 | [Add macOS Quick Look to the Project Panel (#67202)](https://github.com/zed-industries/zed/commit/ac5625d58169cdafb176c7f37427a89dbe6abd34) | nik-makarov |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
