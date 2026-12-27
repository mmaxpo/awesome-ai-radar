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
| 🐞 **Open issues + PRs** | [752](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 70% · TypeScript 29% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.26](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.26) — 2026-12-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 752.9 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@473e123ae3e1 (migration head: 20261227060100_routines_of_hired_team_experts). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.26](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.26) — 🚀 AutoGPT Platform v0.12.26
<sub>2026-12-27 · today</sub>

> **🧩 In this release**
> **Blocks and connections**
> Each of these works where its connection is set up. Otto can use them too.
> - **Outlook:** 15 blocks for mail and calendar, for work, school and personal Outlook.com accounts (#18582, @ntindle)
> - **Xero:** find, create and email invoices, and look up bills, contacts and payments (#18562, @ntindle)
> - **Square:** customers, items, payments, sales summaries and invoices. No block charges a card or refunds a payment (#18580, @ntindle)
> …

### [autogpt-platform-beta-v0.12.25](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.25) — 🚀 AutoGPT Platform v0.12.25
<sub>2026-12-26 · today</sub>

> **🧩 In this release**
> **Free trial**
> - **If your prepaid card is refused, you can start your trial with another card.** Trials don't accept prepaid cards. One paid through Link was only refused after checkout, and that used the trial up. Onboarding and billing now say why the card was refused and let you try again (#18725, @ntindle)
> ---
> **🛠️ For self-hosters and developers**
> - One small database change, which runs with the usual migrations. Trials that a prepaid card stopped before they began can be started again (#18725)
> …

### [autogpt-platform-beta-v0.12.24](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.24) — 🚀 AutoGPT Platform v0.12.24
<sub>2026-12-26 · yesterday</sub>

> **🧩 In this release**
> **Otto**
> - **A chat can work in several folders on your computer**, where the Local PC preview is turned on for you. Pick up to four when you start a chat with your own computer, and add or remove one later from the chat's folder badge. The first folder stays. Moving a file from one folder to another isn't possible yet (#18354, @BillSchumacher)
> - **Deleting a chat also deletes its saved session file.** The same goes for the chats of somebody who is removed from an organization or a team (#18610, @kcze)
> - When your inbox shows that you use QuickBooks or Zendesk, Otto can suggest connecting it, where that connection is set up (#18608, #18696, @ntindle)
> **API**
> …

### [autogpt-platform-beta-v0.12.23](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.23) — 🚀 AutoGPT Platform v0.12.23
<sub>2026-12-25 · yesterday</sub>

> **🧩 In this release**
> **Organizations and teams**
> - **A team's workflows can be run from Otto's page and an expert's page.** Their cards had no Run button and no details. A card whose workflow can't be loaded says so now (#18680, @ntindle)
> - Those pages show only the workflows, and the runs, of the organization and team you have open (#17714, @ULLAS-7)
> - An organization's picture is only ever one it uploaded itself (#17175, @HhH666-ux)
> **Otto and memory**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(backend/copilot): tell an open chat which workflows its team's ex…](https://github.com/Significant-Gravitas/AutoGPT/commit/de2c06ff11e5e180f18366ca4517dc7ace696444) | ntindle |
| 2026-12-27 | [feat(backend): add Kimi K3.2 Flash to the LLM catalog (#18682)](https://github.com/Significant-Gravitas/AutoGPT/commit/3cede7098b85ac41b049d801cf6614c2d3ecc458) | ntindle |
| 2026-12-27 | [fix(platform): refuse memory saves the provider would lose, and match…](https://github.com/Significant-Gravitas/AutoGPT/commit/ae604ad970529b98c696c147f86ea4b2fb103418) | ntindle |
| 2026-12-27 | [feat(backend/copilot): let Otto find and run tools behind gateway MCP…](https://github.com/Significant-Gravitas/AutoGPT/commit/c11443598a2974694fe8507b5d9c74e4660959df) | ntindle |
| 2026-12-27 | [fix(platform): keep the reason in a Local PC chat whose computer isn'…](https://github.com/Significant-Gravitas/AutoGPT/commit/182016ee8c0e301deab9d311d60eabc3d52f13a9) | ntindle |
| 2026-12-27 | [ci(platform): ping Alert at most once a week, and let the team ask fo…](https://github.com/Significant-Gravitas/AutoGPT/commit/ad5556a79474724c19f6461022a293b3a80b44a8) | ntindle |
| 2026-12-27 | [fix(backend/admin): count upcoming scheduled runs in each schedule's …](https://github.com/Significant-Gravitas/AutoGPT/commit/9dcef9344c75605846822c3144cd15fad6af2429) | haranishi |
| 2026-12-27 | [fix(copilot): keep a chat on someone's computer to the person who sta…](https://github.com/Significant-Gravitas/AutoGPT/commit/cacf2fed58b921c6320b3310075edf56ad57524a) | ntindle |
| 2026-12-27 | [fix(frontend): send signed-out visitors of the Files page to log in (…](https://github.com/Significant-Gravitas/AutoGPT/commit/1a0a9ef9c24abdf5c33fe3df877e20ac54fa6c02) | ntindle |
| 2026-12-27 | [feat(backend): let MCP clients share a run and stop sharing it (#18357)](https://github.com/Significant-Gravitas/AutoGPT/commit/939668439cad535920961a8ab06eaaff789725a2) | ntindle |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
