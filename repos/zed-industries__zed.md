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
| ⭐ **Stars** | 96.2k |
| 🍴 **Forks** | 11.9k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/zed-industries/zed/issues) |
| 💻 **Languages** | Rust 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `text-editor` `zed` `gpui` `rust-lang` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2021-02-20 |
| 📦 **Latest release** | [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2) — 2026-11-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 550.6 MB |
| 🌐 **Website** | https://zed.dev |

## 📦 Recent releases

### [v1.30.2](https://github.com/zed-industries/zed/releases/tag/v1.30.2)
<sub>2026-11-25 · 6d ago</sub>

> This week's release includes reduced GPU usage across the app, a model picker for AI commit message generation in the Git Panel, a setting to hide the title bar, support for GPT-6.1 Terra, and faster scanning of large projects.
> **Features**
> **AI**
> - Added support for GPT-6.1 Terra to the OpenAI provider. ([#66659](https://github.com/zed-industries/zed/pull/66659); thanks [nymo](https://github.com/nymo))
> - Added keyboard navigation to the agent thread switcher (opened with `ctrl-tab` from the Agent Panel or Threads Sidebar): `up` / `down`, `ctrl-n` / `ctrl-p`, and `home` / `end` move the selection, as do `ctrl-up` / `ctrl-down` while `ctrl` is still held. ([#66951](https://github.com/zed-industries/zed/pull/66951); thanks [kinoute](https://github.com/kinoute))
> - Added support for the Extra High thinking effort level for Gemini 4 Hydrogen (`gemini-4-hydrogen`), which now defaults to High. ([#67011](https://github.com/zed-industries/zed/pull/67011); thanks [LorenzoBiassio](https://github.com/LorenzoBiassio))
> …

### [v1.31.0-pre](https://github.com/zed-industries/zed/releases/tag/v1.31.0-pre) _(pre-release)_
<sub>2026-11-25 · 6d ago</sub>

> This week's release includes thread-only choices for agent models, profiles, and thinking effort, an Ultrafast response speed for supported OpenAI models, global agent skills in remote projects, faster project scanning, and performance improvements to app layout and terminal rendering.
> **Features**
> **AI**
> - Added thread-only choices in the Zed Agent's model, profile, and thinking effort pickers. Use `cmd-enter` or `cmd-click` on macOS, or `ctrl-enter` or `ctrl-click` on Linux and Windows, to change the current thread without changing your defaults. ([#66869](https://github.com/zed-industries/zed/pull/66869))
> - Added an Ultrafast response speed option for supported OpenAI and ChatGPT Subscription models. ([#67184](https://github.com/zed-industries/zed/pull/67184))
> - Added support for global skills from the remote machine's `~/.agents/skills` in SSH, WSL, and dev container projects. ([#66767](https://github.com/zed-industries/zed/pull/66767))
> …

### [v1.30.2-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.2-pre) _(pre-release)_
<sub>2026-11-20 · 11d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67253](https://github.com/zed-industries/zed/pull/67253))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67188](https://github.com/zed-industries/zed/pull/67188))

### [v1.29.3](https://github.com/zed-industries/zed/releases/tag/v1.29.3)
<sub>2026-11-20 · 11d ago</sub>

> - Fixed prompt caching for reusable OpenAI system instructions on GPT-6.2 and later. ([#67252](https://github.com/zed-industries/zed/pull/67252))
> - Fixed Text Finder showing results from the previous query when a search found no matches. ([#67189](https://github.com/zed-industries/zed/pull/67189))

### [v1.30.1-pre](https://github.com/zed-industries/zed/releases/tag/v1.30.1-pre) _(pre-release)_
<sub>2026-11-18 · 13d ago</sub>

> - Added an official Snap package for Linux ([#67163](https://github.com/zed-industries/zed/pull/67163))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Fix the community PR board for popular PRs (100+) (#67715)](https://github.com/zed-industries/zed/commit/e09d1f018fca98faff8e8eb3c8beddf9d29e2231) | zelenenka |
| 2026-12-01 | [editor: Restore right-biased cursor movement for on-type formatting (…](https://github.com/zed-industries/zed/commit/c016feb790c1f1b4fa8a366d2ed5167b9e0876af) | SomeoneToIgnore |
| 2026-12-01 | [Update async-tar to 0.7 (#67708)](https://github.com/zed-industries/zed/commit/680376087671849ad3f9498fad9f7150fe39453f) | bennetbo |
| 2026-12-01 | [audio: Close output stream after idle timeout (#67705)](https://github.com/zed-industries/zed/commit/c7bb7fe2f8138f8c5fc4cd09a780833530aaea44) | reld |
| 2026-12-01 | [linux_sandbox: Generate synthetic IPv6 addrs (#67704)](https://github.com/zed-industries/zed/commit/a446e3572e436b9ddb355c2b71d82be81612817f) | cameron1024 |
| 2026-12-01 | [Respect indentation settings when organizing imports with vtsls (#67428)](https://github.com/zed-industries/zed/commit/788005751b11d03d95a8a60118bc964d22d49048) | cleissonom |
| 2026-12-01 | [Stop endless `call_hierarchy` prepare requests after server progress …](https://github.com/zed-industries/zed/commit/88ee8d15a145b630a6a671c5ac2d7ca9a95d2055) | SomeoneToIgnore |
| 2026-12-01 | [Fix inlay hints duplicating on language server restart (#67265)](https://github.com/zed-industries/zed/commit/1b88c16c8d6f57fb086ea5a19e833fea31e3df63) | SomeoneToIgnore |
| 2026-12-01 | [git_ui: Replace commit editor layout booleans with `CommitEditorLayou…](https://github.com/zed-industries/zed/commit/cdabdc59858ee53d939a3315bc8e0db899ee192d) | lingyaochu |
| 2026-12-01 | [gpui: Fix tooltip appearing over the wrong element after scrolling (#…](https://github.com/zed-industries/zed/commit/9393b686a1839ca6037d566d288865c9901a265f) | RawJat |

[See all commits ↗](https://github.com/zed-industries/zed/commits)

## ⬇️ Get it

```bash
git clone https://github.com/zed-industries/zed.git
```
