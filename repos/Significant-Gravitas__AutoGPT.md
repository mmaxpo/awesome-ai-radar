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
| ⭐ **Stars** | 188.4k |
| 🍴 **Forks** | 45.8k |
| 🐞 **Open issues + PRs** | [867](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 68% · TypeScript 30% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.3](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.3) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 719.9 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [autogpt-platform-beta-v0.12.3](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.3) — 🚀 AutoGPT Platform v0.12.3
<sub>2026-12-09 · yesterday</sub>

> **✨ Highlights**
> - **More AI models and blocks.** Try GLM 5.4, MiniMax M4, DeepSeek V4 Pro, Command A+, MiniMax M3.1 Flash and GLM 5.3 Flash. The AI Text Generator can now read images and PDF files, and there are new HeyGen avatar video and Google developer docs and Maps Platform docs blocks. (#17710, #17764, #17723, #17747, #17933, #14917)
> - **Sign in to AutoGPT from your AI apps.** MCP clients such as ChatGPT can sign in to AutoGPT's MCP server with OAuth, and Ramp and Higgsfield join the MCP catalog. (#16337, #17879, #17499, #17792)
> - **Resize your sidebar.** The app sidebar is resizable, with a handle you can scrub to collapse it to a rail. (#17740)
> Work in progress:
> - **Local PC is easier to install and use.** Install the Local PC app on Windows, or on a Mac or Linux computer with one command that also signs it in and starts it at login. On Windows it shows in the tray, and a connected computer has screen control and commands on, with switches to turn them off. (#17644, #17659, #17819, #17806)
> …

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@9e38cb37bf12 (migration head: 20261206120100_add_onboarding_interview_takes). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.2](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.2) — 🚀 AutoGPT Platform v0.12.2
<sub>2026-12-02 · 8d ago</sub>

> **🔥 What's New?**
> **New Features**
> - **#16861** - Otto drives the desktop browser through a fixed action set (by @kcze)
> - **#17450** - Mobile chat actions, expert management, routine notices, native connects, settings and analytics (by @0ubbe)
> - **#17641** - Choose where a chat runs from the composer (by @ntindle)
> - **#17539** - Build the Local PC companion as a download that needs no Python (by @ntindle)
> …

### [autogpt-platform-beta-v0.12.1](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.1) — 🚀 AutoGPT Platform v0.12.1
<sub>2026-11-26 · 14d ago</sub>

> **✨ Highlights**
> - **Connected from the moment you sign in.** Continue with Google or Continue with Microsoft now connects your email, files and calendar on the same screen, so Otto can use them from your first chat with no extra setup step. (#16882)
> - **More services for Otto.** Otto can now connect to Attio and Neon. Skills show each service under its own name and logo, and recognise a service you've already connected instead of asking you to connect it again. (#16950, #17265, #17340, #17333, #17347)
> - **Chats that keep up with you.** If your connection drops as you hit Send, Otto now offers Send again instead of losing your message. A message you send while Otto is still finishing its answer gets a reply of its own, in a chat with Otto, in the builder and in Memory. A chat open in another tab shows new replies without a reload, and after you press Stop, your next message goes straight through. (#17369, #17249, #17251, #16504, #17365, #17292)
> ---
> **🔒 Security**
> …

### [autogpt-platform-beta-v0.12.0](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.0) — 🚀 AutoGPT Platform v0.12.0
<sub>2026-11-19 · 21d ago</sub>

> **⚠️ Breaking change**
> **The frontend no longer reads `TRUST_X_FORWARDED_FOR`** (#16530, @Pwuts). A self-hosted frontend that set it by hand gets no client IP from `X-Forwarded-For` for the sign-in IP log, IP blocks and per-visitor store search until `TRUSTED_PROXIES` lists the proxy in front of it. The single-container image and Vercel need nothing.
> **What to do:** if your frontend sets `TRUST_X_FORWARDED_FOR`, remove it and set `TRUSTED_PROXIES` to a comma-separated list of the addresses or CIDR ranges of the proxies in front of it. Until you do, the frontend logs a warning at start that the old setting is ignored. The same `TRUSTED_PROXIES` setting now also names the proxies for the backend and the External API's per-address limits, replacing `FORWARDED_ALLOW_IPS` and `TRUSTED_PROXY_COUNT`, which keep working but are deprecated; behind your own reverse proxy, the single-container image takes it too. See [Client IP Addresses](https://github.com/Significant-Gravitas/AutoGPT/blob/master/docs/platform/client-ip.md).
> ---
> **✨ Highlights**
> - **Get started faster.** Signing up takes fewer steps (no more typing your password twice), the sign-up and login pages show up right away, and setup no longer gets stuck on "Loading your setup…". Sign up with Google and you can connect Gmail, Drive and Calendar in the same step. (#16829, #16831, #16968, #16845, #16877)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [fix(repo): fix seven edge cases in the Discord roles Worker (#17940)](https://github.com/Significant-Gravitas/AutoGPT/commit/dd86b10f928c32b8bf9d8276b4470a47853342ee) | ntindle |
| 2026-12-09 | [ci(repo): give the roles Worker the GitHub Linked role's id (#17941)](https://github.com/Significant-Gravitas/AutoGPT/commit/1a6a89212e16b7957eeaeb203eef7c29f24e9752) | ntindle |
| 2026-12-09 | [ci(platform): remove only a deleted release's Discord post when its t…](https://github.com/Significant-Gravitas/AutoGPT/commit/53c106aa9dfdafd71fd33a605d598b4a63be0dec) | ntindle |
| 2026-12-09 | [ci(repo): put the roles Worker's setup ids in wrangler.jsonc (#17939)](https://github.com/Significant-Gravitas/AutoGPT/commit/ef6cfb8b9261877b845ae50a04d8daeb59d2e724) | ntindle |
| 2026-12-09 | [fix(backend): keep a retired Graphiti reranker's OpenRouter variant (…](https://github.com/Significant-Gravitas/AutoGPT/commit/242d5d503a196715b272b37c0027e11ff1fe1cb5) | kcze |
| 2026-12-09 | [feat(backend): add DeepSeek V4 Pro, Command A+, MiniMax M3.1 Flash an…](https://github.com/Significant-Gravitas/AutoGPT/commit/5876e5e3bbf9fcb9115eb5247f792298d692877a) | kcze |
| 2026-12-09 | [feat(repo): give GitHub contributors Discord roles for their pull req…](https://github.com/Significant-Gravitas/AutoGPT/commit/0a100fe554f99a04145df62976ae6d2445a2d3b3) | ntindle |
| 2026-12-09 | [ci(platform): post each release's highlights to Discord #announcement…](https://github.com/Significant-Gravitas/AutoGPT/commit/ed54ff5b1b83e1145ff0084c0767db6d63b0de07) | ntindle |
| 2026-12-09 | [fix(backend): move Stagehand, Codex and internal callers off models O…](https://github.com/Significant-Gravitas/AutoGPT/commit/1a137bbb2bb3d611032c357f2eaa6bc9a0a82ba6) | kcze |
| 2026-12-09 | [feat(blocks): add a HeyGen avatar video block (continues #13522) (#17…](https://github.com/Significant-Gravitas/AutoGPT/commit/c1ef4da992eb167bea809d030da39173976a20a2) | kcze |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
