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
| 🐞 **Open issues + PRs** | [856](https://github.com/Significant-Gravitas/AutoGPT/issues) |
| 💻 **Languages** | Python 67% · TypeScript 31% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `openai` `python` `artificial-intelligence` `autonomous-agents` `agentic-ai` `agents` `llm` `claude` `gpt` `ai-agents` `automation` `mcp` `no-code` `self-hosted` `workflow-automation` `agentic-workflow` `ai-agent-builder` `mcp-client` `n8n-alternative` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-03-16 |
| 📦 **Latest release** | [autogpt-platform-beta-v0.12.2](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.2) — 2026-12-02 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 711.9 MB |
| 🌐 **Website** | https://agpt.co |

## 📦 Recent releases

### [preview-seed-fixture](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/preview-seed-fixture) — Preview seed fixture (rolling) _(pre-release)_
<sub>2026-08-06 · 4mo ago</sub>

> Rolling, fully SYNTHETIC preview-database seed fixture baked from dev@9e38cb37bf12 (migration head: 20261206120100_add_onboarding_interview_takes). Preview environments restore fixture.dump.gz (custom-format, gzipped, platform schema only, including _prisma_migrations) BEFORE running a PR's own migrations, so schema changes run against populated tables. RESTORE: apply restore-preamble.sql to the target database first (it creates the platform schema and installs the vector + pg_trgm extensions into it, which pg_dump --schema=platform omits), then run 'gunzip -c fixture.dump.gz | pg_restore -d <db> --no-owner' WITHOUT --exit-on-error (the dump's own CREATE SCHEMA collides benignly with the preamble's). SECURITY INVARIANT: this bake holds no cloud credentials and has no read path to any real database — it runs entirely against a throwaway Postgres container and contains only synthetic rows (Faker-generated, plus the hand-written preview marketplace) and the already-public marketplace agent exports checked into autogpt_platform/backend/agents/. This asset is regenerated on every eligible dev push and weekly; treat it as disposable.

### [autogpt-platform-beta-v0.12.2](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.2) — 🚀 AutoGPT Platform v0.12.2
<sub>2026-12-02 · 6d ago</sub>

> **🔥 What's New?**
> **New Features**
> - **#16861** - Otto drives the desktop browser through a fixed action set (by @kcze)
> - **#17450** - Mobile chat actions, expert management, routine notices, native connects, settings and analytics (by @0ubbe)
> - **#17641** - Choose where a chat runs from the composer (by @ntindle)
> - **#17539** - Build the Local PC companion as a download that needs no Python (by @ntindle)
> …

### [autogpt-platform-beta-v0.12.1](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.1) — 🚀 AutoGPT Platform v0.12.1
<sub>2026-11-26 · 12d ago</sub>

> **✨ Highlights**
> - **Connected from the moment you sign in.** Continue with Google or Continue with Microsoft now connects your email, files and calendar on the same screen, so Otto can use them from your first chat with no extra setup step. (#16882)
> - **More services for Otto.** Otto can now connect to Attio and Neon. Skills show each service under its own name and logo, and recognise a service you've already connected instead of asking you to connect it again. (#16950, #17265, #17340, #17333, #17347)
> - **Chats that keep up with you.** If your connection drops as you hit Send, Otto now offers Send again instead of losing your message. A message you send while Otto is still finishing its answer gets a reply of its own, in a chat with Otto, in the builder and in Memory. A chat open in another tab shows new replies without a reload, and after you press Stop, your next message goes straight through. (#17369, #17249, #17251, #16504, #17365, #17292)
> ---
> **🔒 Security**
> …

### [autogpt-platform-beta-v0.12.0](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.0) — 🚀 AutoGPT Platform v0.12.0
<sub>2026-11-19 · 18d ago</sub>

> **⚠️ Breaking change**
> **The frontend no longer reads `TRUST_X_FORWARDED_FOR`** (#16530, @Pwuts). A self-hosted frontend that set it by hand gets no client IP from `X-Forwarded-For` for the sign-in IP log, IP blocks and per-visitor store search until `TRUSTED_PROXIES` lists the proxy in front of it. The single-container image and Vercel need nothing.
> **What to do:** if your frontend sets `TRUST_X_FORWARDED_FOR`, remove it and set `TRUSTED_PROXIES` to a comma-separated list of the addresses or CIDR ranges of the proxies in front of it. Until you do, the frontend logs a warning at start that the old setting is ignored. The same `TRUSTED_PROXIES` setting now also names the proxies for the backend and the External API's per-address limits, replacing `FORWARDED_ALLOW_IPS` and `TRUSTED_PROXY_COUNT`, which keep working but are deprecated; behind your own reverse proxy, the single-container image takes it too. See [Client IP Addresses](https://github.com/Significant-Gravitas/AutoGPT/blob/master/docs/platform/client-ip.md).
> ---
> **✨ Highlights**
> - **Get started faster.** Signing up takes fewer steps (no more typing your password twice), the sign-up and login pages show up right away, and setup no longer gets stuck on "Loading your setup…". Sign up with Google and you can connect Gmail, Drive and Calendar in the same step. (#16829, #16831, #16968, #16845, #16877)
> …

### [autogpt-platform-beta-v0.11.3](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.11.3)
<sub>2026-11-15 · 23d ago</sub>

> **🚀 Release `autogpt-platform-beta-v0.11.3`**
> **Date:** November 15, 2026
> ---
> **🔒 Security**
> This release fixes several privately reported security issues. We'll publish the advisories once the fixes are live in production.
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [dx(platform): add an Android APK build pointed at production (#17651)](https://github.com/Significant-Gravitas/AutoGPT/commit/835eab3dfedacd392c73bd48cbdee6ef4187d926) | 0ubbe |
| 2026-12-02 | [fix(backend): stop long prompts on 1M-window OpenAI models billing be…](https://github.com/Significant-Gravitas/AutoGPT/commit/8d1ea05fc64fcbf5caa06a23ebb94b6bf7d8099c) | kcze |
| 2026-12-02 | [chore(backend/deps): bump e2b from 2.56.0 to 2.64.0 in /autogpt_platf…](https://github.com/Significant-Gravitas/AutoGPT/commit/db5a77c7fa1f20a44855384fc3cba3f87032f9a9) | dependabot[bot] |
| 2026-12-02 | [fix(backend): switch off the Llama API and Groq Llama models in the L…](https://github.com/Significant-Gravitas/AutoGPT/commit/c406cdb043a5ebf7efeec94e5f4a45b5ad795557) | kcze |
| 2026-12-02 | [fix(backend): bump pyasn1 to 0.6.5 (#16555)](https://github.com/Significant-Gravitas/AutoGPT/commit/23189cee553c69fa8faaf36d8c9f184bcee5f707) | kcze |
| 2026-12-02 | [chore(backend/deps): bump e2b-code-interpreter from 2.10.4 to 2.11.10…](https://github.com/Significant-Gravitas/AutoGPT/commit/b0b9b71bb77f25d7496a8f0c511f374903b8b739) | dependabot[bot] |
| 2026-12-02 | [fix(frontend): avoid incorrect annual recurrence summaries (#17117)](https://github.com/Significant-Gravitas/AutoGPT/commit/3291082b7b24133cfbf197e7e885a2be99f21ebc) | haranishi |
| 2026-12-02 | [fix(blocks): sample weighted data without duplicates (#16632)](https://github.com/Significant-Gravitas/AutoGPT/commit/a87839c0af26c6ed01c57ef4eacc52b1fd227744) | HhH666-ux |
| 2026-12-02 | [fix(blocks): return a clear error for an out-of-range Get Current Dat…](https://github.com/Significant-Gravitas/AutoGPT/commit/4e7089211e893ca8eaa619c2aa13a6aeacebd3f2) | fuadsn |
| 2026-12-01 | [dx(frontend): COMPONENTS.md, a generated catalog of every shared comp…](https://github.com/Significant-Gravitas/AutoGPT/commit/cbe52fb30a1add74f55392eada5f6dc6696b2855) | Abhi1992002 |

[See all commits ↗](https://github.com/Significant-Gravitas/AutoGPT/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Significant-Gravitas/AutoGPT.git
```
