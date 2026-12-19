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
| ⭐ **Stars** | 188.6k |
| 🍴 **Forks** | 45.8k |
| 🐞 **Open issues + PRs** | [850](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 68% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.4](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.4) — 2026-12-16 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 735.1 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@d4c1e3fee1ce (migration head: 20261218233000_add_expert_short_window_budgets). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.4](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.4) — 🚀 AutoGPT Platform v0.12.4
<sub>2026-12-16 · 2d ago</sub>

> **✨ Highlights**
> - **New models, and image and music blocks that work again.** Try GPT-6.3 Astra, which Codex's advanced tier now uses too. Nano Banana 3 joins the AI Image Generator, Customizer and Editor at half Nano Banana 2's price per image. The AI Music Generator works again on Google Lyria 3.5, official Replicate models run again, and the files Replicate blocks make are saved so they last past Replicate's one hour. (#18061, #18064, #17985, #18029, #17689, #18028)
> - **Save a pasted key as a connection.** Paste an API key into the chat and the warning now offers **Save as a connection**, so the key becomes a connection instead of a message, without a trip to Settings. (#17980, #18011)
> - **Visual answers for everyone.** Otto can answer with cards it draws, such as stats, charts, workflow steps, galleries, timelines, tables and options, in every chat. (#17942)
> - **Five more apps for Otto.** Mercury, ClickUp, Mixpanel, Datadog and Netlify join the MCP catalog, so you can connect them from Integrations. (#17990, #18082, #18127, #18164, #18217)
> Work in progress:
> …

### [autogpt-platform-beta-v0.12.3](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.3) — 🚀 AutoGPT Platform v0.12.3
<sub>2026-12-09 · 9d ago</sub>

> **✨ Highlights**
> - **More AI models and blocks.** Try GLM 5.4, MiniMax M4, DeepSeek V4 Pro, Command A+, MiniMax M3.1 Flash and GLM 5.3 Flash. The AI Text Generator can now read images and PDF files, and there are new HeyGen avatar video and Google developer docs and Maps Platform docs blocks. (#17710, #17764, #17723, #17747, #17933, #14917)
> - **Sign in to AutoGPT from your AI apps.** MCP clients such as ChatGPT can sign in to AutoGPT's MCP server with OAuth, and Ramp and Higgsfield join the MCP catalog. (#16337, #17879, #17499, #17792)
> - **Resize your sidebar.** The app sidebar is resizable, with a handle you can scrub to collapse it to a rail. (#17740)
> Work in progress:
> - **Local PC is easier to install and use.** Install the Local PC app on Windows, or on a Mac or Linux computer with one command that also signs it in and starts it at login. On Windows it shows in the tray, and a connected computer has screen control and commands on, with switches to turn them off. (#17644, #17659, #17819, #17806)
> …

### [autogpt-platform-beta-v0.12.2](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.2) — 🚀 AutoGPT Platform v0.12.2
<sub>2026-12-02 · 16d ago</sub>

> **🔥 What's New?**
> **New Features**
> - **#16861** - Otto drives the desktop browser through a fixed action set (by @kcze)
> - **#17450** - Mobile chat actions, expert management, routine notices, native connects, settings and analytics (by @0ubbe)
> - **#17641** - Choose where a chat runs from the composer (by @ntindle)
> - **#17539** - Build the Local PC companion as a download that needs no Python (by @ntindle)
> …

### [autogpt-platform-beta-v0.12.1](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.1) — 🚀 AutoGPT Platform v0.12.1
<sub>2026-11-26 · 23d ago</sub>

> **✨ Highlights**
> - **Connected from the moment you sign in.** Continue with Google or Continue with Microsoft now connects your email, files and calendar on the same screen, so Otto can use them from your first chat with no extra setup step. (#16882)
> - **More services for Otto.** Otto can now connect to Attio and Neon. Skills show each service under its own name and logo, and recognise a service you've already connected instead of asking you to connect it again. (#16950, #17265, #17340, #17333, #17347)
> - **Chats that keep up with you.** If your connection drops as you hit Send, Otto now offers Send again instead of losing your message. A message you send while Otto is still finishing its answer gets a reply of its own, in a chat with Otto, in the builder and in Memory. A chat open in another tab shows new replies without a reload, and after you press Stop, your next message goes straight through. (#17369, #17249, #17251, #16504, #17365, #17292)
> ---
> **🔒 Security**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [feat(platform): record each user's Cookiebot marketing consent on the…](https://github.com/Significant-Gravitas/AutoGPT/commit/4fe1e32e4814e7f5f0984c1188d273627c16398c) | ntindle |
| 2026-12-18 | [ci(repo): move PRs opened against master to dev on a timer (#18326)](https://github.com/Significant-Gravitas/AutoGPT/commit/a7ee8a663d26d6229820df4804235b0e60dd0b30) | ntindle |
| 2026-12-18 | [fix(backend/copilot,frontend): meter per-expert chat spend and show i…](https://github.com/Significant-Gravitas/AutoGPT/commit/ddb62b2c8e04db15b8fee74bb5733037f09e35e0) | BillSchumacher |
| 2026-12-16 | [fix(backend/copilot): title an Expert's opening chat "Getting started…](https://github.com/Significant-Gravitas/AutoGPT/commit/e4d7dee23e84a49a16044a880ffdcbb00fbe9a22) | itsababseh |
| 2026-12-16 | [fix(frontend): the handoff row shows the Expert's job title (#18241)](https://github.com/Significant-Gravitas/AutoGPT/commit/ba0114c880e4c936386d71f49b682e2b1e6c74b6) | itsababseh |
| 2026-12-16 | [fix(frontend): name Microsoft in the Copilot sign-in plan toast (#18225)](https://github.com/Significant-Gravitas/AutoGPT/commit/78e51b6671a638d9f84d57348b62761e05766ee3) | itsababseh |
| 2026-12-16 | [fix(frontend/marketplace): skip the workflows intro on a visit to the…](https://github.com/Significant-Gravitas/AutoGPT/commit/5b2f0cdfc5df03aef4160651330b1154bd10e55d) | itsababseh |
| 2026-12-16 | [fix(frontend): reword the second-chat tip so it only talks about chat…](https://github.com/Significant-Gravitas/AutoGPT/commit/45074757ea0d402fd3dbdecb211fcea8dc9da619) | itsababseh |
| 2026-12-16 | [fix(blocks): make the weather block work again and charge $0.01 a run…](https://github.com/Significant-Gravitas/AutoGPT/commit/cb8c258c5396b9fc20529ff8c4a25bd431b98c7a) | Pwuts |
| 2026-12-16 | [fix(frontend): say connecting ChatGPT needs a Max plan (#18224)](https://github.com/Significant-Gravitas/AutoGPT/commit/31e29320fe2b26ba072a8f71dadc2918c6e9b2b3) | itsababseh |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
