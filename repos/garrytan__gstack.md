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
| ⭐ **Stars** | 144.9k |
| 🍴 **Forks** | 21.5k |
| 🐞 **Open issues + PRs** | [62](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 328.8 MB |

## 📦 Recent releases

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · today</sub>

> **gstack v1.113.1.0 (regression release)**
> **Regression release:** `#5613: worked in v1.99.4.0: bin/gstack-settings-hook inline bun -e argv exceeded Windows 32KB CreateProcess limit, breaking ./setup hook registration` (verified: #5613 carries the regression label and commit 5f8995cc2232 references it; v1.99.4.0 (81fb9008351d) is an earlier stable release). Every version since the previous release ships with it.
> **What's new**
> - Cross-branch review continuity: Added `lib/review-task-continuity.ts` and the `bin/gstack-review-continuity` CLI with thin wiring into `lib/branch-review-rounds.ts`, `bin/gstack-review-plan`, and `bin/gstack-review-dispatch` so verified work items retain prior review rounds, findings, costs, blockers, holds (`ship_hold` / `stop_owner_hold`), and test receipts across branch renames without duplicating review ledgers. ([#5621](https://github.com/garrytan/gstack/pull/5621))
> - A Failed Evaluation Is an Engineering Lead (ETHOS.md Principle 12): Added Principle 12 to `ETHOS.md` (including "How They Work Together") and a compact Ethos line in `agents-digest/gstack-AGENTS.md` (staying under its 2,048-byte budget with +0 bytes added to `sections/preamble.md`), framing failed evaluations as engineering leads while separating shipping readiness from goal validity, preserving original failure records, keeping fixes in scope, prohibiting check weakening or unverified shipping, and keeping explicit human decisions binding. ([#5614](https://github.com/garrytan/gstack/pull/5614))
> - Convergence review defaults & non-blocking spend audit: Remove default heuristic convergence stops ($150 cumulative cost, 24h elapsed time, legacy R4/round-count caps, automatic 1.25x/1.20x cost/latency rollback-to-fixed2 triggers, and the unused `stop_risk_escalation` branch) while preserving safety-breach rollback, explicit caller-supplied spending and elapsed-time limits (`GSTACK_OBJECTIVE_MAX_COST_USD`, `GSTACK_OBJECTIVE_MAX_ELAPSED_HOURS`, and explicit `pilot_config` ceilings), and fail-closed churn/oscillation/critical/scope-drift guards. ([#5607](https://github.com/garrytan/gstack/pull/5607))
> …

### [v1.113.0.0](https://github.com/garrytan/gstack/releases/tag/v1.113.0.0) — gstack v1.113.0.0
<sub>2026-12-18 · yesterday</sub>

> **gstack v1.113.0.0**
> **What's new**
> - Retired the one-off `measure-journal-read.yml` workflow and redundant `pr-title-sync.yml` workflow while keeping `bin/gstack-pr-title-rewrite.sh` and `crew/scripts/measure-journal-read.ts` intact. ([#5543](https://github.com/garrytan/gstack/pull/5543))
> - Adaptive Crossfire in `/autoplan`: Replaces the fixed binary Outside Voice inside `/autoplan` with risk- and ambition-adaptive cross-family review (1 seat for small reversible edits, 2 parallel distinct model families for standard features and large narrow migrations with an anti-scope-creep lock, and 3 parallel distinct model families upfront for irreversible-risk changes involving data loss, privacy, security, billing, or external side effects regardless of diff size). ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Orthogonal ambition & CLI controls: Added `--ambition narrow|standard|ambitious`, `--crossfire auto|1|2|3|off`, `--seat seat-0|seat-1|seat-2`, `--seat2-model`, `--classify-only`/`--dry-run`, and `gstack-autoplan classify` with strict unknown-flag validation. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Verified-evidence conflict resolution, coverage honesty & "What Actually Changed": Added N-seat union-find reconciliation where verified evidence outweighs unverified disagreement, strongest-dissent preservation, explicit degraded/roster-capped/offline/disabled coverage warnings (zero silent fake panels), and a "What Actually Changed" summary in `gate.json`, `review-record.md`, and owner/captain briefs. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> …

### [v1.112.1.0](https://github.com/garrytan/gstack/releases/tag/v1.112.1.0) — gstack v1.112.1.0
<sub>2026-12-17 · 2d ago</sub>

> **gstack v1.112.1.0 (regression release)**
> **Regression release:** `#5540: worked in v1.111.7.0: actionlint workflow passed before Docker Hub anonymous rate-limit exit 125 broke CI; pinned GitHub Release binary restores CI` (verified: #5540 carries the `regression` label and commit `dd73a71ae594` references it; `v1.111.7.0` is an earlier stable release). Every change landed since `v1.112.0.0` ships with this release.
> **What's new**
> - **Evidence-gated convergence review continuation default-ON ([#5499](https://github.com/garrytan/gstack/pull/5499)):** `bin/gstack-review-plan` and `bin/gstack-review-dispatch` now continue review rounds automatically past two rounds whenever immutable review logs prove unique root causes and severity are genuinely falling, with zero round-count stops or round-count approvals, fail-closed stops on churn/regressions/reopenings/scope drift/missing evidence/budget limits, v2 shadow telemetry, and instant reversible opt-out via `GSTACK_REVIEW_CAP_MODE=fixed2`, `GSTACK_REVIEW_CONVERGENCE_PILOT=0`, `GSTACK_CONVERGENCE_DISABLED=1`, `GSTACK_REVIEW_CONVERGENCE_ROLLBACK=1`, or `gstack-config set review_cap_mode fixed2`.
> - **Unified convergence stop permanence and edge-case hardening ([#5537](https://github.com/garrytan/gstack/pull/5537)):** Aligned stop-permanence classification across local, hosted, bridge, and shadow paths so attempt-scoped stops and legacy two-round cap refusals stay retryable on corrected commits while explicit human stops and permanent convergence stops remain locked; fixed active review timing, pre-upgrade review log compatibility, and first-time panel-expansion trend comparisons without masking real blockers.
> - **Speculative merge-planner primitives and allowlisted result codes ([#5518](https://github.com/garrytan/gstack/pull/5518), [#5514](https://github.com/garrytan/gstack/pull/5514)):** Added pure speculative merge-planner primitive modules with Git wildmatch parity, fail-closed safety latches, and unpooled compute attribution, plus structured merge-planner result codes, error envelopes, and closed zero-echo allowlist redaction backed by `lib/redact-engine.ts`.
> …

### [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — gstack v1.112.0.0
<sub>2026-12-16 · 3d ago</sub>

> **gstack v1.112.0.0**
> **What's new**
> - **Optional `/merge-queue` skill:** Added the read-only `/merge-queue` skill to the release pack for paginated pull-request readiness inventory, dry-run drain previews, and handoff-to-landing wait-time retrospectives. ([#5453](https://github.com/garrytan/gstack/pull/5453))
> - **Review-convergence shadow evaluator:** Added a pure deterministic review-convergence evaluator with 30-vector parity tests and unconditional fail-open read-only shadow telemetry in `gstack-review-dispatch` (strictly observational with explicit observation-completeness tracking; zero changes to existing review gate decisions). ([#5481](https://github.com/garrytan/gstack/pull/5481))
> - **`/autoplan` under restrictive `umask 0077`:** Accept owner-readable read-only methodology and snapshot artifacts (`0400`/`0440`/`0404`/`0444`) instead of requiring exact `0444`, while still rejecting writable, executable, special-bit, unreadable, or symlinked files. ([#5476](https://github.com/garrytan/gstack/pull/5476))
> - **Ship docs audits standalone markers:** Accept optional matching single backticks around standalone `SESSION_KIND: spawned` lines, clarify the Step 14.5 audit prompt, and print the truthful `2/2` retry-cap hint when broad attempts are exhausted. ([#5479](https://github.com/garrytan/gstack/pull/5479))
> …

### [v1.111.7.0](https://github.com/garrytan/gstack/releases/tag/v1.111.7.0) — gstack v1.111.7.0
<sub>2026-12-14 · 4d ago</sub>

> **gstack v1.111.7.0**
> **What's new**
> - Accept carried review passes bound to the current tree: Allow review eligibility checks to accept a review pass bound to either the current tree or the verified carried tree after clean plain-docs or changelog edits, while keeping third trees, split-tree rows, invalid carries, dirty worktrees, and unreviewed code edits blocked. ([#5431](https://github.com/garrytan/gstack/pull/5431))
> - Pre-gate diff guard now warns when a pull request runs a subprocess once per item in a loop: New or edited loops and concurrent `Promise.all` / worker-pool batches that invoke a subprocess sink directly, through a 1–2 hop same-file wrapper, or via an injected `git`/`gh` runner now surface an advisory warning naming the line, call chain, and a batching alternative (such as `git cat-file --batch --buffer`) without blocking merge. ([#5412](https://github.com/garrytan/gstack/pull/5412))
> - Decoupled scheduled release gates and release cuts from concurrent main merges. ([#5409](https://github.com/garrytan/gstack/pull/5409))
> - Do not burn the one-pass broad docs audit cap on stale or uncompleted attempts: `gstack-docs-candidate result` now verifies that a broad documentation audit echoed a spawned session marker, actually reviewed documentation when blocked, and still matches its Prepare snapshot (unchanged HEAD/index and changed paths equal to `files_updated`) before recording broad-audit completion—preventing stale-input or missing-marker attempts from falsely triggering `DOCS_BROAD_AUDIT_CAP_REACHED` or forcing Attempt 2 into narrow `--verify-of` verification instead of a fresh broad re-audit. ([#5414](https://github.com/garrytan/gstack/pull/5414))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Report non-scoring runs and failure causes in the weekly mutation rep…](https://github.com/garrytan/gstack/commit/919b0d549f12725ac7c5fcc0931e1345308a1f46) | garrytan |
| 2026-12-19 | [Add executable dry-run non-dispatch tests for ship release (#5644)](https://github.com/garrytan/gstack/commit/efbea4d27227ed2d3e5a01a2429b324497e999dc) | garrytan |
| 2026-12-18 | [v1.113.1.0 release (#5634)](https://github.com/garrytan/gstack/commit/5f8995cc2232539f9e991e1f7c05064f63d2663a) | garrytan |
| 2026-12-18 | [Restore probed inline styles, check 1440px width, and use eval files …](https://github.com/garrytan/gstack/commit/fee34f693570346528d51f34b4002561b7acf5e0) | garrytan |
| 2026-12-18 | [Fix Windows Argument list too long in bin/gstack-settings-hook (#5631)](https://github.com/garrytan/gstack/commit/0dc7e887fac0c0d476bf51c757597c55336c26c1) | garrytan |
| 2026-12-18 | [Stop setup --status from failing on non-gstack skills and placeholder…](https://github.com/garrytan/gstack/commit/b0e55c7e3807628c2a007f66fa934b8161e0a07b) | garrytan |
| 2026-12-18 | [Refresh Windows free-suite test duration seed from CI run 50308863367…](https://github.com/garrytan/gstack/commit/023b03dacf452ff9e41372d749a6f299767f7d0a) | garrytan |
| 2026-12-18 | [Add cross-branch review continuity for renamed task branches (#5621)](https://github.com/garrytan/gstack/commit/d9c394f51fca56e7b3a3d9652be807d4bf9b00b7) | garrytan |
| 2026-12-18 | [Reuse identical-tree passing CI runs and allow explicit synthetic tes…](https://github.com/garrytan/gstack/commit/9efee1453a2a2dcdf81297c8e220ba202c5ff476) | garrytan |
| 2026-12-18 | [Remove default heuristic convergence ceilings and add non-stopping sp…](https://github.com/garrytan/gstack/commit/4b9f09c0a368557a666aa9f361b32864f605b98e) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
