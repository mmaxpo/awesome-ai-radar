# sandbox-quantum/switch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/sandbox-quantum/switch)

> Open-source AI teammates in Slack, Teams, Discord, Telegram and Mattermost. Bring Claude Code, Codex, Gemini (Antigravity), Cursor, GitHub Copilot or your own agent on any model, and connect them to GitHub, Jira, Notion, Linear, Google Workspace and more. Self-hosted multi-agent orchestration with MCP.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Self-hosted coding agents inside Slack, Teams or Discord |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 5.3k |
| 🍴 **Forks** | 431 |
| 🐞 **Open issues + PRs** | [592](https://github.com/sandbox-quantum/switch/issues) |
| 💻 **Languages** | Python 56% · TypeScript 43% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agent-orchestration` `ai-agents` `discord` `mcp` `microsoft-teams` `multi-agent` `slack` `chatops` `langchain` `open-source` `openai` `self-hosted` `anthropic` `claude-code` `codex` `cursor` `gemini` `github-copilot` `llm` `telegram` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-07-16 |
| 📦 **Latest release** | [switch-console-v0.42.1](https://github.com/sandbox-quantum/switch/releases/tag/switch-console-v0.42.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.0 MB |
| 🌐 **Website** | https://www.switchagents.ai |

## 📦 Recent releases

### [switch-console-v0.42.1](https://github.com/sandbox-quantum/switch/releases/tag/switch-console-v0.42.1) — Switch Console 0.42.1
<sub>2026-12-09 · today</sub>

> **What's Changed**
> - **Switch chats draw agents' rich cards** (with working buttons)
> - **Anyone in a chat can add** agents and people; removing stays manager-only
> - **Rooms and workspaces you're not in are hidden** across the sidebar, Rooms page, agent rooms and the workspace switcher
> - **switch-buddy setup hands off on Microsoft Teams** (code/tables rendered, delivery notices)
> - On **Switch Cloud**, an agent stops answering once its provider login is removed
> …

### [switch-agent-controller-v0.33.4-dev.897.g3fa0100](https://github.com/sandbox-quantum/switch/releases/tag/switch-agent-controller-v0.33.4-dev.897.g3fa0100) — switch-agent-controller 0.33.4-dev.897.g3fa0100 (dev build of main) _(pre-release)_
<sub>2026-12-09 · today</sub>

> The Switch agent controller built from main at 3fa010033a922e2a94ffca1125f5d162e8bcbdb0, for the dev environment, whose controllers update to it on their own. Not for installing by hand; switch-dev-cleanup prunes it.
>   SHA-256: `3cac4e7329d1e0f58c6aa58898d45eeb5182c4570d7c76cd5d386a1b841d6dfa`

### [switch-v0.33.3](https://github.com/sandbox-quantum/switch/releases/tag/switch-v0.33.3) — switch-core 0.33.3
<sub>2026-12-09 · today</sub>

> **What's Changed**
> - **Microsoft Teams live-run fixes** — says when a post doesn't arrive, renders code blocks and tables, hands off from Welcome!, and the rest of the Teams findings
> - **Rooms you're not in are hidden**, and **email confirmation is asked only on Switch Cloud**
> See the `## switch-core` section of CHANGELOG.md for detail.
> **Contributors:** @amaudruz · @christian-mcdermott
> **Full changelog:** https://github.com/sandbox-quantum/switch/compare/switch-v0.33.2...switch-v0.33.3

### [switch-agent-controller-v0.33.3](https://github.com/sandbox-quantum/switch/releases/tag/switch-agent-controller-v0.33.3) — switch-agent-controller 0.33.3
<sub>2026-12-09 · today</sub>

> The Switch agent controller 0.33.3, released with Switch 0.33.3, for running managed agents on your own Linux or macOS machines.
> SHA-256: `ec868fc5844542eb8dc220b9d8fa24ceb118ad459ee3976095fe34796f59de4b`
> Install (Node 22.13 or later) with `install.sh`, which checks the package's signature (`switch-agent-controller-0.33.3.tgz.sig`) before installing it. Then enroll with a code from the Devices page and run `switch-agent-controller install-service`. A controller connected to Switch 0.33.3 updates to this release on its own once it is idle.

### [switch-agent-controller-v0.33.3-dev.895.g0dc510f](https://github.com/sandbox-quantum/switch/releases/tag/switch-agent-controller-v0.33.3-dev.895.g0dc510f) — switch-agent-controller 0.33.3-dev.895.g0dc510f (dev build of main) _(pre-release)_
<sub>2026-12-09 · today</sub>

> The Switch agent controller built from main at 0dc510f711a4473e0f8b47939dc32241261429cd, for the dev environment, whose controllers update to it on their own. Not for installing by hand; switch-dev-cleanup prunes it.
>   SHA-256: `2bfffdf96662ef132d2543cf51dc8095052a01e697cb7504fd40784f6e2a9c92`

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Restart onto a new login at once when the agent had none, and say Che…](https://github.com/sandbox-quantum/switch/commit/f4c97ee4e119a3946c95b03bba382adc26caecd6) | simonflk-sb |
| 2026-12-09 | [chore(release): Switch Console 0.42.1 (#2654)](https://github.com/sandbox-quantum/switch/commit/3fa010033a922e2a94ffca1125f5d162e8bcbdb0) | amaudruz |
| 2026-12-09 | [chore(release): switch-core 0.33.3 (#2653)](https://github.com/sandbox-quantum/switch/commit/0dc510f711a4473e0f8b47939dc32241261429cd) | amaudruz |
| 2026-12-09 | [Switch chats draw agents' cards; anyone in a chat can add; hide rooms…](https://github.com/sandbox-quantum/switch/commit/5fa4cd6d99927188ac37f1bef179465ef281302b) | amaudruz |
| 2026-12-09 | [Teams: say when a post doesn't arrive, render code and tables, hand o…](https://github.com/sandbox-quantum/switch/commit/9d0579c7f0286b0364f7af01dbcaf8b238ce2c2d) | christian-mcdermott |
| 2026-12-09 | [README: tighter tagline and feature bullets (#2643)](https://github.com/sandbox-quantum/switch/commit/dab354e57c04af231e7f4b1c24c14e9db51a2b5a) | amaudruz |
| 2026-12-08 | [chore(release): switch-core 0.33.2 (#2645)](https://github.com/sandbox-quantum/switch/commit/aae0cc79ef886a1d58af499d3ac660d4df39ff22) | amaudruz |
| 2026-12-08 | [Chats lists only your own agents (#2644)](https://github.com/sandbox-quantum/switch/commit/bfe5ae390968dcc72964beceee145ea6ddc6d0a0) | amaudruz |
| 2026-12-08 | [chore(release): switch-core 0.33.1 (#2640)](https://github.com/sandbox-quantum/switch/commit/b68556bf67c084c9ac8dc920df3695eb1b1574b7) | amaudruz |
| 2026-12-08 | [Give a Stripe grant a Read or Write level that Switch enforces (#2639)](https://github.com/sandbox-quantum/switch/commit/498e6cd774b22fde01e1b5aeb221fb46da2ff45f) | lbangalosbt |

[See all commits ↗](https://github.com/sandbox-quantum/switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/sandbox-quantum/switch.git
```
