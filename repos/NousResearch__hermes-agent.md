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
| ⭐ **Stars** | 266.7k |
| 🍴 **Forks** | 60.5k |
| 🐞 **Open issues + PRs** | [55.0k](https://github.com/NousResearch/hermes-agent/issues) |
| 💻 **Languages** | Python 73% · TypeScript 24% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agent` `ai-agents` `llm` `anthropic` `chatgpt` `claude` `claude-code` `codex` `hermes` `hermes-agent` `nous-research` `openai` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2025-07-22 |
| 📦 **Latest release** | [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1534.7 MB |
| 🌐 **Website** | https://hermes-agent.nousresearch.com |

## 📦 Recent releases

### [canary.20261128T064458Z-v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5) — Hermes Agent canary canary.20261128T064458Z-v0.23.5 _(pre-release)_
<sub>2026-11-28 · today</sub>

> **Hermes Agent v0.23.5+canary.20261128T064458Z (canary.20261128T064458Z-v0.23.5)**
> **Release Date:** November 28, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5) — Hermes Agent v0.23.5
<sub>2026-11-28 · today</sub>

> **Hermes Agent v0.23.5**
> **Release Date:** November 27, 2026
> > Patch release. This tag rolls up the ~338 PRs merged since v0.23.4 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.
> **About this release**
> Measured at commit `a428f5344f77`, the window since v0.23.4 contains **1,262 non-merge commits** across **1,146 changed files** (+57,989 / −5,346), **338 merged PRs** and **92 closed issues**.
> Also in the window, undocumented here on purpose: the CLI and TUI support the OSC 7577 program resume protocol, idle gateway chats compact in the background on every route, `read_file` tails with a negative offset and lists directories, `search_files` says when a content search is the whole answer, a bounded default-plugins preflight before the local gateway starts (Desktop, Docker and CLI), plugin OAuth entries that can pin their redirect URI, the Solstice provider moved to the stateless Interactions API, new plugin API surfaces (turn origin, how a session was created, cron scheduling, gateway silence helpers), the dashboard's "your dashboard is moving" notice, raw arrow keys working in the sessions and plugins pickers, and a long series of fixes that keep plugin work bound to the right profile when a profile is renamed, moved or removed.
> …

### [canary.20261125T064800Z-v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261125T064800Z-v0.23.4) — Hermes Agent canary canary.20261125T064800Z-v0.23.4 _(pre-release)_
<sub>2026-11-25 · 3d ago</sub>

> **Hermes Agent v0.23.4+canary.20261125T064800Z (canary.20261125T064800Z-v0.23.4)**
> **Release Date:** November 25, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

### [v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4) — Hermes Agent v0.23.4
<sub>2026-11-24 · 4d ago</sub>

> **Hermes Agent v0.23.4**
> **Release Date:** November 23, 2026
> > Patch release. This tag rolls up the ~229 PRs merged since v0.23.3 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0.
> **About this release**
> Measured at commit `8fc03744473`, the window since v0.23.3 contains **1,122 non-merge commits** across **1,316 changed files** (+96,873 / −6,703), **229 merged PRs** and **281 closed issues**.
> Also in the window, undocumented here on purpose: Gemini 4 Hydrogen, Neon and Carbon on Nous Portal, OpenRouter and Vertex, `hermes gateway migrate --backends` to move an old serve/dashboard backend onto the gateway (with a System page card in the dashboard), `hermes plugins config` to edit a plugin's settings from the terminal, approval cards in Desktop for a sandbox's folder and site requests, gateway clients announcing who they are so plugins can see which client sent a turn, a long run of Desktop streaming and transcript performance work, a retryable indicator for slow profile switches, `hermes dashboard password` without a TTY prompt, configurable skill index description length (`skills.index_desc_limit`), managed-scope config honored by security and URL-safety reads, and a large batch of new plugin-catalog entries.
> …

### [canary.20261124T064706Z-v0.23.3](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261124T064706Z-v0.23.3) — Hermes Agent canary canary.20261124T064706Z-v0.23.3 _(pre-release)_
<sub>2026-11-24 · 4d ago</sub>

> **Hermes Agent v0.23.3+canary.20261124T064706Z (canary.20261124T064706Z-v0.23.3)**
> **Release Date:** November 24, 2026
> **Downloads**
> **Hermes Desktop**
> | OS | Architecture | Download |
> |---|---|---|
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [fix(pm): the plugin walk stays import-light, and a path names a tree …](https://github.com/NousResearch/hermes-agent/commit/9c601008f68e6ff00f1e958cb26d82908bc303d5) | teknium1 |
| 2026-11-28 | [fix(pm,plugins): PM walks the plugins dir as discovery does, and an e…](https://github.com/NousResearch/hermes-agent/commit/9df038b6a49d5e8311b10f9f2cbf7c8142dbabe1) | teknium1 |
| 2026-11-28 | [fix(cron,gateway): one normalized view of saved platform blocks for r…](https://github.com/NousResearch/hermes-agent/commit/8cc44bc4ee43011a3c794b6bfc3338348d968186) | teknium1 |
| 2026-11-28 | [fix(plugins,pm): one plugin-identity rule for every plugins.enabled/d…](https://github.com/NousResearch/hermes-agent/commit/f635673e49c632b0a20788f51cbcfe5618264849) | teknium1 |
| 2026-11-28 | [test(docker): the docker suite never fetches catalog plugins at boot](https://github.com/NousResearch/hermes-agent/commit/374a44e1eed46f4a1518471e4727d1af4ef33412) | teknium1 |
| 2026-11-28 | [test: answer review — the pending rescan is read from identify, the c…](https://github.com/NousResearch/hermes-agent/commit/ecad8901fc3b223ee50f07f0acdcd6321a725b26) | teknium1 |
| 2026-11-28 | [test: hermes_child_env carries only the lazy-install opt-out, not the…](https://github.com/NousResearch/hermes-agent/commit/14fd9516bd02cb5ba18ce6f8ba4aaf177103c33a) | teknium1 |
| 2026-11-28 | [test: the remaining rebuilt child envs go through hermes_child_env too](https://github.com/NousResearch/hermes-agent/commit/0a4be36139682eff404878b10b6566074885e61e) | teknium1 |
| 2026-11-28 | [test(worker): a failed script-only cron probe names its (success, doc…](https://github.com/NousResearch/hermes-agent/commit/bdd2e8c7ee33aa3a6cff4d2f3020caf96a6c2447) | teknium1 |
| 2026-11-28 | [test: hermes_child_env's contract — a scrubbed child keeps the suite …](https://github.com/NousResearch/hermes-agent/commit/3309050b5de6bd2ecde3f419abd903be88994d53) | teknium1 |

[See all commits ↗](https://github.com/NousResearch/hermes-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NousResearch/hermes-agent.git
```
