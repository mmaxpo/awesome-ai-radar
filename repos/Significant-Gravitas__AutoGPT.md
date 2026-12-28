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
| 🐞 **Open issues + PRs** | [763](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 70% · TypeScript 28% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.27](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.27) — 2026-12-28 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 753.1 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@460c7fbf598f (migration head: 20261228120000_routine_permissions). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.27](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.27) — 🚀 AutoGPT Platform v0.12.27
<sub>2026-12-28 · today</sub>

> **🧩 In this release**
> **Organizations**
> For accounts that have organizations turned on:
> - **About your company.** An owner or admin writes what the company does, once, in the organization's settings. Otto and every expert read it from the first message of each chat there, so nobody has to explain it again. An organization's old description becomes this text, so have a look at yours. Chats that are already open learn of a change with your next message (#18766, #18781, @ntindle)
> Where approvals are enforced too:
> - **A team's expert can do work on a schedule.** Whoever manages the team's experts sets up a routine and picks which of the team's connections it may use. A run reads, does research and writes its result. It sends, posts and changes nothing, and once it has read from one of the team's accounts, the web is closed to it (#18760, #18773, #18774, @ntindle)
> …

### [autogpt-platform-beta-v0.12.26](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.26) — 🚀 AutoGPT Platform v0.12.26
<sub>2026-12-27 · yesterday</sub>

> **🧩 In this release**
> **Blocks and connections**
> Each of these works where its connection is set up. Otto can use them too.
> - **Outlook:** 15 blocks for mail and calendar, for work, school and personal Outlook.com accounts (#18582, @ntindle)
> - **Xero:** find, create and email invoices, and look up bills, contacts and payments (#18562, @ntindle)
> - **Square:** customers, items, payments, sales summaries and invoices. No block charges a card or refunds a payment (#18580, @ntindle)
> …

### [autogpt-platform-beta-v0.12.25](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.25) — 🚀 AutoGPT Platform v0.12.25
<sub>2026-12-26 · yesterday</sub>

> **🧩 In this release**
> **Free trial**
> - **If your prepaid card is refused, you can start your trial with another card.** Trials don't accept prepaid cards. One paid through Link was only refused after checkout, and that used the trial up. Onboarding and billing now say why the card was refused and let you try again (#18725, @ntindle)
> ---
> **🛠️ For self-hosters and developers**
> - One small database change, which runs with the usual migrations. Trials that a prepaid card stopped before they began can be started again (#18725)
> …

### [autogpt-platform-beta-v0.12.24](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.24) — 🚀 AutoGPT Platform v0.12.24
<sub>2026-12-26 · 2d ago</sub>

> **🧩 In this release**
> **Otto**
> - **A chat can work in several folders on your computer**, where the Local PC preview is turned on for you. Pick up to four when you start a chat with your own computer, and add or remove one later from the chat's folder badge. The first folder stays. Moving a file from one folder to another isn't possible yet (#18354, @BillSchumacher)
> - **Deleting a chat also deletes its saved session file.** The same goes for the chats of somebody who is removed from an organization or a team (#18610, @kcze)
> - When your inbox shows that you use QuickBooks or Zendesk, Otto can suggest connecting it, where that connection is set up (#18608, #18696, @ntindle)
> **API**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(platform): managers see what a team's expert needs and put it ri…](https://github.com/Significant-Gravitas/AutoGPT/commit/0de156f0ccd2f84cda08ad979c37db78a2aa5fc0) | ntindle |
| 2026-12-28 | [fix(backend/copilot): keep a timing test from failing on a busy CI ru…](https://github.com/Significant-Gravitas/AutoGPT/commit/f0d1ea2036054620ad447122bc2d7c06418e6b53) | ntindle |
| 2026-12-28 | [feat(platform): a team reads the runs of its expert's routines (#18776)](https://github.com/Significant-Gravitas/AutoGPT/commit/7a0a897d2820c61e1970544a303c4f3463aa3051) | ntindle |
| 2026-12-27 | [feat(platform): a team expert's routines run, and read without anybod…](https://github.com/Significant-Gravitas/AutoGPT/commit/317788adc7cf3d5bca30f4026ba9e66f9d52c75f) | ntindle |
| 2026-12-27 | [dx(classic): replace Poetry with uv (#18772)](https://github.com/Significant-Gravitas/AutoGPT/commit/d3769e3e8c283de288a0fa70fa22055ec53cc1bf) | ntindle |
| 2026-12-27 | [fix(classic): tell the agent exactly what a stop has interrupted in a…](https://github.com/Significant-Gravitas/AutoGPT/commit/ccd128280d6aecedf82adf5b2421b4754f06daec) | ntindle |
| 2026-12-27 | [ci(platform): give the held post more time, and say when to rotate th…](https://github.com/Significant-Gravitas/AutoGPT/commit/8c5592e4236f3db24c4d9c05e1cfbeeceec14899) | ntindle |
| 2026-12-27 | [feat(backend/copilot): tell an open chat when the company's text chan…](https://github.com/Significant-Gravitas/AutoGPT/commit/aba7008b530df4b61c0d7f53ee9d189a88ac99ad) | ntindle |
| 2026-12-27 | [feat(platform): let a company say what it does, for Otto and every ex…](https://github.com/Significant-Gravitas/AutoGPT/commit/9fc03b3c25570e4d2c7a6e3cd552f09ac2f45019) | ntindle |
| 2026-12-27 | [feat(backend): keep when a team expert's routine runs next, and check…](https://github.com/Significant-Gravitas/AutoGPT/commit/e6928ac2ac5ae4862d4390ccb23a864834e6a30d) | ntindle |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
