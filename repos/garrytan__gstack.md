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
| ⭐ **Stars** | 145.5k |
| 🍴 **Forks** | 21.5k |
| 🐞 **Open issues + PRs** | [75](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 344.5 MB |

## 📦 Recent releases

### [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — gstack v1.113.3.0
<sub>2026-12-22 · today</sub>

> **gstack v1.113.3.0**
> **This is a partial fix.** gstack now refuses to land in several cases where a serious review finding was still open; more changes to these checks will follow.
> v1.113.2.0 was never released. Everything it contained is here.
> **After upgrading:** Anyone with a pull request already marked ready needs to run `/gstack-ship` on it again, on the machine that reviewed it.
> **Claude Opus 5.6 data retention:** Default Anthropic Opus routing now uses Claude Opus 5.6 (`anthropic/claude-opus-5-6`), which requires 30-day data retention on the Claude API. If your organization uses zero data retention and is not eligible for Opus 5.6, requests will return a 400 error; the [full changelog](https://github.com/garrytan/gstack/blob/v1.113.3.0/CHANGELOG.md) shows how to stay on Opus 5.5 (`gstack-config set agent_model anthropic/claude-opus-5-5` and `gstack-config set autoplan_shadow_model claude-opus-5-5`).
> **Known limits**
> …

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · 4d ago</sub>

> **gstack v1.113.1.0 (regression release)**
> **Regression release:** `#5613: worked in v1.99.4.0: bin/gstack-settings-hook inline bun -e argv exceeded Windows 32KB CreateProcess limit, breaking ./setup hook registration` (verified: #5613 carries the regression label and commit 5f8995cc2232 references it; v1.99.4.0 (81fb9008351d) is an earlier stable release). Every version since the previous release ships with it.
> **What's new**
> - Cross-branch review continuity: Added `lib/review-task-continuity.ts` and the `bin/gstack-review-continuity` CLI with thin wiring into `lib/branch-review-rounds.ts`, `bin/gstack-review-plan`, and `bin/gstack-review-dispatch` so verified work items retain prior review rounds, findings, costs, blockers, holds (`ship_hold` / `stop_owner_hold`), and test receipts across branch renames without duplicating review ledgers. ([#5621](https://github.com/garrytan/gstack/pull/5621))
> - A Failed Evaluation Is an Engineering Lead (ETHOS.md Principle 12): Added Principle 12 to `ETHOS.md` (including "How They Work Together") and a compact Ethos line in `agents-digest/gstack-AGENTS.md` (staying under its 2,048-byte budget with +0 bytes added to `sections/preamble.md`), framing failed evaluations as engineering leads while separating shipping readiness from goal validity, preserving original failure records, keeping fixes in scope, prohibiting check weakening or unverified shipping, and keeping explicit human decisions binding. ([#5614](https://github.com/garrytan/gstack/pull/5614))
> - Convergence review defaults & non-blocking spend audit: Remove default heuristic convergence stops ($150 cumulative cost, 24h elapsed time, legacy R4/round-count caps, automatic 1.25x/1.20x cost/latency rollback-to-fixed2 triggers, and the unused `stop_risk_escalation` branch) while preserving safety-breach rollback, explicit caller-supplied spending and elapsed-time limits (`GSTACK_OBJECTIVE_MAX_COST_USD`, `GSTACK_OBJECTIVE_MAX_ELAPSED_HOURS`, and explicit `pilot_config` ceilings), and fail-closed churn/oscillation/critical/scope-drift guards. ([#5607](https://github.com/garrytan/gstack/pull/5607))
> …

### [v1.113.0.0](https://github.com/garrytan/gstack/releases/tag/v1.113.0.0) — gstack v1.113.0.0
<sub>2026-12-18 · 5d ago</sub>

> **gstack v1.113.0.0**
> **What's new**
> - Retired the one-off `measure-journal-read.yml` workflow and redundant `pr-title-sync.yml` workflow while keeping `bin/gstack-pr-title-rewrite.sh` and `crew/scripts/measure-journal-read.ts` intact. ([#5543](https://github.com/garrytan/gstack/pull/5543))
> - Adaptive Crossfire in `/autoplan`: Replaces the fixed binary Outside Voice inside `/autoplan` with risk- and ambition-adaptive cross-family review (1 seat for small reversible edits, 2 parallel distinct model families for standard features and large narrow migrations with an anti-scope-creep lock, and 3 parallel distinct model families upfront for irreversible-risk changes involving data loss, privacy, security, billing, or external side effects regardless of diff size). ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Orthogonal ambition & CLI controls: Added `--ambition narrow|standard|ambitious`, `--crossfire auto|1|2|3|off`, `--seat seat-0|seat-1|seat-2`, `--seat2-model`, `--classify-only`/`--dry-run`, and `gstack-autoplan classify` with strict unknown-flag validation. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Verified-evidence conflict resolution, coverage honesty & "What Actually Changed": Added N-seat union-find reconciliation where verified evidence outweighs unverified disagreement, strongest-dissent preservation, explicit degraded/roster-capped/offline/disabled coverage warnings (zero silent fake panels), and a "What Actually Changed" summary in `gate.json`, `review-record.md`, and owner/captain briefs. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> …

### [v1.112.1.0](https://github.com/garrytan/gstack/releases/tag/v1.112.1.0) — gstack v1.112.1.0
<sub>2026-12-17 · 6d ago</sub>

> **gstack v1.112.1.0 (regression release)**
> **Regression release:** `#5540: worked in v1.111.7.0: actionlint workflow passed before Docker Hub anonymous rate-limit exit 125 broke CI; pinned GitHub Release binary restores CI` (verified: #5540 carries the `regression` label and commit `dd73a71ae594` references it; `v1.111.7.0` is an earlier stable release). Every change landed since `v1.112.0.0` ships with this release.
> **What's new**
> - **Evidence-gated convergence review continuation default-ON ([#5499](https://github.com/garrytan/gstack/pull/5499)):** `bin/gstack-review-plan` and `bin/gstack-review-dispatch` now continue review rounds automatically past two rounds whenever immutable review logs prove unique root causes and severity are genuinely falling, with zero round-count stops or round-count approvals, fail-closed stops on churn/regressions/reopenings/scope drift/missing evidence/budget limits, v2 shadow telemetry, and instant reversible opt-out via `GSTACK_REVIEW_CAP_MODE=fixed2`, `GSTACK_REVIEW_CONVERGENCE_PILOT=0`, `GSTACK_CONVERGENCE_DISABLED=1`, `GSTACK_REVIEW_CONVERGENCE_ROLLBACK=1`, or `gstack-config set review_cap_mode fixed2`.
> - **Unified convergence stop permanence and edge-case hardening ([#5537](https://github.com/garrytan/gstack/pull/5537)):** Aligned stop-permanence classification across local, hosted, bridge, and shadow paths so attempt-scoped stops and legacy two-round cap refusals stay retryable on corrected commits while explicit human stops and permanent convergence stops remain locked; fixed active review timing, pre-upgrade review log compatibility, and first-time panel-expansion trend comparisons without masking real blockers.
> - **Speculative merge-planner primitives and allowlisted result codes ([#5518](https://github.com/garrytan/gstack/pull/5518), [#5514](https://github.com/garrytan/gstack/pull/5514)):** Added pure speculative merge-planner primitive modules with Git wildmatch parity, fail-closed safety latches, and unpooled compute attribution, plus structured merge-planner result codes, error envelopes, and closed zero-echo allowlist redaction backed by `lib/redact-engine.ts`.
> …

### [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — gstack v1.112.0.0
<sub>2026-12-16 · 7d ago</sub>

> **gstack v1.112.0.0**
> **What's new**
> - **Optional `/merge-queue` skill:** Added the read-only `/merge-queue` skill to the release pack for paginated pull-request readiness inventory, dry-run drain previews, and handoff-to-landing wait-time retrospectives. ([#5453](https://github.com/garrytan/gstack/pull/5453))
> - **Review-convergence shadow evaluator:** Added a pure deterministic review-convergence evaluator with 30-vector parity tests and unconditional fail-open read-only shadow telemetry in `gstack-review-dispatch` (strictly observational with explicit observation-completeness tracking; zero changes to existing review gate decisions). ([#5481](https://github.com/garrytan/gstack/pull/5481))
> - **`/autoplan` under restrictive `umask 0077`:** Accept owner-readable read-only methodology and snapshot artifacts (`0400`/`0440`/`0404`/`0444`) instead of requiring exact `0444`, while still rejecting writable, executable, special-bit, unreadable, or symlinked files. ([#5476](https://github.com/garrytan/gstack/pull/5476))
> - **Ship docs audits standalone markers:** Accept optional matching single backticks around standalone `SESSION_KIND: spawned` lines, clarify the Step 14.5 audit prompt, and print the truthful `2/2` retry-cap hint when broad attempts are exhausted. ([#5479](https://github.com/garrytan/gstack/pull/5479))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [/autoplan's instructions no longer limit review to two rounds (#5794)](https://github.com/garrytan/gstack/commit/3f81f414b70fa3b7937c56b096e81f37b30d0139) | garrytan |
| 2026-12-23 | [Use current models for evals and keep scores from different judges se…](https://github.com/garrytan/gstack/commit/bc08421d88ec3893fe40090d989327ce57ca2709) | garrytan |
| 2026-12-23 | [/autoplan, /review and /office-hours no longer stop after a set numbe…](https://github.com/garrytan/gstack/commit/1baa1ea26c48afbbd44f41b061c48cc3ffe61e69) | garrytan |
| 2026-12-23 | [Warn about missing or failed smoke and noise checks in eval results (…](https://github.com/garrytan/gstack/commit/96a8f60aa992e3bce4ab69cded894efbbf8ea3d5) | garrytan |
| 2026-12-23 | [Let a user's own text reach the model they set up (#5786)](https://github.com/garrytan/gstack/commit/2ce2af86e0f045880760a14f8cae9a1e58fd19a0) | garrytan |
| 2026-12-23 | [Start no code reviewer for a change that can be undone (#5779)](https://github.com/garrytan/gstack/commit/7f581a611bebb602b9324a06541b4446f345336c) | garrytan |
| 2026-12-23 | [Update the skill size table at each release, not in every pull reques…](https://github.com/garrytan/gstack/commit/57c99f1c7f9f9270d50cf4a67777bfa6a45fb06f) | garrytan |
| 2026-12-23 | [Code reviews no longer stop after a set number of rounds (#5784)](https://github.com/garrytan/gstack/commit/25e779279fec5e2fde3f5f09e4b16fba3cc0de87) | garrytan |
| 2026-12-23 | [Never release a withdrawn stable version again (#5783)](https://github.com/garrytan/gstack/commit/1496096ee3b02e0abe47876143027b8786fccdc5) | garrytan |
| 2026-12-23 | [Keep damaged taste profile aside instead of overwriting it (#5776)](https://github.com/garrytan/gstack/commit/55329b19c21d495891afc4b97e7c6979d61cf2f3) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
