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
| 🐞 **Open issues + PRs** | [793](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.31](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.31) — 2026-12-31 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 760.9 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@a77a2488a35e (migration head: 20261231070000_org_access_from_setup). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.31](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.31) — 🚀 AutoGPT Platform v0.12.31
<sub>2026-12-31 · today</sub>

> **✨ Highlights**
> - **Give Otto a phone number.** Connect Dial, and Otto and your experts can text, send WhatsApp messages and make AI voice calls. Dial charges for these from your Dial credit.
> - **Connect the tools your business runs on.** Otto and your workflows now work with Outlook mail and calendar, Xero, Square, Jobber, Deputy, ShipStation, Housecall Pro and CallRail. 51 more services connect right in a chat.
> - **Find government contracts to bid on.** New SAM.gov blocks search federal opportunities by trade, state and small-business set-aside. Put them in a daily workflow with your own SAM.gov key.
> - **Otto can use all of a big toolbox.** It used to see only the first 100 tools of a connected service. Now it can search them all, such as the 275 in Higgsfield.
> - **Run Grok on your own xAI key** in the AI blocks. Kimi K3.2 Flash and Tencent Hy4.1 Flash are new too.
> …

### [autogpt-platform-beta-v0.12.30](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.30) — 🚀 AutoGPT Platform v0.12.30
<sub>2026-12-31 · yesterday</sub>

> **🛠️ For self-hosters and developers**
> - MCP sign-in now parses server addresses with the backend's shared URL parser. There are no database or configuration changes (#18959, @ntindle)
> ---
> **🎉 Thanks to our contributors**
> @ntindle
> **Full Changelog:** https://github.com/Significant-Gravitas/AutoGPT/compare/autogpt-platform-beta-v0.12.29...autogpt-platform-beta-v0.12.30
> …

### [autogpt-platform-beta-v0.12.29](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.29) — 🚀 AutoGPT Platform v0.12.29
<sub>2026-12-30 · 2d ago</sub>

> **🛠️ For self-hosters and developers**
> - The backend now uses `pyarrow` 26.0.1. There are no database or configuration changes (#18913, @ntindle)
> ---
> **🎉 Thanks to our contributors**
> @ntindle
> **Full Changelog:** https://github.com/Significant-Gravitas/AutoGPT/compare/autogpt-platform-beta-v0.12.28...autogpt-platform-beta-v0.12.29
> …

### [autogpt-platform-beta-v0.12.28](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.28) — 🚀 AutoGPT Platform v0.12.28
<sub>2026-12-29 · 2d ago</sub>

> **🧩 In this release**
> **New connections and blocks**
> - **ShipStation:** see what needs shipping, compare carriers, buy a label, follow a package and check stock (#18734, @ntindle)
> - **Housecall Pro:** find and add customers, and work with jobs and invoices (#18733, @ntindle)
> - **CallRail:** calls with their transcripts, call summaries by source or campaign, forms and lead scoring (#18735, @ntindle)
> - **Dial** gives Otto and your experts a phone number for texts and calls. It asks before it messages, calls or spends (#18736, @GalDayan)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [feat(platform): run Grok directly on the user's own xAI API key (#18974)](https://github.com/Significant-Gravitas/AutoGPT/commit/edff263e4147497a0dd4454121bb7add60135c29) | BillSchumacher |
| 2026-12-31 | [feat(frontend): say in every form's button where the work goes (#18992)](https://github.com/Significant-Gravitas/AutoGPT/commit/51372ada40a87a37b36da112f6ea22e011d12bd8) | ntindle |
| 2026-12-31 | [feat(platform): take over a one-time routine with a new time (#18967)](https://github.com/Significant-Gravitas/AutoGPT/commit/ec6c14107e0c02ca6d7bea66c5a8037699cc1cf3) | ntindle |
| 2026-12-31 | [feat(frontend/orgs): ask for a team plan from the account menu (#18993)](https://github.com/Significant-Gravitas/AutoGPT/commit/b90cebeb44fb28ebcc1387ce8f94fd938279dcb1) | ntindle |
| 2026-12-31 | [feat(frontend/settings): give members and team admins their own Billi…](https://github.com/Significant-Gravitas/AutoGPT/commit/794262c22c86799aa07766aba73e5232febffe54) | ntindle |
| 2026-12-31 | [feat(backend): a refused customer setup says why by a fixed code (#18…](https://github.com/Significant-Gravitas/AutoGPT/commit/83dc3249467a51e5e8023ec7e069da8578a04f34) | ntindle |
| 2026-12-31 | [feat(frontend/settings): hand an organization over, and see how leavi…](https://github.com/Significant-Gravitas/AutoGPT/commit/851dd567f38056d09d67b01002b4be5e16234885) | ntindle |
| 2026-12-31 | [fix(frontend/orgs): close the dialog once the organization is created…](https://github.com/Significant-Gravitas/AutoGPT/commit/88c73d9b9753b0754e97d2b76a5034a1edf49334) | ntindle |
| 2026-12-31 | [feat(frontend/admin): list every company with a team plan, and find a…](https://github.com/Significant-Gravitas/AutoGPT/commit/84a5514886401ead611daeeb87e44016f862587f) | ntindle |
| 2026-12-31 | [feat(frontend/marketplace): tie up the loose ends of hiring for teams…](https://github.com/Significant-Gravitas/AutoGPT/commit/b47f2d785cf086eb18dfdb04ccbd64a9e4a61efb) | ntindle |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
