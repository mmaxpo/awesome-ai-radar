# Significant-Gravitas/AutoGPT

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Significant-Gravitas/AutoGPT)

> AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | The original autonomous-agent project, now an agent-building platform |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 188.8k |
| 🍴 **Forks** | 45.8k |
| 🐞 **Open issues + PRs** | [800](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 70% · TypeScript 28% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.29](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.29) — 2026-12-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 758.2 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.29](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.29) — 🚀 AutoGPT Platform v0.12.29
<sub>2026-12-30 · today</sub>

> **🛠️ For self-hosters and developers**
> - The backend now uses `pyarrow` 26.0.1. There are no database or configuration changes (#18913, @ntindle)
> ---
> **🎉 Thanks to our contributors**
> @ntindle
> **Full Changelog:** https://github.com/Significant-Gravitas/AutoGPT/compare/autogpt-platform-beta-v0.12.28...autogpt-platform-beta-v0.12.29
> …

### [autogpt-platform-beta-v0.12.28](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.28) — 🚀 AutoGPT Platform v0.12.28
<sub>2026-12-29 · today</sub>

> **🧩 In this release**
> **New connections and blocks**
> - **ShipStation:** see what needs shipping, compare carriers, buy a label, follow a package and check stock (#18734, @ntindle)
> - **Housecall Pro:** find and add customers, and work with jobs and invoices (#18733, @ntindle)
> - **CallRail:** calls with their transcripts, call summaries by source or campaign, forms and lead scoring (#18735, @ntindle)
> - **Dial** gives Otto and your experts a phone number for texts and calls. It asks before it messages, calls or spends (#18736, @GalDayan)
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@460c7fbf598f (migration head: 20261228120000_routine_permissions). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.27](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.27) — 🚀 AutoGPT Platform v0.12.27
<sub>2026-12-28 · 2d ago</sub>

> **🧩 In this release**
> **Organizations**
> For accounts that have organizations turned on:
> - **About your company.** An owner or admin writes what the company does, once, in the organization's settings. Otto and every expert read it from the first message of each chat there, so nobody has to explain it again. An organization's old description becomes this text, so have a look at yours. Chats that are already open learn of a change with your next message (#18766, #18781, @ntindle)
> Where approvals are enforced too:
> - **A team's expert can do work on a schedule.** Whoever manages the team's experts sets up a routine and picks which of the team's connections it may use. A run reads, does research and writes its result. It sends, posts and changes nothing, and once it has read from one of the team's accounts, the web is closed to it (#18760, #18773, #18774, @ntindle)
> …

### [autogpt-platform-beta-v0.12.26](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.26) — 🚀 AutoGPT Platform v0.12.26
<sub>2026-12-27 · 3d ago</sub>

> **🧩 In this release**
> **Blocks and connections**
> Each of these works where its connection is set up. Otto can use them too.
> - **Outlook:** 15 blocks for mail and calendar, for work, school and personal Outlook.com accounts (#18582, @ntindle)
> - **Xero:** find, create and email invoices, and look up bills, contacts and payments (#18562, @ntindle)
> - **Square:** customers, items, payments, sales summaries and invoices. No block charges a card or refunds a payment (#18580, @ntindle)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore(backend/deps): upgrade pyarrow to 26.0.1 (hotfix) (#18913)](https://github.com/Significant-Gravitas/AutoGPT/commit/5b8cc8d9cd4cf7f6c5c0a873c37732f96e1d6bcd) | ntindle |
| 2026-12-29 | [feat(backend): count the workspaces that use the chat bot in PostHog …](https://github.com/Significant-Gravitas/AutoGPT/commit/811190b43e88b0ae569a9be0b2548264ed047268) | ntindle |
| 2026-12-29 | [feat(platform): add Dial to the MCP catalog (#18736)](https://github.com/Significant-Gravitas/AutoGPT/commit/20a550ac644952d534d819d0c72737e4c608dc0c) | GalDayan |
| 2026-12-29 | [fix(blocks): follow-ups for the CallRail, ShipStation, Housecall Pro,…](https://github.com/Significant-Gravitas/AutoGPT/commit/e5054dfb159fc94145431d194dd15b7831d8555c) | ntindle |
| 2026-12-29 | [feat(platform): lay out Otto's panel in the mobile app like an expert…](https://github.com/Significant-Gravitas/AutoGPT/commit/b796bf510bbb6a1a5d79a571b3a8db0872f5230b) | 0xlluis |
| 2026-12-29 | [fix(blocks): download AgentMail attachment from download_url instead …](https://github.com/Significant-Gravitas/AutoGPT/commit/ddb7e81410de2142111926be6b0af7c32f93a582) | wangentong50-cmyk |
| 2026-12-29 | [feat(blocks): add CallRail calls, call summary, forms and lead scorin…](https://github.com/Significant-Gravitas/AutoGPT/commit/eaf8d2ae4ceb34ae3711e1e1501a2d2f9119d9ec) | ntindle |
| 2026-12-29 | [docs(platform): routines and reminders (#17923)](https://github.com/Significant-Gravitas/AutoGPT/commit/80122bbf9b38c75f41afc9efd0f5c1819d13e012) | ntindle |
| 2026-12-29 | [feat(blocks): add ShipStation for shipping rates, labels, tracking an…](https://github.com/Significant-Gravitas/AutoGPT/commit/44d2fb0d550ea56370e314f5a5191c995c43b5cb) | ntindle |
| 2026-12-29 | [fix(backend): report media URLs the server rejects as bad input, not …](https://github.com/Significant-Gravitas/AutoGPT/commit/24c0b25054b53c5115927f4503dd555c1f0be9dd) | sahil-mangla |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
