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
| ⭐ **Stars** | 143.0k |
| 🍴 **Forks** | 21.3k |
| 🐞 **Open issues + PRs** | [46](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.3 MB |

## 📦 Recent releases

### [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — gstack v1.109.2.0
<sub>2026-12-08 · today</sub>

> **gstack v1.109.2.0 (security release)**
> **Security release:** `Security cut for GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q (#5205 dompurify 3.5.1) plus Windows safety-hook fail-open fix (#5203)` (verified: commit a7786eff7afb names GHSA-hrxw-jjj6-2g2j). Every version since the previous release ships with it.
> **What's new**
> - Published two AI engineering research reports under `docs/research/` — a 30-day multi-agent engineering trace compendium (`docs/research/2026-12-month-agent-trace-compendium.md`) and a 15-entry (16-repository) open-source harness and empirical LLM survey on writing-as-thinking and fewer moving parts (`docs/research/2026-12-writing-and-simplicity-survey.md`) — with an index at `docs/research/README.md` linked from `docs/README.md`. ([#5212](https://github.com/garrytan/gstack/pull/5212))
> - Added the audited four-week software factory scorecard extract (`docs/research/2026-12-four-week-factory-audit.md`, covering Nov 7 to Dec 5, 2026) and linked its headline figures from `capy/README.md` while keeping the Oct 15 to 29, 2026 baseline intact. ([#5211](https://github.com/garrytan/gstack/pull/5211))
> - Declared `lib/diagram-render/dist/diagram-render.html` under `review_built` and `review_exclude_paths` in `.gstack/ship-policy.json` (raising `min_gstack_version` to `1.109.1.0`), so future deterministic rebuilds of the offline diagram-render bundle can be verified byte-for-byte in isolated staging and excluded from review diffs while keeping source inputs, lockfile, and `BUILD_INFO.json` in full review. ([#5201](https://github.com/garrytan/gstack/pull/5201))
> …

### [v1.109.1.0](https://github.com/garrytan/gstack/releases/tag/v1.109.1.0) — gstack v1.109.1.0
<sub>2026-12-08 · yesterday</sub>

> **gstack v1.109.1.0**
> **What's new**
> - Added the `ux_design` (alias `design`) model role to `gstack-models resolve` and the optional `ux_design_model` preference slot in `config.yaml` and `preferences.yaml` (falling back to `agent_model` or `host` when unset), plus aligned cross-modal evaluation judge guidance in `docs/model-policy.md`. ([#5192](https://github.com/garrytan/gstack/pull/5192))
> - Extended `/port` (`bin/gstack-port`) with target-driven slice planning (`gstack-port plan --verify`), dependency graph cutting (`edges_cmd`), deterministic text-cutting fixes (block comments, multi-line strings, balanced brackets, whole newly added files), and workspace-safe scratch worktree verification. ([#5166](https://github.com/garrytan/gstack/pull/5166))
> - Added `bin/gstack-ablation-audit`, a zero-dependency CLI for auditing agent instruction ablations across three subcommands: `audit-transcripts` (workspace-scoped Claude Code and Codex JSONL file-open accounting, unobserved on-demand skill protection, and contamination leak detection), `blind-pack` (deterministic `Arm X` / `Arm Y` diff anonymization with a separate unblind key, residual leak scan, and verbosity-bias telemetry), and `check-bounds` (Intention-to-Treat before Per-Protocol reporting with baseline ceiling, floor, and noise-band cut refusals). ([#5139](https://github.com/garrytan/gstack/pull/5139))
> - Added 10 deterministic static checks to `gstack-design-lint` covering HTML metadata (`duplicate-meta-tag`, `relative-og-image`, `og-canonical-mismatch`, `invalid-json-ld`), accessibility (`unlabeled-icon-button`, `positive-tabindex`, `clickable-non-interactive`, `unlabeled-form-control`), and motion performance (`static-will-change`, `continuous-blur-animation`), and tightened the design ship floor to require absolute social image URLs, matching `og:url`/`canonical` tags, and never blocking paste in text fields. ([#5127](https://github.com/garrytan/gstack/pull/5127))
> …

### [v1.109.0.0](https://github.com/garrytan/gstack/releases/tag/v1.109.0.0) — gstack v1.109.0.0
<sub>2026-12-06 · 3d ago</sub>

> **gstack v1.109.0.0**
> **What's new**
> - Document daily issue-intake triage, cross-repository `/spec` issue filing, and multi-agent planning guidelines (thanks @ElNeMeR70): - Add a daily issue-intake automation template (`captain/templates/automation-issue-intake.md`) and document the triage schedule for both Capy and standalone setups in `docs/triage.md`. - Document how `/spec` files issues into another repository your team owns via `GH_REPO` or `gh repo set-default`, including `--repo-visibility`, exit `3` fallback handling, and Capy `HOST_PUBLISH:` hand-off in `spec/sections/gate-and-file.md.tmpl`. - Clarify how workers handle mid-build findings that invalidate an approved plan, when to escalate `/autoplan` from `--kind feature` to `--full`, and when to start with `/office-hours` or `/plan-ceo-review`. ([#5093](https://github.com/garrytan/gstack/pull/5093))
> - Hardened decision-preservation and restore-backfill edge cases in `bin/gstack-context-checkpoint`: - Recognized non-code Q&A placeholders such as `No code changes` (and qualified variants like `No code changes (Q&A only)`) as stub entries so short inquiry turns merge still-open active decisions, reversals, and open promises into the saved file without keeping placeholder text. - Let `--replace` checkpoints seed their own new decisions, reversals, and promises for later stub saves and restores while still blocking older pre-replace history. - Accumulated reversals across intermediate checkpoints during multi-hop `restore` backfill so an intermediate reversal keeps older superseded decisions and promises suppressed. - Pruned contradicted prior opposite reversal lines when a decision is re-reversed (while keeping unrelated reversals intact), honored explicit `Open Promises: None` on dirty-checkout same-HEAD restores, deduplicated overlapping promises in sparse-stub restore backfills, ranked same-second `--clear`/`--replace` checkpoints ahead of older same-second saves on default restore, and removed the 200-file pre-branch cap during `save` discovery. ([#5109](https://github.com/garrytan/gstack/pull/5109))
> - Prevented JSONL append data loss when an existing log file's last line lacks a trailing newline, and unblocked the `v1.27.0.0` upgrade migration when a user's brain repository has a custom name (thanks @Barack-zero-to-one): - `appendJsonl` in `lib/jsonl-store.ts` now checks the last byte of an existing non-empty file over the same `O_APPEND` file descriptor and prepends a newline when missing, keeping both the previous record and the newly written record readable across decision logs, evidence stores, memory helpers, and redaction audit logs. - `gstack-upgrade/migrations/v1.27.0.0.sh` now inspects the repository name recorded in the remote URL before attempting a GitHub rename, skipping the rename when the repository uses a custom name so `./setup` and `/gstack-upgrade` finish cleanly and later migrations run. ([#5095](https://github.com/garrytan/gstack/pull/5095))
> - `/land-and-deploy` and `/landing-report` now read pinned version files, and `/spec` now anchors code references by symbol or section (thanks @mikhailsal and @harsha0602): - Added `gstack-version-bump at <ref>` and updated `/land-and-deploy` Step 3.4 and `/landing-report` Step 2 to use it instead of reading `<ref>:VERSION` directly, so repositories pinning their version in `package.json` or another file through `.gstack/version-path` run duplicate-version drift checks and show real version labels instead of `unavailable: bad version` or `0.0.0.0`. - Updated `/spec` discovery, Current State, Files Reference, and Full Inventory guidance to cite repo-relative paths with symbol or section names (and commit-pinned line links when exact code is evidence) instead of bare line numbers that drift after later edits. ([#5104](https://github.com/garrytan/gstack/pull/5104))
> …

### [v1.107.0.0](https://github.com/garrytan/gstack/releases/tag/v1.107.0.0) — gstack v1.107.0.0
<sub>2026-12-03 · 5d ago</sub>

> **gstack v1.107.0.0**
> **What's new**
> - **Opt-in `/digital-twin` skill, local E2E verifier, and additive `--add-include` setup:** Added the opt-in `/digital-twin` skill (`dev-tools` pack; install without replacing saved packs via `./setup --add-include digital-twin`) with sharpened Claude Code and Codex triggers, the `bin/gstack-e2e-receipt` CLI (`run`, `verify`, `summarize`, `import`, `demo`, `prune`, `schema`) with fail-closed loopback-only `BASE_URL` checks and chunked secret scanning, an offline zero-key Stripe webhook demo, and optional `.gstack/e2e.json` verification in `/gstack-ship`. ([#5021](https://github.com/garrytan/gstack/pull/5021), [#5040](https://github.com/garrytan/gstack/pull/5040))
> - **Behavior-first testing and headless E2E defaults:** Replaced legacy 100%-coverage test bootstrap boilerplate in `/gstack-ship` and `/design-review` with behavior-first, contract-and-invariant testing rules, adding an upgrade check for existing `CLAUDE.md` and `TESTING.md` files and routing multi-service API, webhook, CLI, and worker `[→E2E]` paths to headless programmatic E2E with local twins instead of defaulting every E2E test to a browser framework. ([#5015](https://github.com/garrytan/gstack/pull/5015))
> - **Opt-in model auto-escalation (default off):** Changed `auto_escalate` default from `on` to `off` across `bin/gstack-config`, `lib/model-policy.ts`, skill templates, and docs until solve-rate and cost measurements establish that escalated runs earn their cost. ([#5028](https://github.com/garrytan/gstack/pull/5028))
> - **Documentation overhaul aligned with Core-10 defaults:** Made the `/browse` `CLAUDE.md` rule conditional on opting into the `browser` pack, updated `README.md` install accuracy and measured results, added the Core-10 first-sprint tutorial (`docs/tutorial-first-sprint.md`), split `docs/troubleshooting.md` so user fixes sit at the top while maintainer codes live in `crew/docs/troubleshooting.md`, reordered `docs/releases.md` around update channels (`stable` vs. `main`), added a Full run column to `docs/context-bill.md`, updated model-overlay suggestions to current canonical Claude model IDs, and fixed stale links and counts across the docs. ([#5027](https://github.com/garrytan/gstack/pull/5027), [#5029](https://github.com/garrytan/gstack/pull/5029), [#5030](https://github.com/garrytan/gstack/pull/5030), [#5031](https://github.com/garrytan/gstack/pull/5031), [#5034](https://github.com/garrytan/gstack/pull/5034))
> …

### [v1.106.5.0](https://github.com/garrytan/gstack/releases/tag/v1.106.5.0) — gstack v1.106.5.0
<sub>2026-12-02 · 6d ago</sub>

> **gstack v1.106.5.0**
> **What's new**
> - Google model families & escalation policy: Added Google `neon` (`gemini-4-neon`) and `carbon` (`gemini-4-carbon`) alongside Anthropic and OpenAI in `lib/model-families.ts` and `lib/model-catalog.ts`, plus `auto_escalate` in `bin/gstack-config` and `lib/model-policy.ts` (default `on`, opt out via `gstack-config set auto_escalate off` or `GSTACK_AUTO_ESCALATE=off`). ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Lightweight workflow hooks & docs: Added concise hooks calling `bin/gstack-models classify` in `/autoplan`, `/gstack-ship`, and the Capy factory/captain guides without adding any new skill file or raising any skill size pin, and documented the policy in `docs/model-policy.md`. ([#4998](https://github.com/garrytan/gstack/pull/4998))
> - Restored the compact AskUserQuestion decision-brief markers (`ELI10:`, `Recommendation: X because <why>`, `Pros / cons:` with `✅`/`❌`, `Net:`, `options differ in kind`, and option label `(recommended)`) inline in the default lean skill preamble while staying within the 1,400-byte budget. ([#5005](https://github.com/garrytan/gstack/pull/5005))
> - Browse now wraps `cookies` output in untrusted page content markers, and `/setup-gbrain` keeps MCP and Supabase bearer tokens off `curl` command lines. ([#5006](https://github.com/garrytan/gstack/pull/5006))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Measure PR wait times and catch slow CI patterns in /ci-audit (#5218)](https://github.com/garrytan/gstack/commit/dd3ba3d131a3b1d0481a00968963d0cdc07cd40f) | garrytan |
| 2026-12-09 | [Make standalone /review faster by default, make Stop check opt-in, an…](https://github.com/garrytan/gstack/commit/8a99643b8f6a8daab5589216865671c8d699d6bc) | garrytan |
| 2026-12-09 | [Upgrade production dependencies and pinned GitHub Actions (#5232)](https://github.com/garrytan/gstack/commit/1126031ac726777e51cd1523109c540450fe957d) | garrytan |
| 2026-12-09 | [v1.109.3.0 release (#5230)](https://github.com/garrytan/gstack/commit/7eecfa5dfe5b2fddbaa80a4407961c34f5a92fc7) | garrytan |
| 2026-12-09 | [Fix flaky doc-audit retry check and plan-permission worker teardown (…](https://github.com/garrytan/gstack/commit/83762e980ce5f2911645487ab2559b0754a98370) | garrytan |
| 2026-12-09 | [Block deleting a test still referenced by package.json scripts, Makef…](https://github.com/garrytan/gstack/commit/7d9e9d6b0aa59fbf57486e671e243f8534232026) | garrytan |
| 2026-12-09 | [Enforce second-model review output contract and support VERDICT: NOT_…](https://github.com/garrytan/gstack/commit/3c6eabbbd13198030e675ff5d9d4d9d65197b823) | garrytan |
| 2026-12-09 | [Match GitHub heading anchors for Markdown links, images, and Indic sc…](https://github.com/garrytan/gstack/commit/70deca5ff5929ec98c04794db74eb90eb9566621) | garrytan |
| 2026-12-08 | [Trim /learn on external hosts and skip offline /review fetches (#5224)](https://github.com/garrytan/gstack/commit/61b5fd094b3edbd58f95644ade313055df3dc345) | garrytan |
| 2026-12-08 | [Refresh free-suite test duration seeds (#5186) (#5225)](https://github.com/garrytan/gstack/commit/97706b2d0cbf4bbb19d0309c53f45fee711c2d27) | github-actions[bot] |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
