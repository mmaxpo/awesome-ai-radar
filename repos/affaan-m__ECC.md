# affaan-m/ECC

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/affaan-m/ECC)

> The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Agent harness optimization: skills, memory, security for Claude Code/Codex/Cursor |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 330.8k |
| 🍴 **Forks** | 48.2k |
| 🐞 **Open issues + PRs** | [313](https://github.com/affaan-m/ECC/issues) |
| 💻 **Languages** | JavaScript 76% · Python 11% · Rust 10% · Shell 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agents` `anthropic` `claude` `claude-code` `developer-tools` `llm` `mcp` `productivity` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v2.2.3](https://github.com/affaan-m/ECC/releases/tag/v2.2.3) — 2026-10-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 67.3 MB |
| 🌐 **Website** | https://ecc.tools |

## 📦 Recent releases

### [v2.2.3](https://github.com/affaan-m/ECC/releases/tag/v2.2.3)
<sub>2026-10-01 · 2mo ago</sub>

> **ECC 2.2.3**
> ECC 2.2.3 is a naming and release-reliability update. The project is called ECC
> everywhere it ships, starting with the `pi/core` profile, and the release
> workflow now waits long enough for npm to serve a freshly published version.
> **Naming**
> - `pi/core` no longer expands the project name: its README and the bundled
> …

### [v2.2.2](https://github.com/affaan-m/ECC/releases/tag/v2.2.2)
<sub>2026-09-30 · 2mo ago</sub>

> **ECC 2.2.2**
> ECC 2.2.2 adds `pi/core`, a curated Pi-native skills+prompts-only profile built for
> downstream packagers that mirror GitHub Releases, plus a set of packaging, memory,
> hooks, and Windows compatibility fixes.
> **Pi core profile**
> `pi/core/` is a self-contained package (`ecc-pi-core`) that downstream mirrors of the release
> …

### [v2.2.1](https://github.com/affaan-m/ECC/releases/tag/v2.2.1)
<sub>2026-09-08 · 3mo ago</sub>

> **ECC 2.2.1**
> ECC 2.2.1 is a bug and security patch for ECC 2.2. It keeps the published
> `v2.2.0` history immutable. These notes describe the prepared patch; publication
> and signing evidence are tracked separately in the release checklist.
> **Security and data protection**
> - GateGuard and governance capture recognize destructive PowerShell commands,
> …

### [v2.2.0](https://github.com/affaan-m/ECC/releases/tag/v2.2.0) — ECC 2.2.0: Guided Setup, Antigravity 2.0, and the Nasiko CLI Bridge
<sub>2026-08-28 · 4mo ago</sub>

> ECC 2.2 is here, led by one guided installer for Claude Code, Codex, and Kimi.
> It also adds native Antigravity 2.0 support and an experimental, opt-in Nasiko
> CLI lifecycle bridge.
> The release pipeline is stricter too: the exact npm archive must pass lifecycle
> tests on Linux, macOS, and Windows before `latest` moves.
> **One guided path into ECC**
> …

### [v2.1.0](https://github.com/affaan-m/ECC/releases/tag/v2.1.0) — ECC 2.1.0: Plan Canvas, Kimi Harness, and Self-Hosted Compute
<sub>2026-07-27 · 5mo ago</sub>

> **ECC 2.1.0: Plan Canvas, Kimi Harness, and Self-Hosted Compute**
> ECC 2.1 turns plan review into a visual loop and opens the harness to self-hosted models. Plan Canvas lets you review agent plans in the browser. Point at the part you mean instead of retyping it in chat. A new Kimi Code install target and a verified Itô GPU path make ECC + open-source models a first-class setup, backed by our public sponsors: Moonshot AI (Kimi), Itô, and Atlas Cloud.
> **Plan Canvas: review plans by pointing, not retyping**
> ![Plan Canvas demo: reviewing an ECC plan, attaching an annotation, chatting with the agent, and approving the plan](https://raw.githubusercontent.com/affaan-m/ECC/main/docs/releases/2.1.0/assets/ecc-plan-canvas-demo.gif)
> [Download the MP4 demo](https://raw.githubusercontent.com/affaan-m/ECC/main/docs/releases/2.1.0/assets/ecc-plan-canvas-demo.mp4)
> `/plan` ends with a confirm gate, and until now that review was a wall of markdown in the terminal. Now the agent opens the plan in a loopback-only browser canvas:
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(cli): expose mcp-inventory through ecc and publish it (#4486)](https://github.com/affaan-m/ECC/commit/1ac9ecb1785281ed310d049b8561e09f8df6888e) | GhaziTrueAlpha |
| 2026-12-28 | [build(deps): bump softprops/action-gh-release (#4578)](https://github.com/affaan-m/ECC/commit/7959e91ab49718f7e82f63915193404b93ea316a) | dependabot[bot] |
| 2026-12-23 | [fix(project-detect): count Symfony as a backend for fullstack project…](https://github.com/affaan-m/ECC/commit/88e768f5966094ce7ee163d205ce61c0a566ae31) | shoyann |
| 2026-12-23 | [fix(taste): read and write config, graph and concat files as UTF-8 (#…](https://github.com/affaan-m/ECC/commit/25f044221f7ee83d5f77d41b92592221516b4401) | Lupin133 |
| 2026-12-23 | [fix: accept UTF-8 BOM in Claude and OpenCode config readers (#4431)](https://github.com/affaan-m/ECC/commit/c2b761e6b59a08233e5fb8292a9ddd4cf64cbba2) | Akshat-Agrawal18 |
| 2026-12-23 | [fix(plan-canvas): keep step numbers after a blank line or code block …](https://github.com/affaan-m/ECC/commit/2e8a48d7ab4bd1335c076761c5ee8751ea46efc9) | ryrk1020 |
| 2026-12-23 | [fix(security-review): sync Supabase RLS column grants to mirrors and …](https://github.com/affaan-m/ECC/commit/457965dffa574fa6df5fd087dd51e48bd0d4fa30) | choisooha87 |
| 2026-12-23 | [fix(opencode): preserve nested dir paths and ..-prefixed filenames in…](https://github.com/affaan-m/ECC/commit/fb71ac273ddd59baddd127d96d90dc4b8381f7be) | vicim2020-source |
| 2026-12-23 | [fix(hooks): price 1h cache writes and current Claude models correctly…](https://github.com/affaan-m/ECC/commit/e742e243f7cd73ce93a1132b435853f3d35e076c) | uKeps |
| 2026-12-22 | [Merge pull request #4457 from affaan-m/maintainer/python-origin-console](https://github.com/affaan-m/ECC/commit/40de59afeb0e345d880c9847ee7e4abaf77a918e) | haelyra |

[See all commits ↗](https://github.com/affaan-m/ECC/commits)

## ⬇️ Get it

```bash
git clone https://github.com/affaan-m/ECC.git
```
