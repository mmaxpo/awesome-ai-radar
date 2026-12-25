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
| 🐞 **Open issues + PRs** | [773](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 29% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.21](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.21) — 2026-12-25 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 751.0 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.21](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.21) — 🚀 AutoGPT Platform v0.12.21
<sub>2026-12-25 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - When a team's library has a workflow more than once, the right one is used: your own first, then the team's. Saving a change to a team's workflow no longer fails when you also have it in your own library (#18655, @ntindle)
> - Asking Otto to run a marketplace workflow that a teammate already added works now: you get it in your own library (#18655, @ntindle)
> - **"Ask me first" on a workflow holds for every version of it, and a team's setting counts for its members.** If a team switched it off for a workflow, that now also counts for members who don't have the workflow in their own library (#18655, @ntindle)
> **Otto and AutoPilot**
> …

### [autogpt-platform-beta-v0.12.20](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.20) — 🚀 AutoGPT Platform v0.12.20
<sub>2026-12-25 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - More groundwork for experts that belong to a team: members can chat with one, in a chat that only they see. It isn't open to anybody on AutoGPT Cloud yet (#18529, @ntindle)
> **Otto and AutoPilot**
> - When an expert's reply breaks off in the middle, Otto hears that the task failed. It no longer takes the half-written text for the finished answer (#18630, @ntindle)
> - While an expert still works on a task, Otto knows that it has to ask again for the result, and tells you so instead of promising to report back by itself (#18369, @BillSchumacher)
> …

### [autogpt-platform-beta-v0.12.19](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.19) — 🚀 AutoGPT Platform v0.12.19
<sub>2026-12-25 · today</sub>

> **🧩 In this release**
> **Otto and AutoPilot**
> - Every task Otto gives an expert has its own name now, so with several tasks in one chat it gets the answer to the one it asks for. It also hears about every file the expert saved, whichever step saved it (#18617, @ntindle)
> - Approval cards that wait for you stay answerable after a reload, instead of saying "Answered elsewhere" (#18623, @ntindle)
> - Long chats that use memory go on from exactly what was sent before, so less has to be read again on every turn (#17966, @Pwuts)
> - When a step's line in the chat is cut off, hovering over it shows all of it, for example a long command (#18379, @BillSchumacher)
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@c89096c4fe27 (migration head: 20261223130500_expert_workflow_library_agent_index). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.18](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.18) — 🚀 AutoGPT Platform v0.12.18
<sub>2026-12-24 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - More groundwork for experts that belong to a team: whoever manages a team's experts can give them the team's or the organization's logins, and take them away again. You can't see team experts in the app yet (#18512, @ntindle)
> **Otto and AutoPilot**
> - When Otto hands a task to one of your experts, it gets back the expert's saved answer to that task, and nothing else you and the expert wrote in the same chat (#18594, @ntindle)
> - A step that Stop cuts off shows as "Interrupted" instead of "Nothing found" (#17328, @harmehak0173)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(backend/library): choose the right library entry when a workflow …](https://github.com/Significant-Gravitas/AutoGPT/commit/a4ee3ebca41ed67b5023ba0b0a24ade1053591ee) | ntindle |
| 2026-12-25 | [test(backend/copilot): keep a gate test from failing by chance (#18662)](https://github.com/Significant-Gravitas/AutoGPT/commit/4885a2f464adb7f8264479ad2cf2c8e9ff87bc1c) | ntindle |
| 2026-12-25 | [fix(backend/copilot): keep a finished reply whole when it is stopped …](https://github.com/Significant-Gravitas/AutoGPT/commit/7b372508658a097789a198390d3d41738b374448) | ntindle |
| 2026-12-25 | [fix(backend/copilot): hold a rejected shell command, not every one af…](https://github.com/Significant-Gravitas/AutoGPT/commit/1648ae7f04b222782072820b93457eefcee5f2b1) | ntindle |
| 2026-12-25 | [fix(backend/copilot): never give the text of a turn that broke off as…](https://github.com/Significant-Gravitas/AutoGPT/commit/2f1b0c73c2411c0a6a66ebfb342b5cca1976ca25) | ntindle |
| 2026-12-25 | [feat(platform): a member chats with a team's expert (#18529)](https://github.com/Significant-Gravitas/AutoGPT/commit/8175c4afc20ff2c84120307bf1e926873650633f) | ntindle |
| 2026-12-25 | [chore(platform): bump version to 0.12.19 (#18635)](https://github.com/Significant-Gravitas/AutoGPT/commit/32be7ac3fab91a0af1b6008cc16792830984be57) | autogpt-batch-bot[bot] |
| 2026-12-25 | [fix(backend/copilot): accept wait_for_result when polling a sub-sessi…](https://github.com/Significant-Gravitas/AutoGPT/commit/e769b0bf30ce5d42ced5730b64fa224aa035de5f) | BillSchumacher |
| 2026-12-25 | [feat(backend/copilot): show the approval gate what npm and nested scr…](https://github.com/Significant-Gravitas/AutoGPT/commit/ee357e016e0d27e755e10c81af27c0d3860eb214) | ntindle |
| 2026-12-25 | [perf(blocks): import heavy vendor SDKs only when their blocks run (#1…](https://github.com/Significant-Gravitas/AutoGPT/commit/eed171624e7f625a23964ea880b644f42d70e722) | BillSchumacher |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
