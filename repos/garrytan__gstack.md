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
| ⭐ **Stars** | 145.2k |
| 🍴 **Forks** | 21.5k |
| 🐞 **Open issues + PRs** | [71](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 93% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 331.2 MB |

## 📦 Recent releases

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · 2d ago</sub>

> **gstack v1.113.1.0 (regression release)**
> **Regression release:** `#5613: worked in v1.99.4.0: bin/gstack-settings-hook inline bun -e argv exceeded Windows 32KB CreateProcess limit, breaking ./setup hook registration` (verified: #5613 carries the regression label and commit 5f8995cc2232 references it; v1.99.4.0 (81fb9008351d) is an earlier stable release). Every version since the previous release ships with it.
> **What's new**
> - Cross-branch review continuity: Added `lib/review-task-continuity.ts` and the `bin/gstack-review-continuity` CLI with thin wiring into `lib/branch-review-rounds.ts`, `bin/gstack-review-plan`, and `bin/gstack-review-dispatch` so verified work items retain prior review rounds, findings, costs, blockers, holds (`ship_hold` / `stop_owner_hold`), and test receipts across branch renames without duplicating review ledgers. ([#5621](https://github.com/garrytan/gstack/pull/5621))
> - A Failed Evaluation Is an Engineering Lead (ETHOS.md Principle 12): Added Principle 12 to `ETHOS.md` (including "How They Work Together") and a compact Ethos line in `agents-digest/gstack-AGENTS.md` (staying under its 2,048-byte budget with +0 bytes added to `sections/preamble.md`), framing failed evaluations as engineering leads while separating shipping readiness from goal validity, preserving original failure records, keeping fixes in scope, prohibiting check weakening or unverified shipping, and keeping explicit human decisions binding. ([#5614](https://github.com/garrytan/gstack/pull/5614))
> - Convergence review defaults & non-blocking spend audit: Remove default heuristic convergence stops ($150 cumulative cost, 24h elapsed time, legacy R4/round-count caps, automatic 1.25x/1.20x cost/latency rollback-to-fixed2 triggers, and the unused `stop_risk_escalation` branch) while preserving safety-breach rollback, explicit caller-supplied spending and elapsed-time limits (`GSTACK_OBJECTIVE_MAX_COST_USD`, `GSTACK_OBJECTIVE_MAX_ELAPSED_HOURS`, and explicit `pilot_config` ceilings), and fail-closed churn/oscillation/critical/scope-drift guards. ([#5607](https://github.com/garrytan/gstack/pull/5607))
> …

### [v1.113.0.0](https://github.com/garrytan/gstack/releases/tag/v1.113.0.0) — gstack v1.113.0.0
<sub>2026-12-18 · 3d ago</sub>

> **gstack v1.113.0.0**
> **What's new**
> - Retired the one-off `measure-journal-read.yml` workflow and redundant `pr-title-sync.yml` workflow while keeping `bin/gstack-pr-title-rewrite.sh` and `crew/scripts/measure-journal-read.ts` intact. ([#5543](https://github.com/garrytan/gstack/pull/5543))
> - Adaptive Crossfire in `/autoplan`: Replaces the fixed binary Outside Voice inside `/autoplan` with risk- and ambition-adaptive cross-family review (1 seat for small reversible edits, 2 parallel distinct model families for standard features and large narrow migrations with an anti-scope-creep lock, and 3 parallel distinct model families upfront for irreversible-risk changes involving data loss, privacy, security, billing, or external side effects regardless of diff size). ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Orthogonal ambition & CLI controls: Added `--ambition narrow|standard|ambitious`, `--crossfire auto|1|2|3|off`, `--seat seat-0|seat-1|seat-2`, `--seat2-model`, `--classify-only`/`--dry-run`, and `gstack-autoplan classify` with strict unknown-flag validation. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> - Verified-evidence conflict resolution, coverage honesty & "What Actually Changed": Added N-seat union-find reconciliation where verified evidence outweighs unverified disagreement, strongest-dissent preservation, explicit degraded/roster-capped/offline/disabled coverage warnings (zero silent fake panels), and a "What Actually Changed" summary in `gate.json`, `review-record.md`, and owner/captain briefs. ([#5539](https://github.com/garrytan/gstack/pull/5539))
> …

### [v1.112.1.0](https://github.com/garrytan/gstack/releases/tag/v1.112.1.0) — gstack v1.112.1.0
<sub>2026-12-17 · 4d ago</sub>

> **gstack v1.112.1.0 (regression release)**
> **Regression release:** `#5540: worked in v1.111.7.0: actionlint workflow passed before Docker Hub anonymous rate-limit exit 125 broke CI; pinned GitHub Release binary restores CI` (verified: #5540 carries the `regression` label and commit `dd73a71ae594` references it; `v1.111.7.0` is an earlier stable release). Every change landed since `v1.112.0.0` ships with this release.
> **What's new**
> - **Evidence-gated convergence review continuation default-ON ([#5499](https://github.com/garrytan/gstack/pull/5499)):** `bin/gstack-review-plan` and `bin/gstack-review-dispatch` now continue review rounds automatically past two rounds whenever immutable review logs prove unique root causes and severity are genuinely falling, with zero round-count stops or round-count approvals, fail-closed stops on churn/regressions/reopenings/scope drift/missing evidence/budget limits, v2 shadow telemetry, and instant reversible opt-out via `GSTACK_REVIEW_CAP_MODE=fixed2`, `GSTACK_REVIEW_CONVERGENCE_PILOT=0`, `GSTACK_CONVERGENCE_DISABLED=1`, `GSTACK_REVIEW_CONVERGENCE_ROLLBACK=1`, or `gstack-config set review_cap_mode fixed2`.
> - **Unified convergence stop permanence and edge-case hardening ([#5537](https://github.com/garrytan/gstack/pull/5537)):** Aligned stop-permanence classification across local, hosted, bridge, and shadow paths so attempt-scoped stops and legacy two-round cap refusals stay retryable on corrected commits while explicit human stops and permanent convergence stops remain locked; fixed active review timing, pre-upgrade review log compatibility, and first-time panel-expansion trend comparisons without masking real blockers.
> - **Speculative merge-planner primitives and allowlisted result codes ([#5518](https://github.com/garrytan/gstack/pull/5518), [#5514](https://github.com/garrytan/gstack/pull/5514)):** Added pure speculative merge-planner primitive modules with Git wildmatch parity, fail-closed safety latches, and unpooled compute attribution, plus structured merge-planner result codes, error envelopes, and closed zero-echo allowlist redaction backed by `lib/redact-engine.ts`.
> …

### [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — gstack v1.112.0.0
<sub>2026-12-16 · 5d ago</sub>

> **gstack v1.112.0.0**
> **What's new**
> - **Optional `/merge-queue` skill:** Added the read-only `/merge-queue` skill to the release pack for paginated pull-request readiness inventory, dry-run drain previews, and handoff-to-landing wait-time retrospectives. ([#5453](https://github.com/garrytan/gstack/pull/5453))
> - **Review-convergence shadow evaluator:** Added a pure deterministic review-convergence evaluator with 30-vector parity tests and unconditional fail-open read-only shadow telemetry in `gstack-review-dispatch` (strictly observational with explicit observation-completeness tracking; zero changes to existing review gate decisions). ([#5481](https://github.com/garrytan/gstack/pull/5481))
> - **`/autoplan` under restrictive `umask 0077`:** Accept owner-readable read-only methodology and snapshot artifacts (`0400`/`0440`/`0404`/`0444`) instead of requiring exact `0444`, while still rejecting writable, executable, special-bit, unreadable, or symlinked files. ([#5476](https://github.com/garrytan/gstack/pull/5476))
> - **Ship docs audits standalone markers:** Accept optional matching single backticks around standalone `SESSION_KIND: spawned` lines, clarify the Step 14.5 audit prompt, and print the truthful `2/2` retry-cap hint when broad attempts are exhausted. ([#5479](https://github.com/garrytan/gstack/pull/5479))
> …

### [v1.111.7.0](https://github.com/garrytan/gstack/releases/tag/v1.111.7.0) — gstack v1.111.7.0
<sub>2026-12-14 · 6d ago</sub>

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
| 2026-12-21 | [Allow uncapped review convergence passes to continue with best-effort…](https://github.com/garrytan/gstack/commit/814dd5a49c6e515d22c3c9a48a0acb37d05a4ad0) | garrytan |
| 2026-12-21 | [Classify review rounds with folded voice blockers as issues_found (#5…](https://github.com/garrytan/gstack/commit/6c7cbe33ea3b2b79799c6a38b6604b89a47fe9ca) | garrytan |
| 2026-12-21 | [Remove forced-dissent rhetoric and fixed issue quota from OpenClaw CE…](https://github.com/garrytan/gstack/commit/e22938fe217e8f93fc5de0ad1d67467af4166b36) | garrytan |
| 2026-12-21 | [Upgrade transitive semver to 7.8.6 via package.json override (#5710)](https://github.com/garrytan/gstack/commit/55b2558967de9f034080762939567cc04f9d2f57) | garrytan |
| 2026-12-21 | [Remove forced-dissent rhetoric and synthetic finding quotas from revi…](https://github.com/garrytan/gstack/commit/d26318f5bbba83c92a01176a7b9deb38d26c21d5) | garrytan |
| 2026-12-21 | [Allow aborting zero-reader review starts after prior changed-tree row…](https://github.com/garrytan/gstack/commit/0a889eec24993592eebd393181da1857f6fb928b) | garrytan |
| 2026-12-21 | [Keep scoped follow-up reviews from dropping exports or sensitive code…](https://github.com/garrytan/gstack/commit/9af2e1d6a5a09bab631570d49963eb7a71f12ec2) | garrytan |
| 2026-12-21 | [Remove generic feature-flag and default-change steering from plan and…](https://github.com/garrytan/gstack/commit/8a43d4fa1dfd212c78f1bd6348a684ee2573a6d7) | garrytan |
| 2026-12-21 | [Keep standalone Classification blocks together when collecting review…](https://github.com/garrytan/gstack/commit/03492966011f71488c05e732e5deb46d601ab409) | garrytan |
| 2026-12-21 | [Fail closed on unattended destructive commands when guard runtime is …](https://github.com/garrytan/gstack/commit/9ced678ffd0ce85fa2d4742c81341ca798844f7b) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
