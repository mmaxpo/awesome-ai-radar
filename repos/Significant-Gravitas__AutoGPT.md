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
| 🐞 **Open issues + PRs** | [857](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.15](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.15) — 2026-12-24 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 746.9 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.15](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.15) — 🚀 AutoGPT Platform v0.12.15
<sub>2026-12-24 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - Workflows in a company organization can be saved, scheduled and started by a trigger when a step uses a login you connected there (#18579, @ntindle)
> - Otto knows the experts you hired anywhere in the same organization, and can hand them work from any team (#18571, @ntindle)
> - "Open in Chat" on an expert's page opens the chat in its own organization, and the builder chat shows the plan and usage of the workflow's organization (#18569, @ntindle)
> **Otto and AutoPilot**
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@23afbaca731c (migration head: 20261223120000_org_customer_setup). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.14](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.14) — 🚀 AutoGPT Platform v0.12.14
<sub>2026-12-24 · today</sub>

> **🧩 In this release**
> **Otto and AutoPilot**
> - Otto finds and reads your chats with your own experts again (#18567, @ntindle)
> - Approval cards show up in the chat on an expert's page, on the Team page, and in the memory and builder chats (#18553, @ntindle)
> - When Otto hands work to an expert and you write in that expert's chat afterwards, Otto keeps to the answer to its own task (#18550, @ntindle)
> - A chat only uses a cloud computer that was made for the person it belongs to (#18552, @ntindle)
> …

### [autogpt-platform-beta-v0.12.13](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.13) — 🚀 AutoGPT Platform v0.12.13
<sub>2026-12-23 · today</sub>

> **🧩 In this release**
> **Organizations and teams**
> - An organization's default team is now called "General" (#18435, @ntindle)
> - Deleting a team keeps its history: the team is archived together with what it holds (#18435, @ntindle)
> - The same skill name can be saved in more than one team (#18435, @ntindle)
> - The database now checks that workflows, runs, chats, experts and skills belong to the organization and team they are placed in (#18435, @ntindle)
> …

### [autogpt-platform-beta-v0.12.12](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.12) — 🚀 AutoGPT Platform v0.12.12
<sub>2026-12-23 · today</sub>

> **🧩 In this release**
> **Otto and AutoPilot**
> - A chat you delete while its reply is still stopping stays deleted (#18520, @ntindle)
> - Correction to the v0.12.11 notes: for now, only some of the replies you stop still show as stopped after you reload the chat
> **Building workflows**
> - The Builder keeps your last edits when you leave, reload, or open another workflow or version, and offers them back when you return. They're only deleted when you choose "Discard changes", save them, sign out, or don't come back for a day (#18524, @ntindle)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(frontend): keep icon button tooltips closed after pointer focus r…](https://github.com/Significant-Gravitas/AutoGPT/commit/23afbaca731c3e52b3887df58f82e275c9c288cd) | zhang2y17 |
| 2026-12-24 | [fix(backend/copilot): end a delegated task where the chat goes on wit…](https://github.com/Significant-Gravitas/AutoGPT/commit/9cf98505ba59aed544fa78a05c3807176d3f67e6) | ntindle |
| 2026-12-24 | [fix(blocks): send one file to a Replicate model's array input as a li…](https://github.com/Significant-Gravitas/AutoGPT/commit/f4cbdf5fef72c51d9edaa672405bb675a09587d2) | ntindle |
| 2026-12-24 | [fix(frontend): refresh schedules after uncertain creation (#17040)](https://github.com/Significant-Gravitas/AutoGPT/commit/5b8fa8001c2c51c9d8d4c75380034b0afc730b50) | haranishi |
| 2026-12-24 | [fix(frontend/marketplace): format counts the same on the server and i…](https://github.com/Significant-Gravitas/AutoGPT/commit/8301be27e7bae8f404e4c3b455ca958e5d78b1c5) | zhang2y17 |
| 2026-12-24 | [fix(frontend): bucket credit usage by local calendar day (#17050)](https://github.com/Significant-Gravitas/AutoGPT/commit/ef361277465fd032936c681ada55a252e33aa21e) | haranishi |
| 2026-12-24 | [fix(backend): find a person's logins in the organization their workfl…](https://github.com/Significant-Gravitas/AutoGPT/commit/8858a77dc10a7a1dab17d8a303871b93c8fac03a) | ntindle |
| 2026-12-24 | [fix(backend/blocks): skip whitespace-only chunks in SendDiscordMessag…](https://github.com/Significant-Gravitas/AutoGPT/commit/fc6a7efc1b312f42792c7df5347cfdd684a6c731) | avnps |
| 2026-12-24 | [fix(blocks): reduce Airtable webhook logging (#17777)](https://github.com/Significant-Gravitas/AutoGPT/commit/362615ed47b477288f968a42da01fbd077f5ea56) | thomsjack |
| 2026-12-24 | [fix(blocks): handle a UTF-8 BOM in CSV input (#17126)](https://github.com/Significant-Gravitas/AutoGPT/commit/dbd2d6e5af9899f42bc80f24de801e0198eb371a) | haranishi |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
