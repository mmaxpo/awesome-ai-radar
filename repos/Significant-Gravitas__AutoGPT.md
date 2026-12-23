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
| 🐞 **Open issues + PRs** | [885](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.10](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.10) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 741.5 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.10](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.10) — 🚀 AutoGPT Platform v0.12.10
<sub>2026-12-23 · today</sub>

> **✨ Highlights**
> - **Stop works the way you expect.** Otto now hears Stop sooner, and a message you send right after Stop gets its own answer instead of coming back as "Queued message not sent". (#18506, #18502)
> - **Quick answers no longer come back empty.** A short answer in a subtask or a chat bot now arrives in full. (#18501)
> - **AI steps work with newer Claude models.** The AI Condition block and other short AI steps no longer fail with "Unclear AI response" on Claude models that think before they answer. (#17935)
> - **Replicate files are saved to your workspace.** Files made by Replicate blocks are saved whichever address Replicate serves them from. (#18039)
> ---
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@568f6b83497b (migration head: 20261223120000_org_customer_setup). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.9](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.9) — 🚀 AutoGPT Platform v0.12.9
<sub>2026-12-23 · today</sub>

> A small release: Home's first greeting now fits on phones. The rest is organizations work that isn't switched on for everyone yet.
> **🧩 Also in this release**
> **Library and runs**
> - Opening the Library no longer adds a sort to its address (#18493, @ntindle)
> **Pages, sharing and reliability**
> - On phones, the message field in Home's first greeting after onboarding fits the screen, and the button that opens the sidebar no longer covers text or Otto's picture (#18498, @ntindle)
> …

### [autogpt-platform-beta-v0.12.8](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.8) — 🚀 AutoGPT Platform v0.12.8
<sub>2026-12-23 · today</sub>

> **✨ Highlights**
> - **Morning briefings are back.** A bug in the last release stopped morning briefings for everyone who gets them, and they work again. (#18489)
> - **AutoGPT fits better on your phone.** The Library page has a tighter layout on small screens, and the Account and Integrations settings pages now fit a phone. (#18484, #18475)
> ---
> **🧩 Also in this release**
> **Library and runs**
> …

### [autogpt-platform-beta-v0.12.7](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.7) — 🚀 AutoGPT Platform v0.12.7
<sub>2026-12-22 · today</sub>

> **✨ Highlights**
> - **Newer AI models, and Otto uses them by default.** Claude Opus 5.6 and Sonnet 5.6 are now available, Otto uses them by default, and the Orchestrator block starts with Claude Opus 5.6. Meta Muse Ember 1.1 has also been added to the model catalog. (#18454, #18455, #18457, #18458, #18459, #18470)
> Work in progress:
> - **Mobile app updates.** The native mobile app, which isn't public yet, gains per-expert notifications, chat drafts, search scopes and quoting. (#18275, @0xlluis)
> ---
> **🧩 Also in this release**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(backend/copilot): keep a message held by a Stop out of someone el…](https://github.com/Significant-Gravitas/AutoGPT/commit/47cd7142fe2e71b5706ca97827d8be39799cddf8) | ntindle |
| 2026-12-23 | [fix(frontend/copilot): send a message after the Stop that came before…](https://github.com/Significant-Gravitas/AutoGPT/commit/fc621fd8b186c54a175b927938c86faeaed594a4) | ntindle |
| 2026-12-23 | [fix(backend/copilot): tell the executor to stop as soon as Stop is al…](https://github.com/Significant-Gravitas/AutoGPT/commit/49548e8437a09546221018d3a35da8e3a03dcd48) | ntindle |
| 2026-12-23 | [feat(platform): let a team's plan decide the Advanced model (#18485)](https://github.com/Significant-Gravitas/AutoGPT/commit/0e7745fd270ad7773ad81c6760876f74f63a54ba) | ntindle |
| 2026-12-23 | [test(backend): end the sign-up test's wait for background tasks (#18504)](https://github.com/Significant-Gravitas/AutoGPT/commit/629c9c9a801119512cadeda3a535a3d64a1e6217) | ntindle |
| 2026-12-23 | [fix(backend): let Claude models that think by default answer small na…](https://github.com/Significant-Gravitas/AutoGPT/commit/dfe36194f4c33c94a95aab69b9e307db042e184c) | kcze |
| 2026-12-23 | [fix(frontend): explain the computed admin spending starting balance (…](https://github.com/Significant-Gravitas/AutoGPT/commit/45c9528082da4678f47ae93d86ee291e82a2a385) | kcze |
| 2026-12-23 | [chore(platform): bump version to 0.12.9 (#18503)](https://github.com/Significant-Gravitas/AutoGPT/commit/208f523b25ce94bf038289cbf9ca503d9336ff72) | autogpt-batch-bot[bot] |
| 2026-12-23 | [feat(platform): set up a customer's organization, plan, seats and cre…](https://github.com/Significant-Gravitas/AutoGPT/commit/568f6b83497b5e4e742b0e6dba1d1a8cd471a637) | ntindle |
| 2026-12-23 | [fix(blocks): save Replicate's files whatever host they come from (#18…](https://github.com/Significant-Gravitas/AutoGPT/commit/583d325faea73cdb849d1a7bbf454cd655538285) | kcze |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
