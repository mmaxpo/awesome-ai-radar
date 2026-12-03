# garrytan/gstack

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/garrytan/gstack)

> Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Garry Tan's Claude Code setup: 23 opinionated role tools |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 143.3k |
| 🍴 **Forks** | 21.2k |
| 🐞 **Open issues + PRs** | [54](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.106.5.0](https://github.com/garrytan/gstack/releases/tag/v1.106.5.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 291.6 MB |

## 📦 Recent releases

### [v1.106.5.0](https://github.com/garrytan/gstack/releases/tag/v1.106.5.0) — gstack v1.106.5.0
<sub>2026-12-02 · today</sub>

> **gstack v1.106.5.0**
> **What's new**
> - Google model families & escalation policy: Added Google `neon` (`gemini-4-neon`) and `carbon` (`gemini-4-carbon`) alongside Anthropic and OpenAI in `lib/model-families.ts` and `lib/model-catalog.ts`, plus `auto_escalate` in `bin/gstack-config` and `lib/model-policy.ts` (default `on`, opt out via `gstack-config set auto_escalate off` or `GSTACK_AUTO_ESCALATE=off`). ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Lightweight workflow hooks & docs: Added concise hooks calling `bin/gstack-models classify` in `/autoplan`, `/gstack-ship`, and the Capy factory/captain guides without adding any new skill file or raising any skill size pin, and documented the policy in `docs/model-policy.md`. ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Restored the compact AskUserQuestion decision-brief markers (`ELI10:`, `Recommendation: X because <why>`, `Pros / cons:` with `✅`/`❌`, `Net:`, `options differ in kind`, and option label `(recommended)`) inline in the default lean skill preamble while staying within the 1,400-byte budget. ([#5005](https://github.com/garrytan/gstack/pull/5005))
> - Browse now wraps `cookies` output in untrusted page content markers, and `/setup-gbrain` keeps MCP and Supabase bearer tokens off `curl` command lines. ([#5006](https://github.com/garrytan/gstack/pull/5006))
> …

### [v1.106.1.0](https://github.com/garrytan/gstack/releases/tag/v1.106.1.0) — gstack v1.106.1.0
<sub>2026-12-01 · yesterday</sub>

> **gstack v1.106.1.0**
> **What's new**
> - `/retro` now drafts a weekly "Three things that changed" digest in `docs/weekly/`, alongside an optional local social draft that is never auto-posted. ([#4954](https://github.com/garrytan/gstack/pull/4954))
> - Every documentation page in `docs/` now has a reader-grouped index (`docs/README.md`), an automated completeness check, and a written assessment of hosting a dedicated docs site. ([#4958](https://github.com/garrytan/gstack/pull/4958))
> - `gstack-factory-scorecard --plumbing-paths <glob,glob>` adds a self-plumbing PR share line. ([#4953](https://github.com/garrytan/gstack/pull/4953))
> - `/ubicloud` can clean up leftover VMs from any owner once their own time limit has passed. ([#4952](https://github.com/garrytan/gstack/pull/4952))
> …

### [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — gstack v1.105.4.0
<sub>2026-11-30 · 2d ago</sub>

> **gstack v1.105.4.0 (regression release)**
> **Regression release:** `#4923: worked in v1.104.5.0: /gstack-ship failed closed with APPROVAL_DIFF_UNREADABLE on pull requests touching files with tabs` (verified: #4923 carries the regression label and commit 72eb8c3bb551 references it; v1.104.5.0 (0b7af8acfd27) is an earlier stable release). Every version since the previous release ships with it.
> **Fixes**
> - `/gstack-ship` no longer refuses a valid pull request that touches a file with tabs in it, such as a TSV file, a Makefile or Go code. ([#4923](https://github.com/garrytan/gstack/pull/4923))
> - QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge. ([#4922](https://github.com/garrytan/gstack/pull/4922))
> [Compare v1.105.3.0...v1.105.4.0](https://github.com/garrytan/gstack/compare/v1.105.3.0...v1.105.4.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.105.4.0/CHANGELOG.md)

### [v1.105.3.0](https://github.com/garrytan/gstack/releases/tag/v1.105.3.0) — gstack v1.105.3.0
<sub>2026-11-30 · 2d ago</sub>

> **gstack v1.105.3.0**
> **What's new**
> - /setup-gbrain now indexes your repo with gbrain 0.60 and works with Codex and `gbrain setup claude-code`. ([#4914](https://github.com/garrytan/gstack/pull/4914))
> - Memory ingest now finds your Claude Code and Codex transcripts when they live outside the home folder. ([#4913](https://github.com/garrytan/gstack/pull/4913))
> - The stable release now holds back a commit that the weekly benchmark measured as worse than the current stable release. ([#4910](https://github.com/garrytan/gstack/pull/4910))
> - /make-pdf now gets picked when you ask for any PDF, not only when you hand it a markdown file. ([#4900](https://github.com/garrytan/gstack/pull/4900))
> …

### [v1.104.5.0](https://github.com/garrytan/gstack/releases/tag/v1.104.5.0) — gstack v1.104.5.0
<sub>2026-11-29 · 3d ago</sub>

> **gstack v1.104.5.0**
> **What's new**
> - When `/gstack-ship`'s second-model review runs on Codex, it now counts as a second-model review. ([#4889](https://github.com/garrytan/gstack/pull/4889))
> - `browse` can now keep untrusted pages off your machine and private network. ([#4888](https://github.com/garrytan/gstack/pull/4888))
> - A repo can now keep browser end-to-end tests that need running servers out of the pre-merge test run, wherever the tests live. ([#4885](https://github.com/garrytan/gstack/pull/4885))
> - A file deleted or renamed after the final review can now ship as a ruled note, like an edit. ([#4884](https://github.com/garrytan/gstack/pull/4884))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Split troubleshooting and release docs, add first-sprint tutorial, an…](https://github.com/garrytan/gstack/commit/10de133db5a483dbc6210b586a8cc7bdd4272437) | garrytan |
| 2026-12-03 | [Update README install accuracy and measured results (GST-4904) (#5031)](https://github.com/garrytan/gstack/commit/3cff5ea0b49ff21f1037058151cd19617ac48db9) | garrytan |
| 2026-12-03 | [Update model error suggestions, document legacy overlays, and add ful…](https://github.com/garrytan/gstack/commit/b958876945e5a5cf8f4df12de85a424f38d59766) | garrytan |
| 2026-12-03 | [Align documentation with the Core-10 default install (GST-4885) (#5027)](https://github.com/garrytan/gstack/commit/11fbbb3eca5951213a179ddc17227b07836cd19e) | garrytan |
| 2026-12-03 | [Fix stale documentation, review checklist guidance, and broken design…](https://github.com/garrytan/gstack/commit/e4f2dbaef96ffc4c532695c0141340b8cc1bdb76) | garrytan |
| 2026-12-02 | [Add opt-in /digital-twin skill, local E2E verifier, and additive setu…](https://github.com/garrytan/gstack/commit/1179ab341bd166ba74afbc1ed681b52ce8a3b716) | garrytan |
| 2026-12-02 | [Replace 100%-coverage test bootstrap with behavior-first rules and he…](https://github.com/garrytan/gstack/commit/6293b11f50a2ee6ffec050ad69a0e677066a8e4f) | garrytan |
| 2026-12-02 | [Stop skill routing from firing on side-session events and past-tense …](https://github.com/garrytan/gstack/commit/7706b2e40f1d765ee9bdada4382327e0b7e17391) | garrytan |
| 2026-12-02 | [Fix Windows Codex CLI launch failures and issue-links guard execution…](https://github.com/garrytan/gstack/commit/dc0be2418df003d79f8abcaf43e68ee32836d7a0) | garrytan |
| 2026-12-02 | [Fix /build-check reading gstack:verify: from CRLF CLAUDE.md files (GS…](https://github.com/garrytan/gstack/commit/99085df9585eb867411c0fe965322a91bd09a224) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
