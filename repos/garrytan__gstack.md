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
| ⭐ **Stars** | 144.5k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [70](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.112.1.0](https://github.com/garrytan/gstack/releases/tag/v1.112.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 322.7 MB |

## 📦 Recent releases

### [v1.112.1.0](https://github.com/garrytan/gstack/releases/tag/v1.112.1.0) — gstack v1.112.1.0
<sub>2026-12-17 · today</sub>

> **gstack v1.112.1.0 (regression release)**
> **Regression release:** `#5540: worked in v1.111.7.0: actionlint workflow passed before Docker Hub anonymous rate-limit exit 125 broke CI; pinned GitHub Release binary restores CI` (verified: #5540 carries the `regression` label and commit `dd73a71ae594` references it; `v1.111.7.0` is an earlier stable release). Every change landed since `v1.112.0.0` ships with this release.
> **What's new**
> - **Evidence-gated convergence review continuation default-ON ([#5499](https://github.com/garrytan/gstack/pull/5499)):** `bin/gstack-review-plan` and `bin/gstack-review-dispatch` now continue review rounds automatically past two rounds whenever immutable review logs prove unique root causes and severity are genuinely falling, with zero round-count stops or round-count approvals, fail-closed stops on churn/regressions/reopenings/scope drift/missing evidence/budget limits, v2 shadow telemetry, and instant reversible opt-out via `GSTACK_REVIEW_CAP_MODE=fixed2`, `GSTACK_REVIEW_CONVERGENCE_PILOT=0`, `GSTACK_CONVERGENCE_DISABLED=1`, `GSTACK_REVIEW_CONVERGENCE_ROLLBACK=1`, or `gstack-config set review_cap_mode fixed2`.
> - **Unified convergence stop permanence and edge-case hardening ([#5537](https://github.com/garrytan/gstack/pull/5537)):** Aligned stop-permanence classification across local, hosted, bridge, and shadow paths so attempt-scoped stops and legacy two-round cap refusals stay retryable on corrected commits while explicit human stops and permanent convergence stops remain locked; fixed active review timing, pre-upgrade review log compatibility, and first-time panel-expansion trend comparisons without masking real blockers.
> - **Speculative merge-planner primitives and allowlisted result codes ([#5518](https://github.com/garrytan/gstack/pull/5518), [#5514](https://github.com/garrytan/gstack/pull/5514)):** Added pure speculative merge-planner primitive modules with Git wildmatch parity, fail-closed safety latches, and unpooled compute attribution, plus structured merge-planner result codes, error envelopes, and closed zero-echo allowlist redaction backed by `lib/redact-engine.ts`.
> …

### [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — gstack v1.112.0.0
<sub>2026-12-16 · yesterday</sub>

> **gstack v1.112.0.0**
> **What's new**
> - **Optional `/merge-queue` skill:** Added the read-only `/merge-queue` skill to the release pack for paginated pull-request readiness inventory, dry-run drain previews, and handoff-to-landing wait-time retrospectives. ([#5453](https://github.com/garrytan/gstack/pull/5453))
> - **Review-convergence shadow evaluator:** Added a pure deterministic review-convergence evaluator with 30-vector parity tests and unconditional fail-open read-only shadow telemetry in `gstack-review-dispatch` (strictly observational with explicit observation-completeness tracking; zero changes to existing review gate decisions). ([#5481](https://github.com/garrytan/gstack/pull/5481))
> - **`/autoplan` under restrictive `umask 0077`:** Accept owner-readable read-only methodology and snapshot artifacts (`0400`/`0440`/`0404`/`0444`) instead of requiring exact `0444`, while still rejecting writable, executable, special-bit, unreadable, or symlinked files. ([#5476](https://github.com/garrytan/gstack/pull/5476))
> - **Ship docs audits standalone markers:** Accept optional matching single backticks around standalone `SESSION_KIND: spawned` lines, clarify the Step 14.5 audit prompt, and print the truthful `2/2` retry-cap hint when broad attempts are exhausted. ([#5479](https://github.com/garrytan/gstack/pull/5479))
> …

### [v1.111.7.0](https://github.com/garrytan/gstack/releases/tag/v1.111.7.0) — gstack v1.111.7.0
<sub>2026-12-14 · 2d ago</sub>

> **gstack v1.111.7.0**
> **What's new**
> - Accept carried review passes bound to the current tree: Allow review eligibility checks to accept a review pass bound to either the current tree or the verified carried tree after clean plain-docs or changelog edits, while keeping third trees, split-tree rows, invalid carries, dirty worktrees, and unreviewed code edits blocked. ([#5431](https://github.com/garrytan/gstack/pull/5431))
> - Pre-gate diff guard now warns when a pull request runs a subprocess once per item in a loop: New or edited loops and concurrent `Promise.all` / worker-pool batches that invoke a subprocess sink directly, through a 1–2 hop same-file wrapper, or via an injected `git`/`gh` runner now surface an advisory warning naming the line, call chain, and a batching alternative (such as `git cat-file --batch --buffer`) without blocking merge. ([#5412](https://github.com/garrytan/gstack/pull/5412))
> - Decoupled scheduled release gates and release cuts from concurrent main merges. ([#5409](https://github.com/garrytan/gstack/pull/5409))
> - Do not burn the one-pass broad docs audit cap on stale or uncompleted attempts: `gstack-docs-candidate result` now verifies that a broad documentation audit echoed a spawned session marker, actually reviewed documentation when blocked, and still matches its Prepare snapshot (unchanged HEAD/index and changed paths equal to `files_updated`) before recording broad-audit completion—preventing stale-input or missing-marker attempts from falsely triggering `DOCS_BROAD_AUDIT_CAP_REACHED` or forcing Attempt 2 into narrow `--verify-of` verification instead of a fresh broad re-audit. ([#5414](https://github.com/garrytan/gstack/pull/5414))
> …

### [v1.111.2.0](https://github.com/garrytan/gstack/releases/tag/v1.111.2.0) — gstack v1.111.2.0
<sub>2026-12-13 · 3d ago</sub>

> **gstack v1.111.2.0 (hotfix release)**
> **What's new**
> - Scoped `/gstack-ship` outside-voice briefs for docs-only diffs and added a fail-closed pre-dispatch incompatibility stop path. ([#5376](https://github.com/garrytan/gstack/pull/5376))
> **Changes for maintainers**
> - Stable release can preview a one-time shorter wait for verified workflow fixes. ([#5375](https://github.com/garrytan/gstack/pull/5375))
> [Compare v1.111.1.0...v1.111.2.0](https://github.com/garrytan/gstack/compare/v1.111.1.0...v1.111.2.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.111.2.0/CHANGELOG.md)
> …

### [v1.111.1.0](https://github.com/garrytan/gstack/releases/tag/v1.111.1.0) — gstack v1.111.1.0
<sub>2026-12-13 · 3d ago</sub>

> **gstack v1.111.1.0**
> **What's new**
> - Codex Persistent-mode safety guard and unattended worker effort pin: Unattended `gstack-crew` Codex workers now pass `-c model_reasoning_effort="high"` (replacing any inherited effort in `~/.codex/config.toml`) and refuse `persistent`, and Codex host test runners default to `high` while rejecting `persistent` without explicit opt-in. ([#5334](https://github.com/garrytan/gstack/pull/5334))
> - Support spaced and quoted plan paths in `gstack-approvals` and reject height-only viewport flags in `gstack-render`: `gstack-approvals plan-check` and `render --plan` now resolve plan directory paths that contain spaces (whether quoted or unquoted, tilde-prefixed or absolute), honor an explicit `HOME` passed to the resolver, and reject malformed quotes or ambiguous unquoted inputs with a clear error instead of looking up a truncated folder name. ([#5342](https://github.com/garrytan/gstack/pull/5342))
> - `$B text` preserves page line breaks: Reading `innerText` from a detached `<body>` clone previously fell back to `textContent`, running text together across `<br>`, list items, and table cells. ([#5356](https://github.com/garrytan/gstack/pull/5356))
> - Clear error for `cookie-import-browser --domain` on blank tabs: Running `$B cookie-import-browser <browser> --domain <host>` when the active tab is not an HTTP(S) page (such as `about:blank`) now returns `no_target_page` telling you to open the target site first (`goto https://<host>`), instead of reporting `target_changed` and telling you to reopen the cookie picker. ([#5328](https://github.com/garrytan/gstack/pull/5328))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Keep unparsed workflows protected and scope subdirectory git history …](https://github.com/garrytan/gstack/commit/8c75edb19ec645133e8fb4c3a3cdffae596f121f) | garrytan |
| 2026-12-17 | [Add opt-in lab setup isolation and rollback-safe tool provenance (#5545)](https://github.com/garrytan/gstack/commit/2f35fe3fa6d88786f3f9ba1f89e7e6f40ed1c44a) | garrytan |
| 2026-12-17 | [Fail to ask when destructive-guard hooks error (#5577)](https://github.com/garrytan/gstack/commit/04dd8d6d04e6811a3c9bb670641a81bb26b5979f) | garrytan |
| 2026-12-17 | [Recover aborted zero-reader review starts with --abort-start (#5586)](https://github.com/garrytan/gstack/commit/5f5d9da1879dbdfc41b216721e708883b1767404) | garrytan |
| 2026-12-17 | [Add optional /complexity-killer skill and read-only simplification au…](https://github.com/garrytan/gstack/commit/05aef1c7c07b400caf02f6774b9a7d10e7fd8ba3) | garrytan |
| 2026-12-17 | [Fix uninstall vendored self-comparison and post-preview guard, skip c…](https://github.com/garrytan/gstack/commit/f369a36f17adbcba254273637552e85121f40664) | garrytan |
| 2026-12-17 | [Speed up slug, diff-scope, wtree, review-risk, and release-gate paths…](https://github.com/garrytan/gstack/commit/df936b4589614286164cab62da1da6d9a229ddcb) | garrytan |
| 2026-12-17 | [Parse HTML anchor tags and fine-tuning feature rows in OpenAI depreca…](https://github.com/garrytan/gstack/commit/7c20d31de54efc132548235227f63ad36e344d8a) | garrytan |
| 2026-12-17 | [Admit post-convergence fix pass when a new commit advances HEAD (#5568)](https://github.com/garrytan/gstack/commit/d764b6b64b132a24685860b86ddebfee766cd94c) | garrytan |
| 2026-12-17 | [Extract shared pure-TypeScript ZIP reader into lib/zip-reader.ts (#5564)](https://github.com/garrytan/gstack/commit/eba1292c90eedf5ed56f35ce7055979eb0395972) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
