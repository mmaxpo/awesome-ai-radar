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
| ⭐ **Stars** | 145.7k |
| 🍴 **Forks** | 21.5k |
| 🐞 **Open issues + PRs** | [74](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 344.5 MB |

## 📦 Recent releases

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · yesterday</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

### [v1.114.0.0](https://github.com/garrytan/gstack/releases/tag/v1.114.0.0) — gstack v1.114.0.0
<sub>2026-12-23 · yesterday</sub>

> **gstack 1.114.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> gstack now needs far fewer model reviews, and no review stops because of how many rounds have run.
> **Before you update**
> - **Bun:** 1.4.2 is still the oldest supported version, and `./setup` refuses anything below 1.3.3. On Bun 1.4.2 or older you'll see one harmless extra line when gstack starts. `bun upgrade` removes it.
> - **Windows:** we tested the install, the core skills starting and the security fix, but not a full Claude Code or Codex session. Please update anyway.
> …

### [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — gstack v1.113.3.0
<sub>2026-12-22 · 2d ago</sub>

> **gstack v1.113.3.0**
> **This is a partial fix.** gstack now refuses to land in several cases where a serious review finding was still open; more changes to these checks will follow.
> v1.113.2.0 was never released. Everything it contained is here.
> **After upgrading:** Anyone with a pull request already marked ready needs to run `/gstack-ship` on it again, on the machine that reviewed it.
> **Claude Opus 5.6 data retention:** Default Anthropic Opus routing now uses Claude Opus 5.6 (`anthropic/claude-opus-5-6`), which requires 30-day data retention on the Claude API. If your organization uses zero data retention and is not eligible for Opus 5.6, requests will return a 400 error; the [full changelog](https://github.com/garrytan/gstack/blob/v1.113.3.0/CHANGELOG.md) shows how to stay on Opus 5.5 (`gstack-config set agent_model anthropic/claude-opus-5-5` and `gstack-config set autoplan_shadow_model claude-opus-5-5`).
> **Known limits**
> …

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · 6d ago</sub>

> **gstack v1.113.1.0 (regression release)**
> **Regression release:** `#5613: worked in v1.99.4.0: bin/gstack-settings-hook inline bun -e argv exceeded Windows 32KB CreateProcess limit, breaking ./setup hook registration` (verified: #5613 carries the regression label and commit 5f8995cc2232 references it; v1.99.4.0 (81fb9008351d) is an earlier stable release). Every version since the previous release ships with it.
> **What's new**
> - Cross-branch review continuity: Added `lib/review-task-continuity.ts` and the `bin/gstack-review-continuity` CLI with thin wiring into `lib/branch-review-rounds.ts`, `bin/gstack-review-plan`, and `bin/gstack-review-dispatch` so verified work items retain prior review rounds, findings, costs, blockers, holds (`ship_hold` / `stop_owner_hold`), and test receipts across branch renames without duplicating review ledgers. ([#5621](https://github.com/garrytan/gstack/pull/5621))
> - A Failed Evaluation Is an Engineering Lead (ETHOS.md Principle 12): Added Principle 12 to `ETHOS.md` (including "How They Work Together") and a compact Ethos line in `agents-digest/gstack-AGENTS.md` (staying under its 2,048-byte budget with +0 bytes added to `sections/preamble.md`), framing failed evaluations as engineering leads while separating shipping readiness from goal validity, preserving original failure records, keeping fixes in scope, prohibiting check weakening or unverified shipping, and keeping explicit human decisions binding. ([#5614](https://github.com/garrytan/gstack/pull/5614))
> - Convergence review defaults & non-blocking spend audit: Remove default heuristic convergence stops ($150 cumulative cost, 24h elapsed time, legacy R4/round-count caps, automatic 1.25x/1.20x cost/latency rollback-to-fixed2 triggers, and the unused `stop_risk_escalation` branch) while preserving safety-breach rollback, explicit caller-supplied spending and elapsed-time limits (`GSTACK_OBJECTIVE_MAX_COST_USD`, `GSTACK_OBJECTIVE_MAX_ELAPSED_HOURS`, and explicit `pilot_config` ceilings), and fail-closed churn/oscillation/critical/scope-drift guards. ([#5607](https://github.com/garrytan/gstack/pull/5607))
> …

### [v1.113.0.0](https://github.com/garrytan/gstack/releases/tag/v1.113.0.0) — gstack v1.113.0.0
<sub>2026-12-18 · 7d ago</sub>

> **gstack v1.113.0.0**
> **What's new**
> - Retired the one-off `measure-journal-read.yml` workflow and redundant `pr-title-sync.yml` workflow while keeping `bin/gstack-pr-title-rewrite.sh` and `crew/scripts/measure-journal-read.ts` intact. ([#5543](https://github.com/garrytan/gstack/pull/5543))
> - Adaptive Crossfire in `/autoplan`: Replaces the fixed binary Outside Voice inside `/autoplan` with risk- and ambition-adaptive cross-family review (1 seat for small reversible edits, 2 parallel distinct model families for standard features and large narrow migrations with an anti-scope-creep lock, and 3 parallel distinct model families upfront for irreversible-risk changes involving data loss, privacy, security, billing, or external side effects regardless of diff size). ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Orthogonal ambition & CLI controls: Added `--ambition narrow|standard|ambitious`, `--crossfire auto|1|2|3|off`, `--seat seat-0|seat-1|seat-2`, `--seat2-model`, `--classify-only`/`--dry-run`, and `gstack-autoplan classify` with strict unknown-flag validation. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Verified-evidence conflict resolution, coverage honesty & "What Actually Changed": Added N-seat union-find reconciliation where verified evidence outweighs unverified disagreement, strongest-dissent preservation, explicit degraded/roster-capped/offline/disabled coverage warnings (zero silent fake panels), and a "What Actually Changed" summary in `gate.json`, `review-record.md`, and owner/captain briefs. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [v1.115.0.0 release (#5873)](https://github.com/garrytan/gstack/commit/5e799b65190b66681baa41d6810e049fb21b4ea0) | garrytan |
| 2026-12-25 | [Delete the review records that three landing questions replaced (#5870)](https://github.com/garrytan/gstack/commit/5ef8cf210875fe30817ab66435c8a45a49e82842) | garrytan |
| 2026-12-25 | [Land pull requests that change hundreds of files (#5871)](https://github.com/garrytan/gstack/commit/c21fd6d80cac72c464e3170adbfd51505b6cc410) | garrytan |
| 2026-12-25 | [Ask three questions before a merge instead of checking review records…](https://github.com/garrytan/gstack/commit/ab586066f7d5bbad440d78f3e0c02d6b455def2e) | garrytan |
| 2026-12-25 | [Revert "Ask three questions before a merge instead of checking review…](https://github.com/garrytan/gstack/commit/c06a105e08e79fc39c1c8d95381f9bb6fce07d93) | garrytan |
| 2026-12-25 | [Fix four out-of-date places in the docs (#5863)](https://github.com/garrytan/gstack/commit/6795e6a33687a3d9d1513496a5582e3547c68044) | garrytan |
| 2026-12-25 | [Ask three questions before a merge instead of checking review records…](https://github.com/garrytan/gstack/commit/e6f8efd02ba3b0f26091ff90bacaae892bd18aa5) | garrytan |
| 2026-12-25 | [Say which gstack version each README result measured (#5862)](https://github.com/garrytan/gstack/commit/137a2caa804a1f622cfeca17be2b4f87b6cea507) | garrytan |
| 2026-12-24 | [Notice when a crew wastes money, tell its Captain in dollars, and sta…](https://github.com/garrytan/gstack/commit/5611d0e8462d4458d7eb7e8c04a7bace20eefe23) | garrytan |
| 2026-12-24 | [Remove /qa, /qa-only and /design-review (#5858)](https://github.com/garrytan/gstack/commit/a4051676e39b4a149c0d04cbd81d724fe41c1891) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
