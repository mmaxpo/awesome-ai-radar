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
| ⭐ **Stars** | 142.7k |
| 🍴 **Forks** | 21.2k |
| 🐞 **Open issues + PRs** | [44](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 5% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.109.0.0](https://github.com/garrytan/gstack/releases/tag/v1.109.0.0) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 295.9 MB |

## 📦 Recent releases

### [v1.109.0.0](https://github.com/garrytan/gstack/releases/tag/v1.109.0.0) — gstack v1.109.0.0
<sub>2026-12-06 · today</sub>

> **gstack v1.109.0.0**
> **What's new**
> - Document daily issue-intake triage, cross-repository `/spec` issue filing, and multi-agent planning guidelines (thanks @ElNeMeR70): - Add a daily issue-intake automation template (`captain/templates/automation-issue-intake.md`) and document the triage schedule for both Capy and standalone setups in `docs/triage.md`. - Document how `/spec` files issues into another repository your team owns via `GH_REPO` or `gh repo set-default`, including `--repo-visibility`, exit `3` fallback handling, and Capy `HOST_PUBLISH:` hand-off in `spec/sections/gate-and-file.md.tmpl`. - Clarify how workers handle mid-build findings that invalidate an approved plan, when to escalate `/autoplan` from `--kind feature` to `--full`, and when to start with `/office-hours` or `/plan-ceo-review`. ([#5093](https://github.com/garrytan/gstack/pull/5093))
> - Hardened decision-preservation and restore-backfill edge cases in `bin/gstack-context-checkpoint`: - Recognized non-code Q&A placeholders such as `No code changes` (and qualified variants like `No code changes (Q&A only)`) as stub entries so short inquiry turns merge still-open active decisions, reversals, and open promises into the saved file without keeping placeholder text. - Let `--replace` checkpoints seed their own new decisions, reversals, and promises for later stub saves and restores while still blocking older pre-replace history. - Accumulated reversals across intermediate checkpoints during multi-hop `restore` backfill so an intermediate reversal keeps older superseded decisions and promises suppressed. - Pruned contradicted prior opposite reversal lines when a decision is re-reversed (while keeping unrelated reversals intact), honored explicit `Open Promises: None` on dirty-checkout same-HEAD restores, deduplicated overlapping promises in sparse-stub restore backfills, ranked same-second `--clear`/`--replace` checkpoints ahead of older same-second saves on default restore, and removed the 200-file pre-branch cap during `save` discovery. ([#5109](https://github.com/garrytan/gstack/pull/5109))
> - Prevented JSONL append data loss when an existing log file's last line lacks a trailing newline, and unblocked the `v1.27.0.0` upgrade migration when a user's brain repository has a custom name (thanks @Barack-zero-to-one): - `appendJsonl` in `lib/jsonl-store.ts` now checks the last byte of an existing non-empty file over the same `O_APPEND` file descriptor and prepends a newline when missing, keeping both the previous record and the newly written record readable across decision logs, evidence stores, memory helpers, and redaction audit logs. - `gstack-upgrade/migrations/v1.27.0.0.sh` now inspects the repository name recorded in the remote URL before attempting a GitHub rename, skipping the rename when the repository uses a custom name so `./setup` and `/gstack-upgrade` finish cleanly and later migrations run. ([#5095](https://github.com/garrytan/gstack/pull/5095))
> - `/land-and-deploy` and `/landing-report` now read pinned version files, and `/spec` now anchors code references by symbol or section (thanks @mikhailsal and @harsha0602): - Added `gstack-version-bump at <ref>` and updated `/land-and-deploy` Step 3.4 and `/landing-report` Step 2 to use it instead of reading `<ref>:VERSION` directly, so repositories pinning their version in `package.json` or another file through `.gstack/version-path` run duplicate-version drift checks and show real version labels instead of `unavailable: bad version` or `0.0.0.0`. - Updated `/spec` discovery, Current State, Files Reference, and Full Inventory guidance to cite repo-relative paths with symbol or section names (and commit-pinned line links when exact code is evidence) instead of bare line numbers that drift after later edits. ([#5104](https://github.com/garrytan/gstack/pull/5104))
> …

### [v1.107.0.0](https://github.com/garrytan/gstack/releases/tag/v1.107.0.0) — gstack v1.107.0.0
<sub>2026-12-03 · 2d ago</sub>

> **gstack v1.107.0.0**
> **What's new**
> - **Opt-in `/digital-twin` skill, local E2E verifier, and additive `--add-include` setup:** Added the opt-in `/digital-twin` skill (`dev-tools` pack; install without replacing saved packs via `./setup --add-include digital-twin`) with sharpened Claude Code and Codex triggers, the `bin/gstack-e2e-receipt` CLI (`run`, `verify`, `summarize`, `import`, `demo`, `prune`, `schema`) with fail-closed loopback-only `BASE_URL` checks and chunked secret scanning, an offline zero-key Stripe webhook demo, and optional `.gstack/e2e.json` verification in `/gstack-ship`. ([#5021](https://github.com/garrytan/gstack/pull/5021), [#5040](https://github.com/garrytan/gstack/pull/5040))
> - **Behavior-first testing and headless E2E defaults:** Replaced legacy 100%-coverage test bootstrap boilerplate in `/gstack-ship` and `/design-review` with behavior-first, contract-and-invariant testing rules, adding an upgrade check for existing `CLAUDE.md` and `TESTING.md` files and routing multi-service API, webhook, CLI, and worker `[→E2E]` paths to headless programmatic E2E with local twins instead of defaulting every E2E test to a browser framework. ([#5015](https://github.com/garrytan/gstack/pull/5015))
> - **Opt-in model auto-escalation (default off):** Changed `auto_escalate` default from `on` to `off` across `bin/gstack-config`, `lib/model-policy.ts`, skill templates, and docs until solve-rate and cost measurements establish that escalated runs earn their cost. ([#5028](https://github.com/garrytan/gstack/pull/5028))
> - **Documentation overhaul aligned with Core-10 defaults:** Made the `/browse` `CLAUDE.md` rule conditional on opting into the `browser` pack, updated `README.md` install accuracy and measured results, added the Core-10 first-sprint tutorial (`docs/tutorial-first-sprint.md`), split `docs/troubleshooting.md` so user fixes sit at the top while maintainer codes live in `crew/docs/troubleshooting.md`, reordered `docs/releases.md` around update channels (`stable` vs. `main`), added a Full run column to `docs/context-bill.md`, updated model-overlay suggestions to current canonical Claude model IDs, and fixed stale links and counts across the docs. ([#5027](https://github.com/garrytan/gstack/pull/5027), [#5029](https://github.com/garrytan/gstack/pull/5029), [#5030](https://github.com/garrytan/gstack/pull/5030), [#5031](https://github.com/garrytan/gstack/pull/5031), [#5034](https://github.com/garrytan/gstack/pull/5034))
> …

### [v1.106.5.0](https://github.com/garrytan/gstack/releases/tag/v1.106.5.0) — gstack v1.106.5.0
<sub>2026-12-02 · 3d ago</sub>

> **gstack v1.106.5.0**
> **What's new**
> - Google model families & escalation policy: Added Google `neon` (`gemini-4-neon`) and `carbon` (`gemini-4-carbon`) alongside Anthropic and OpenAI in `lib/model-families.ts` and `lib/model-catalog.ts`, plus `auto_escalate` in `bin/gstack-config` and `lib/model-policy.ts` (default `on`, opt out via `gstack-config set auto_escalate off` or `GSTACK_AUTO_ESCALATE=off`). ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Lightweight workflow hooks & docs: Added concise hooks calling `bin/gstack-models classify` in `/autoplan`, `/gstack-ship`, and the Capy factory/captain guides without adding any new skill file or raising any skill size pin, and documented the policy in `docs/model-policy.md`. ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Restored the compact AskUserQuestion decision-brief markers (`ELI10:`, `Recommendation: X because <why>`, `Pros / cons:` with `✅`/`❌`, `Net:`, `options differ in kind`, and option label `(recommended)`) inline in the default lean skill preamble while staying within the 1,400-byte budget. ([#5005](https://github.com/garrytan/gstack/pull/5005))
> - Browse now wraps `cookies` output in untrusted page content markers, and `/setup-gbrain` keeps MCP and Supabase bearer tokens off `curl` command lines. ([#5006](https://github.com/garrytan/gstack/pull/5006))
> …

### [v1.106.1.0](https://github.com/garrytan/gstack/releases/tag/v1.106.1.0) — gstack v1.106.1.0
<sub>2026-12-01 · 5d ago</sub>

> **gstack v1.106.1.0**
> **What's new**
> - `/retro` now drafts a weekly "Three things that changed" digest in `docs/weekly/`, alongside an optional local social draft that is never auto-posted. ([#4954](https://github.com/garrytan/gstack/pull/4954))
> - Every documentation page in `docs/` now has a reader-grouped index (`docs/README.md`), an automated completeness check, and a written assessment of hosting a dedicated docs site. ([#4958](https://github.com/garrytan/gstack/pull/4958))
> - `gstack-factory-scorecard --plumbing-paths <glob,glob>` adds a self-plumbing PR share line. ([#4953](https://github.com/garrytan/gstack/pull/4953))
> - `/ubicloud` can clean up leftover VMs from any owner once their own time limit has passed. ([#4952](https://github.com/garrytan/gstack/pull/4952))
> …

### [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — gstack v1.105.4.0
<sub>2026-11-30 · 6d ago</sub>

> **gstack v1.105.4.0 (regression release)**
> **Regression release:** `#4923: worked in v1.104.5.0: /gstack-ship failed closed with APPROVAL_DIFF_UNREADABLE on pull requests touching files with tabs` (verified: #4923 carries the regression label and commit 72eb8c3bb551 references it; v1.104.5.0 (0b7af8acfd27) is an earlier stable release). Every version since the previous release ships with it.
> **Fixes**
> - `/gstack-ship` no longer refuses a valid pull request that touches a file with tabs in it, such as a TSV file, a Makefile or Go code. ([#4923](https://github.com/garrytan/gstack/pull/4923))
> - QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge. ([#4922](https://github.com/garrytan/gstack/pull/4922))
> [Compare v1.105.3.0...v1.105.4.0](https://github.com/garrytan/gstack/compare/v1.105.3.0...v1.105.4.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.105.4.0/CHANGELOG.md)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Add repo-committed append-only decision log mode with merge-conflict-…](https://github.com/garrytan/gstack/commit/bb0482d76676074cce9c96cd003a6f3049580c7d) | garrytan |
| 2026-12-06 | [Run small low-risk /review diffs in one inline pass (GST-5295) (#5121)](https://github.com/garrytan/gstack/commit/a6c0dbe596abf5154476e2ccbb9d47c4601070df) | garrytan |
| 2026-12-06 | [Fix gbrain overlapping_path sync crash and skill-load preamble dedup …](https://github.com/garrytan/gstack/commit/584e830203a397b19f3d7b1aa2d73c4761666d3a) | garrytan |
| 2026-12-06 | [Harden gstack-doctor --scan-repo Compose, TOML, and Unicode edge case…](https://github.com/garrytan/gstack/commit/905a8917c62ab39b13b3b05160fe8b9ab04ce75a) | garrytan |
| 2026-12-06 | [Add gskills and gstack Core-10 coexistence contract tests (GST-5271) …](https://github.com/garrytan/gstack/commit/b09c2141c2129724151f057c9a06b0dbe68354bb) | garrytan |
| 2026-12-06 | [Add static repository trap scanner to gstack-doctor --scan-repo (GST-…](https://github.com/garrytan/gstack/commit/a28919df9bd16ecc130599f1ceef33527508aa8b) | garrytan |
| 2026-12-06 | [v1.109.0.0 release (#5113)](https://github.com/garrytan/gstack/commit/5a0f2a3f69db9f9da6bdc092d9631d7f2afbcd1b) | garrytan |
| 2026-12-06 | [Accept edge-case-audit review log commands in exploratory QA harness …](https://github.com/garrytan/gstack/commit/6a1e5db4f58ffad883f3e75f063f2675538bc9c0) | garrytan |
| 2026-12-06 | [Add opt-in /port skill and deterministic migration CLI (PR 1) (#5086)](https://github.com/garrytan/gstack/commit/c918bccb18f8ce528c51d7fbfb17caacf581eda9) | garrytan |
| 2026-12-06 | [Publish confirmed held-out /review benchmark results in docs/context-…](https://github.com/garrytan/gstack/commit/6b90865e40555a6ae106a2afdf9473b74b172e89) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
