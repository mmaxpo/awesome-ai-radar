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
| ⭐ **Stars** | 188.7k |
| 🍴 **Forks** | 45.8k |
| 🐞 **Open issues + PRs** | [760](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 29% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.24](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.24) — 2026-12-26 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 752.0 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.24](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.24) — 🚀 AutoGPT Platform v0.12.24
<sub>2026-12-26 · today</sub>

> **🧩 In this release**
> **Otto**
> - **A chat can work in several folders on your computer**, where the Local PC preview is turned on for you. Pick up to four when you start a chat with your own computer, and add or remove one later from the chat's folder badge. The first folder stays. Moving a file from one folder to another isn't possible yet (#18354, @BillSchumacher)
> - **Deleting a chat also deletes its saved session file.** The same goes for the chats of somebody who is removed from an organization or a team (#18610, @kcze)
> - When your inbox shows that you use QuickBooks or Zendesk, Otto can suggest connecting it, where that connection is set up (#18608, #18696, @ntindle)
> **API**
> …

### [autogpt-platform-beta-v0.12.23](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.23) — 🚀 AutoGPT Platform v0.12.23
<sub>2026-12-25 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - **A team's workflows can be run from Otto's page and an expert's page.** Their cards had no Run button and no details. A card whose workflow can't be loaded says so now (#18680, @ntindle)
> - Those pages show only the workflows, and the runs, of the organization and team you have open (#17714, @ULLAS-7)
> - An organization's picture is only ever one it uploaded itself (#17175, @HhH666-ux)
> **Otto and memory**
> …

### [autogpt-platform-beta-v0.12.22](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.22) — 🚀 AutoGPT Platform v0.12.22
<sub>2026-12-25 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - **A run that waited for a review keeps the "ask me first" setting it started with.** Switching it off in the meantime no longer lets the rest of that run go on without asking; switching it on counts when the run continues. In a team, a workflow inside another one now follows the team's setting (#18666, @ntindle)
> - **Older versions of a team's workflow can be run and scheduled now**, by everybody who may run the workflow. So can a workflow the team has archived: archiving hides it, it doesn't take it away (#18672, @ntindle)
> - Presets and triggers can be made for an older version of a team's workflow, too (#18674, @ntindle)
> - Saving a workflow's settings changes them for all its versions at once, or not at all, also when two people save at the same moment (#18663, @ntindle)
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@18ce122c5d88 (migration head: 20261225120000_run_human_in_the_loop_safe_mode). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.21](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.21) — 🚀 AutoGPT Platform v0.12.21
<sub>2026-12-25 · yesterday</sub>

> **🧩 In this release**
> **Organizations and teams**
> - When a team's library has a workflow more than once, the right one is used: your own first, then the team's. Saving a change to a team's workflow no longer fails when you also have it in your own library (#18655, @ntindle)
> - Asking Otto to run a marketplace workflow that a teammate already added works now: you get it in your own library (#18655, @ntindle)
> - **"Ask me first" on a workflow holds for every version of it, and a team's setting counts for its members.** If a team switched it off for a workflow, that now also counts for members who don't have the workflow in their own library (#18655, @ntindle)
> **Otto and AutoPilot**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(backend): delete a chat's Otto session file with the chat (#18610)](https://github.com/Significant-Gravitas/AutoGPT/commit/b609ffe4f9abbab9ab34183fecfb71715ccf090f) | kcze |
| 2026-12-26 | [fix(platform/copilot): keep a login that stops working in the swap an…](https://github.com/Significant-Gravitas/AutoGPT/commit/5702700adcdbd391c4bd911d178db80ded10f0d7) | ntindle |
| 2026-12-26 | [fix(backend): stop the QuickBooks document pattern backtracking on lo…](https://github.com/Significant-Gravitas/AutoGPT/commit/a2096d5faca1d9b5f86f5d7cf4661ee289fd2929) | ntindle |
| 2026-12-26 | [fix(classic): let Battleship solutions import the given classes relat…](https://github.com/Significant-Gravitas/AutoGPT/commit/39c62d5947bc88666dc8d5e341ece4e29414176a) | akshit9162 |
| 2026-12-26 | [fix(classic): grade pytest challenges with the tests the agent was gi…](https://github.com/Significant-Gravitas/AutoGPT/commit/a6ed500938acc550671965f9f324dbf6e1ed6ce7) | akshit9162 |
| 2026-12-26 | [feat(backend): one-off to delete the old Otto transcript folder (#18694)](https://github.com/Significant-Gravitas/AutoGPT/commit/d199291a866234a45462d811031d82e727b41bdf) | ntindle |
| 2026-12-26 | [fix(classic): keep every attempt in benchmark report.json (#18664)](https://github.com/Significant-Gravitas/AutoGPT/commit/78c4f8f9d72f5b6aec000906004b2911199251dd) | wangentong50-cmyk |
| 2026-12-26 | [fix(classic): compare the utilities amount as a number in the AnswerQ…](https://github.com/Significant-Gravitas/AutoGPT/commit/b63839c7dcdd2b62dfa650a8cc3ab1361bd477ca) | wangentong50-cmyk |
| 2026-12-26 | [fix(classic): run FileOrganizer and TicTacToe solutions with the eval…](https://github.com/Significant-Gravitas/AutoGPT/commit/51cf5101af40ef2fa5fdfe9a6f5cb1d8fb5007a7) | akshit9162 |
| 2026-12-26 | [fix(classic): grade PasswordGenerator and ThreeSum on what the task a…](https://github.com/Significant-Gravitas/AutoGPT/commit/f28817e45e6f260fbf5fa2b6eb1b9ac4638bfab8) | akshit9162 |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
