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
| ⭐ **Stars** | 188.9k |
| 🍴 **Forks** | 45.7k |
| 🐞 **Open issues + PRs** | [797](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.32](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.32) — 2027-01-01 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 763.7 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@80bb6f868c67 (migration head: 20261231070000_org_access_from_setup). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.32](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.32) — 🚀 AutoGPT Platform v0.12.32
<sub>2027-01-01 · today</sub>

> **🐛 Fixes**
> - **Your accounts stay connected when Otto changes a workflow.** Otto used to remove every connected account and every picked Google Drive file from the workflow's steps. Steps now keep them. If a change means that a step needs another account, Otto tells you (#19163, @ntindle)
> - **No more blurred parts** for people who have "reduce motion" switched on in their system settings (#19146, @ntindle)
> - **12 AM stays 12 AM** in a workflow's schedule. It used to show as 9 AM, and could be saved that way (#19147, @ntindle)
> If Otto changed one of your workflows before this release, open it and check that its steps still have their accounts.
> There are no database or configuration changes.
> …

### [autogpt-platform-beta-v0.12.31](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.31) — 🚀 AutoGPT Platform v0.12.31
<sub>2026-12-31 · yesterday</sub>

> **✨ Highlights**
> - **Give Otto a phone number.** Connect Dial, and Otto and your experts can text, send WhatsApp messages and make AI voice calls. Dial charges for these from your Dial credit.
> - **Connect the tools your business runs on.** Otto and your workflows now work with Outlook mail and calendar, Xero, Square, Jobber, Deputy, ShipStation, Housecall Pro and CallRail. 51 more services connect right in a chat.
> - **Find government contracts to bid on.** New SAM.gov blocks search federal opportunities by trade, state and small-business set-aside. Put them in a daily workflow with your own SAM.gov key.
> - **Otto can use all of a big toolbox.** It used to see only the first 100 tools of a connected service. Now it can search them all, such as the 275 in Higgsfield.
> - **Run Grok on your own xAI key** in the AI blocks. Kimi K3.2 Flash and Tencent Hy4.1 Flash are new too.
> …

### [autogpt-platform-beta-v0.12.30](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.30) — 🚀 AutoGPT Platform v0.12.30
<sub>2026-12-31 · 2d ago</sub>

> **🛠️ For self-hosters and developers**
> - MCP sign-in now parses server addresses with the backend's shared URL parser. There are no database or configuration changes (#18959, @ntindle)
> ---
> **🎉 Thanks to our contributors**
> @ntindle
> **Full Changelog:** https://github.com/Significant-Gravitas/AutoGPT/compare/autogpt-platform-beta-v0.12.29...autogpt-platform-beta-v0.12.30
> …

### [autogpt-platform-beta-v0.12.29](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.29) — 🚀 AutoGPT Platform v0.12.29
<sub>2026-12-30 · 3d ago</sub>

> **🛠️ For self-hosters and developers**
> - The backend now uses `pyarrow` 26.0.1. There are no database or configuration changes (#18913, @ntindle)
> ---
> **🎉 Thanks to our contributors**
> @ntindle
> **Full Changelog:** https://github.com/Significant-Gravitas/AutoGPT/compare/autogpt-platform-beta-v0.12.28...autogpt-platform-beta-v0.12.29
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [test(backend): any change of an HTTP step takes its login out](https://github.com/Significant-Gravitas/AutoGPT/commit/59696eb04ee08798e1c4c96ef8c6d53ba0e37027) | ntindle |
| 2027-01-01 | [fix(backend): keep a login for any server only in a step that is unto…](https://github.com/Significant-Gravitas/AutoGPT/commit/1932482ad0547b89cac75da8250b498b5d21ae49) | ntindle |
| 2027-01-01 | [docs(backend): tell Otto that a changed source can cost a step its co…](https://github.com/Significant-Gravitas/AutoGPT/commit/b7ee763012eb2ee90c6407614216be09d3f8ff9f) | ntindle |
| 2027-01-01 | [fix(backend): keep a connection over a link only while nothing behind…](https://github.com/Significant-Gravitas/AutoGPT/commit/f8415689e92d0ee91a450e76b303a2ef5c173157) | ntindle |
| 2027-01-01 | [fix(backend): give a step its connection back only if it still fits t…](https://github.com/Significant-Gravitas/AutoGPT/commit/c09b350e867d171f9e9ab89d5df37bb20bb5f174) | ntindle |
| 2027-01-01 | [fix(backend): let a step keep its connection when Otto changes the wo…](https://github.com/Significant-Gravitas/AutoGPT/commit/24f3196e36b2dacd40830ce7acb5fef70408913e) | ntindle |
| 2027-01-01 | [fix(frontend/library): keep midnight in a schedule's time, which show…](https://github.com/Significant-Gravitas/AutoGPT/commit/0ba73ae2e4883c8a07e9ec4df074dbacb2d4646b) | ntindle |
| 2027-01-01 | [fix(frontend): don't leave parts of the app blurred for people who as…](https://github.com/Significant-Gravitas/AutoGPT/commit/a76525fb75cdea653774e95bb3dba625334036f4) | ntindle |
| 2026-12-31 | [feat(platform): run Grok directly on the user's own xAI API key (#18974)](https://github.com/Significant-Gravitas/AutoGPT/commit/edff263e4147497a0dd4454121bb7add60135c29) | BillSchumacher |
| 2026-12-31 | [feat(frontend): say in every form's button where the work goes (#18992)](https://github.com/Significant-Gravitas/AutoGPT/commit/51372ada40a87a37b36da112f6ea22e011d12bd8) | ntindle |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
