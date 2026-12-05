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
| ⭐ **Stars** | 142.6k |
| 🍴 **Forks** | 21.2k |
| 🐞 **Open issues + PRs** | [56](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.107.0.0](https://github.com/garrytan/gstack/releases/tag/v1.107.0.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 294.1 MB |

## 📦 Recent releases

### [v1.107.0.0](https://github.com/garrytan/gstack/releases/tag/v1.107.0.0) — gstack v1.107.0.0
<sub>2026-12-03 · yesterday</sub>

> **gstack v1.107.0.0**
> **What's new**
> - **Opt-in `/digital-twin` skill, local E2E verifier, and additive `--add-include` setup:** Added the opt-in `/digital-twin` skill (`dev-tools` pack; install without replacing saved packs via `./setup --add-include digital-twin`) with sharpened Claude Code and Codex triggers, the `bin/gstack-e2e-receipt` CLI (`run`, `verify`, `summarize`, `import`, `demo`, `prune`, `schema`) with fail-closed loopback-only `BASE_URL` checks and chunked secret scanning, an offline zero-key Stripe webhook demo, and optional `.gstack/e2e.json` verification in `/gstack-ship`. ([#5021](https://github.com/garrytan/gstack/pull/5021), [#5040](https://github.com/garrytan/gstack/pull/5040))
> - **Behavior-first testing and headless E2E defaults:** Replaced legacy 100%-coverage test bootstrap boilerplate in `/gstack-ship` and `/design-review` with behavior-first, contract-and-invariant testing rules, adding an upgrade check for existing `CLAUDE.md` and `TESTING.md` files and routing multi-service API, webhook, CLI, and worker `[→E2E]` paths to headless programmatic E2E with local twins instead of defaulting every E2E test to a browser framework. ([#5015](https://github.com/garrytan/gstack/pull/5015))
> - **Opt-in model auto-escalation (default off):** Changed `auto_escalate` default from `on` to `off` across `bin/gstack-config`, `lib/model-policy.ts`, skill templates, and docs until solve-rate and cost measurements establish that escalated runs earn their cost. ([#5028](https://github.com/garrytan/gstack/pull/5028))
> - **Documentation overhaul aligned with Core-10 defaults:** Made the `/browse` `CLAUDE.md` rule conditional on opting into the `browser` pack, updated `README.md` install accuracy and measured results, added the Core-10 first-sprint tutorial (`docs/tutorial-first-sprint.md`), split `docs/troubleshooting.md` so user fixes sit at the top while maintainer codes live in `crew/docs/troubleshooting.md`, reordered `docs/releases.md` around update channels (`stable` vs. `main`), added a Full run column to `docs/context-bill.md`, updated model-overlay suggestions to current canonical Claude model IDs, and fixed stale links and counts across the docs. ([#5027](https://github.com/garrytan/gstack/pull/5027), [#5029](https://github.com/garrytan/gstack/pull/5029), [#5030](https://github.com/garrytan/gstack/pull/5030), [#5031](https://github.com/garrytan/gstack/pull/5031), [#5034](https://github.com/garrytan/gstack/pull/5034))
> …

### [v1.106.5.0](https://github.com/garrytan/gstack/releases/tag/v1.106.5.0) — gstack v1.106.5.0
<sub>2026-12-02 · 2d ago</sub>

> **gstack v1.106.5.0**
> **What's new**
> - Google model families & escalation policy: Added Google `neon` (`gemini-4-neon`) and `carbon` (`gemini-4-carbon`) alongside Anthropic and OpenAI in `lib/model-families.ts` and `lib/model-catalog.ts`, plus `auto_escalate` in `bin/gstack-config` and `lib/model-policy.ts` (default `on`, opt out via `gstack-config set auto_escalate off` or `GSTACK_AUTO_ESCALATE=off`). ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Lightweight workflow hooks & docs: Added concise hooks calling `bin/gstack-models classify` in `/autoplan`, `/gstack-ship`, and the Capy factory/captain guides without adding any new skill file or raising any skill size pin, and documented the policy in `docs/model-policy.md`. ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Restored the compact AskUserQuestion decision-brief markers (`ELI10:`, `Recommendation: X because <why>`, `Pros / cons:` with `✅`/`❌`, `Net:`, `options differ in kind`, and option label `(recommended)`) inline in the default lean skill preamble while staying within the 1,400-byte budget. ([#5005](https://github.com/garrytan/gstack/pull/5005))
> - Browse now wraps `cookies` output in untrusted page content markers, and `/setup-gbrain` keeps MCP and Supabase bearer tokens off `curl` command lines. ([#5006](https://github.com/garrytan/gstack/pull/5006))
> …

### [v1.106.1.0](https://github.com/garrytan/gstack/releases/tag/v1.106.1.0) — gstack v1.106.1.0
<sub>2026-12-01 · 4d ago</sub>

> **gstack v1.106.1.0**
> **What's new**
> - `/retro` now drafts a weekly "Three things that changed" digest in `docs/weekly/`, alongside an optional local social draft that is never auto-posted. ([#4954](https://github.com/garrytan/gstack/pull/4954))
> - Every documentation page in `docs/` now has a reader-grouped index (`docs/README.md`), an automated completeness check, and a written assessment of hosting a dedicated docs site. ([#4958](https://github.com/garrytan/gstack/pull/4958))
> - `gstack-factory-scorecard --plumbing-paths <glob,glob>` adds a self-plumbing PR share line. ([#4953](https://github.com/garrytan/gstack/pull/4953))
> - `/ubicloud` can clean up leftover VMs from any owner once their own time limit has passed. ([#4952](https://github.com/garrytan/gstack/pull/4952))
> …

### [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — gstack v1.105.4.0
<sub>2026-11-30 · 5d ago</sub>

> **gstack v1.105.4.0 (regression release)**
> **Regression release:** `#4923: worked in v1.104.5.0: /gstack-ship failed closed with APPROVAL_DIFF_UNREADABLE on pull requests touching files with tabs` (verified: #4923 carries the regression label and commit 72eb8c3bb551 references it; v1.104.5.0 (0b7af8acfd27) is an earlier stable release). Every version since the previous release ships with it.
> **Fixes**
> - `/gstack-ship` no longer refuses a valid pull request that touches a file with tabs in it, such as a TSV file, a Makefile or Go code. ([#4923](https://github.com/garrytan/gstack/pull/4923))
> - QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge. ([#4922](https://github.com/garrytan/gstack/pull/4922))
> [Compare v1.105.3.0...v1.105.4.0](https://github.com/garrytan/gstack/compare/v1.105.3.0...v1.105.4.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.105.4.0/CHANGELOG.md)

### [v1.105.3.0](https://github.com/garrytan/gstack/releases/tag/v1.105.3.0) — gstack v1.105.3.0
<sub>2026-11-30 · 5d ago</sub>

> **gstack v1.105.3.0**
> **What's new**
> - /setup-gbrain now indexes your repo with gbrain 0.60 and works with Codex and `gbrain setup claude-code`. ([#4914](https://github.com/garrytan/gstack/pull/4914))
> - Memory ingest now finds your Claude Code and Codex transcripts when they live outside the home folder. ([#4913](https://github.com/garrytan/gstack/pull/4913))
> - The stable release now holds back a commit that the weekly benchmark measured as worse than the current stable release. ([#4910](https://github.com/garrytan/gstack/pull/4910))
> - /make-pdf now gets picked when you ask for any PDF, not only when you hand it a markdown file. ([#4900](https://github.com/garrytan/gstack/pull/4900))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [Install color-emoji font on openSUSE with zypper during setup (GST-51…](https://github.com/garrytan/gstack/commit/417dd983ca2a3e0000221e153bd0f95b6ad47f25) | garrytan |
| 2026-12-05 | [Document daily issue intake, cross-repo /spec filing, and planning bo…](https://github.com/garrytan/gstack/commit/e8a5a5c9973edb1dc308e4eb1c237e8ef162309d) | garrytan |
| 2026-12-05 | [Reframe review security prompts defensively to prevent safety refusal…](https://github.com/garrytan/gstack/commit/ef0818cae590ca3a07ab7f59850d27242593f93b) | garrytan |
| 2026-12-05 | [Improve /ci-audit retry budgeting, sampling, keep-file matching, CSV …](https://github.com/garrytan/gstack/commit/1660e6c449c1d0486963dcb76212d1c3adf206df) | garrytan |
| 2026-12-05 | [Fix review ruling clearance, mirror validation, and prose checks (#5089)](https://github.com/garrytan/gstack/commit/9e3a7ddfa51a013ca26c2921597309cdfa91d4b0) | garrytan |
| 2026-12-05 | [Accept common JSONL field aliases and show schema hints in gstack-rev…](https://github.com/garrytan/gstack/commit/679b8829215faa7f7462b164fd87f9e53834b387) | garrytan |
| 2026-12-05 | [Fix /gstack-ship review freshness checks and PR metadata updates (#5087)](https://github.com/garrytan/gstack/commit/cb001e99653b31f503197601bea54c523b861790) | garrytan |
| 2026-12-05 | [v1.108.0.0 release (#5078)](https://github.com/garrytan/gstack/commit/41750a2f55bce2636aad7a718440f50dfeab18e1) | garrytan |
| 2026-12-05 | [Mark /ci-audit changelog entry as a minor release (#5076)](https://github.com/garrytan/gstack/commit/7630ef9703e52b09913c3eaf1dc0dfbced466865) | garrytan |
| 2026-12-04 | [Add live /ci-audit runtime checks, billing CSV reconciliation, and we…](https://github.com/garrytan/gstack/commit/85a781b4c16c6c952a903c53422636ae1e9dedf8) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
