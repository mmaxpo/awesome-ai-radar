# NousResearch/hermes-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NousResearch/hermes-agent)

> The agent that grows with you

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | TCOS |
| **Why it's worth a look** | Self-improving agent that grows with you — huge community |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 266.9k |
| 🍴 **Forks** | 60.6k |
| 🐞 **Open issues + PRs** | [54.5k](https://github.com/NousResearch/hermes-agent/issues) |
| 💻 **Languages** | Python 73% · TypeScript 24% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agent` `ai-agents` `llm` `anthropic` `chatgpt` `claude` `claude-code` `codex` `hermes` `hermes-agent` `nous-research` `openai` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-07-22 |
| 📦 **Latest release** | [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1545.6 MB |
| 🌐 **Website** | https://hermes-agent.nousresearch.com |

## 📦 Recent releases

### [canary.20261129T064533Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261129T064533Z-v0.23.5) — Hermes Agent canary canary.20261129T064533Z-v0.23.5 _(pre-release)_
<sub>2026-11-29 · today</sub>

> **Hermes Agent v0.23.5+canary.20261129T064533Z (canary.20261129T064533Z-v0.23.5)**
> **Release Date:** November 29, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [canary.20261128T064458Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5) — Hermes Agent canary canary.20261128T064458Z-v0.23.5 _(pre-release)_
<sub>2026-11-28 · yesterday</sub>

> **Hermes Agent v0.23.5+canary.20261128T064458Z (canary.20261128T064458Z-v0.23.5)**
> **Release Date:** November 28, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) — Hermes Agent v0.23.5
<sub>2026-11-28 · yesterday</sub>

> **Hermes Agent v0.23.5**
> **Release Date:** November 27, 2026
> > Patch release. This tag rolls up the ~338 PRs merged since v0.23.4 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.
> **About this release**
> Measured at commit `a428f5344f77`, the window since v0.23.4 contains **1,262 non-merge commits** across **1,146 changed files** (+57,989 / −5,346), **338 merged PRs** and **92 closed issues**.
> Also in the window, undocumented here on purpose: the CLI and TUI support the OSC 7577 program resume protocol, idle gateway chats compact in the background on every route, `read_file` tails with a negative offset and lists directories, `search_files` says when a content search is the whole answer, a bounded default-plugins preflight before the local gateway starts (Desktop, Docker and CLI), plugin OAuth entries that can pin their redirect URI, the Solstice provider moved to the stateless Interactions API, new plugin API surfaces (turn origin, how a session was created, cron scheduling, gateway silence helpers), the dashboard's "your dashboard is moving" notice, raw arrow keys working in the sessions and plugins pickers, and a long series of fixes that keep plugin work bound to the right profile when a profile is renamed, moved or removed.
> …

### [canary.20261125T064800Z-v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261125T064800Z-v0.23.4) — Hermes Agent canary canary.20261125T064800Z-v0.23.4 _(pre-release)_
<sub>2026-11-25 · 4d ago</sub>

> **Hermes Agent v0.23.4+canary.20261125T064800Z (canary.20261125T064800Z-v0.23.4)**
> **Release Date:** November 25, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4) — Hermes Agent v0.23.4
<sub>2026-11-24 · 5d ago</sub>

> **Hermes Agent v0.23.4**
> **Release Date:** November 23, 2026
> > Patch release. This tag rolls up the ~229 PRs merged since v0.23.3 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.
> **About this release**
> Measured at commit `8fc03744473`, the window since v0.23.3 contains **1,122 non-merge commits** across **1,316 changed files** (+96,873 / −6,703), **229 merged PRs** and **281 closed issues**.
> Also in the window, undocumented here on purpose: Gemini 4 Hydrogen, Neon and Carbon on Nous Portal, OpenRouter and Vertex, `hermes gateway migrate --backends` to move an old serve/dashboard backend onto the gateway (with a System page card in the dashboard), `hermes plugins config` to edit a plugin's settings from the terminal, approval cards in Desktop for a sandbox's folder and site requests, gateway clients announcing who they are so plugins can see which client sent a turn, a long run of Desktop streaming and transcript performance work, a retryable indicator for slow profile switches, `hermes dashboard password` without a TTY prompt, configurable skill index description length (`skills.index_desc_limit`), managed-scope config honored by security and URL-safety reads, and a large batch of new plugin-catalog entries.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [chore(plugin-catalog): bump kiwi-shopping to v1.3.2 (pin @harrylabsj/…](https://github.com/NousResearch/hermes-agent/commit/4b8866474cc77db7ae114af514ef0f7bf4fac236) | harrylabsj |
| 2026-11-29 | [test(slack): /hermes heartbeat/hb/proactive stays the retired command…](https://github.com/NousResearch/hermes-agent/commit/0e389af6fa8095b2da4e2e948271154f8eced678) | teknium1 |
| 2026-11-29 | [fix(loop): a stopped or replaced loop drops its queued tick; claim th…](https://github.com/NousResearch/hermes-agent/commit/e07b5baf3f4dba3069ad1bcae91c0a2f921361a6) | teknium1 |
| 2026-11-29 | [fix(loop): look up a queued tick across a local /new reset (admission…](https://github.com/NousResearch/hermes-agent/commit/42e2ed2bbe5f3ef9faaee325dd21384f0d7cd429) | teknium1 |
| 2026-11-29 | [refactor(loop): split the queued-turn naming and release out of the w…](https://github.com/NousResearch/hermes-agent/commit/403ce80635bbaeb5daa1649234ea5e4f8f8122fe) | teknium1 |
| 2026-11-29 | [fix(loop): one owner for a queued tick's turn id; release a queued ti…](https://github.com/NousResearch/hermes-agent/commit/c06e6e9e8d7d043bcbd995ff5b90c35b798ad0e7) | teknium1 |
| 2026-11-29 | [fix(loop): a tick queued behind a running reply is completed only by …](https://github.com/NousResearch/hermes-agent/commit/bbafecc72686871b67a3ee584f4788622ac7f430) | teknium1 |
| 2026-11-29 | [fix(loop): idle loop ticks read nothing off the handed state; saved-h…](https://github.com/NousResearch/hermes-agent/commit/f5a69f5c94db41892884fec42dd276520e79121e) | teknium1 |
| 2026-11-29 | [feat(loop): /loop --forever and --later; interval loops queue behind …](https://github.com/NousResearch/hermes-agent/commit/78813861777ed1f5b8f7fdc3541b0e6c41de5c4f) | teknium1 |
| 2026-11-29 | [fix(slash): restricted help drops folded hint parts the registry owns](https://github.com/NousResearch/hermes-agent/commit/34693d62df601d399c7de5c9d18ccd437bd7f319) | teknium1 |

[See all commits ↗](https://github.com/NousResearch/hermes-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NousResearch/hermes-agent.git
```
