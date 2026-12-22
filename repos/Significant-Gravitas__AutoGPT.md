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
| 🐞 **Open issues + PRs** | [870](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 69% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.6](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.6) — 2026-12-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 737.5 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@87b19e2199fe (migration head: 20261219110000_user_signup_reported_default). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.6](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.6) — 🚀 AutoGPT Platform v0.12.6
<sub>2026-12-21 · today</sub>

> **🧩 Also in this release**
> **Billing and account**
> - Every paywall now uses one paid-feature check (#18391, @ntindle)
> **Integrations and blocks**
> - Meta Muse Glimmer 1.5 is added to the model catalog (#18392, @ntindle)
> ---
> …

### [autogpt-platform-beta-v0.12.5](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.5) — 🚀 AutoGPT Platform v0.12.5
<sub>2026-12-21 · today</sub>

> **✨ Highlights**
> - **Connect more of your business tools.** New blocks work with HubSpot deals and pipelines, and with Asana tasks, projects, sections and users. LaunchDarkly is now in the MCP catalog too. (#17491, #17493, #18259)
> - **Keep expert spending in check.** You can set optional 5-hour and daily spend limits on an expert and reset them with a button. Each expert's chat spend is now tracked and shown even when it has no budget. (#18295, #18297)
> - **More AI models, and better video.** Mistral 5 Flash, Mistral 5 Nano and Gemini Helium join the model list. AI Video Generator now runs on LTX-2.5 Fast, lets you choose the video length and bills per clip. (#18277, #18329, #17412)
> - **Top-ups that finish.** Paid top-ups whose activation failed are now completed. (#18332)
> - **Find your way around faster.** Each file shows where it came from, with a link to its chat. The builder toolbar has a new Open workflow control. (#18302, #18319)
> …

### [autogpt-platform-beta-v0.12.4](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.4) — 🚀 AutoGPT Platform v0.12.4
<sub>2026-12-16 · 5d ago</sub>

> **✨ Highlights**
> - **New models, and image and music blocks that work again.** Try GPT-6.3 Astra, which Codex's advanced tier now uses too. Nano Banana 3 joins the AI Image Generator, Customizer and Editor at half Nano Banana 2's price per image. The AI Music Generator works again on Google Lyria 3.5, official Replicate models run again, and the files Replicate blocks make are saved so they last past Replicate's one hour. (#18061, #18064, #17985, #18029, #17689, #18028)
> - **Save a pasted key as a connection.** Paste an API key into the chat and the warning now offers **Save as a connection**, so the key becomes a connection instead of a message, without a trip to Settings. (#17980, #18011)
> - **Visual answers for everyone.** Otto can answer with cards it draws, such as stats, charts, workflow steps, galleries, timelines, tables and options, in every chat. (#17942)
> - **Five more apps for Otto.** Mercury, ClickUp, Mixpanel, Datadog and Netlify join the MCP catalog, so you can connect them from Integrations. (#17990, #18082, #18127, #18164, #18217)
> Work in progress:
> …

### [autogpt-platform-beta-v0.12.3](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.3) — 🚀 AutoGPT Platform v0.12.3
<sub>2026-12-09 · 12d ago</sub>

> **✨ Highlights**
> - **More AI models and blocks.** Try GLM 5.4, MiniMax M4, DeepSeek V4 Pro, Command A+, MiniMax M3.1 Flash and GLM 5.3 Flash. The AI Text Generator can now read images and PDF files, and there are new HeyGen avatar video and Google developer docs and Maps Platform docs blocks. (#17710, #17764, #17723, #17747, #17933, #14917)
> - **Sign in to AutoGPT from your AI apps.** MCP clients such as ChatGPT can sign in to AutoGPT's MCP server with OAuth, and Ramp and Higgsfield join the MCP catalog. (#16337, #17879, #17499, #17792)
> - **Resize your sidebar.** The app sidebar is resizable, with a handle you can scrub to collapse it to a rail. (#17740)
> Work in progress:
> - **Local PC is easier to install and use.** Install the Local PC app on Windows, or on a Mac or Linux computer with one command that also signs it in and starts it at login. On Windows it shows in the tray, and a connected computer has screen control and commands on, with switches to turn them off. (#17644, #17659, #17819, #17806)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [feat(backend/copilot): move Otto's default models to Claude Opus 5.6 …](https://github.com/Significant-Gravitas/AutoGPT/commit/cf5e4432042b369ea1178d1f9a17bc707ef8e0d1) | ntindle |
| 2026-12-21 | [feat(backend): add Claude Opus 5.6 and Sonnet 5.6 to the model catalo…](https://github.com/Significant-Gravitas/AutoGPT/commit/e42122cf73d84a967a8a5158baf5fc54407f9e9b) | ntindle |
| 2026-12-20 | [feat(platform/llm): add Meta Muse Glimmer 1.5 to the model catalog (#…](https://github.com/Significant-Gravitas/AutoGPT/commit/bea281c04f06fd8ec87b067fe8d77e50d2a9932a) | ntindle |
| 2026-12-20 | [fix(backend): new accounts owe their sign-up report (#18384)](https://github.com/Significant-Gravitas/AutoGPT/commit/888144aa5b15d1ea7fc1ac4300168c65bd2ec204) | ntindle |
| 2026-12-20 | [refactor(backend): resend only calls the server marks to ask again (#…](https://github.com/Significant-Gravitas/AutoGPT/commit/3c47efdff692d939c0b1174e724b47ddc57733f7) | ntindle |
| 2026-12-20 | [feat(platform): one paid-feature check for every paywall (#18391)](https://github.com/Significant-Gravitas/AutoGPT/commit/3c2220be171fa01bfe8527f82d1581556a131312) | ntindle |
| 2026-12-20 | [refactor(backend): require an organization on every tenancy row (#16963)](https://github.com/Significant-Gravitas/AutoGPT/commit/c15886ad99521923405bdca9c38735c7aee5fcb5) | Pwuts |
| 2026-12-20 | [ci(backend): start the server first in the remainder group too (#18365)](https://github.com/Significant-Gravitas/AutoGPT/commit/01d9008691639db212b0bc2d6068a74a9590a62f) | ntindle |
| 2026-12-20 | [fix(backend): report each sign-up once, from the row (#18383)](https://github.com/Significant-Gravitas/AutoGPT/commit/f201c81cf5726faee91aaaf1e355eb6a7dbf825c) | ntindle |
| 2026-12-20 | [fix(backend): finish paid top-ups whose activation failed (#18332)](https://github.com/Significant-Gravitas/AutoGPT/commit/a93c82eddba7548922a2862ddfb344459657cbdd) | ntindle |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
