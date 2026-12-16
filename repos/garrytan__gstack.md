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
| ⭐ **Stars** | 144.3k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [63](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 320.8 MB |

## 📦 Recent releases

### [v1.112.0.0](https://github.com/garrytan/gstack/releases/tag/v1.112.0.0) — gstack v1.112.0.0
<sub>2026-12-16 · today</sub>

> **gstack v1.112.0.0**
> **What's new**
> - **Optional `/merge-queue` skill:** Added the read-only `/merge-queue` skill to the release pack for paginated pull-request readiness inventory, dry-run drain previews, and handoff-to-landing wait-time retrospectives. ([#5453](https://github.com/garrytan/gstack/pull/5453))
> - **Review-convergence shadow evaluator:** Added a pure deterministic review-convergence evaluator with 30-vector parity tests and unconditional fail-open read-only shadow telemetry in `gstack-review-dispatch` (strictly observational with explicit observation-completeness tracking; zero changes to existing review gate decisions). ([#5481](https://github.com/garrytan/gstack/pull/5481))
> - **`/autoplan` under restrictive `umask 0077`:** Accept owner-readable read-only methodology and snapshot artifacts (`0400`/`0440`/`0404`/`0444`) instead of requiring exact `0444`, while still rejecting writable, executable, special-bit, unreadable, or symlinked files. ([#5476](https://github.com/garrytan/gstack/pull/5476))
> - **Ship docs audits standalone markers:** Accept optional matching single backticks around standalone `SESSION_KIND: spawned` lines, clarify the Step 14.5 audit prompt, and print the truthful `2/2` retry-cap hint when broad attempts are exhausted. ([#5479](https://github.com/garrytan/gstack/pull/5479))
> …

### [v1.111.7.0](https://github.com/garrytan/gstack/releases/tag/v1.111.7.0) — gstack v1.111.7.0
<sub>2026-12-14 · yesterday</sub>

> **gstack v1.111.7.0**
> **What's new**
> - Accept carried review passes bound to the current tree: Allow review eligibility checks to accept a review pass bound to either the current tree or the verified carried tree after clean plain-docs or changelog edits, while keeping third trees, split-tree rows, invalid carries, dirty worktrees, and unreviewed code edits blocked. ([#5431](https://github.com/garrytan/gstack/pull/5431))
> - Pre-gate diff guard now warns when a pull request runs a subprocess once per item in a loop: New or edited loops and concurrent `Promise.all` / worker-pool batches that invoke a subprocess sink directly, through a 1–2 hop same-file wrapper, or via an injected `git`/`gh` runner now surface an advisory warning naming the line, call chain, and a batching alternative (such as `git cat-file --batch --buffer`) without blocking merge. ([#5412](https://github.com/garrytan/gstack/pull/5412))
> - Decoupled scheduled release gates and release cuts from concurrent main merges. ([#5409](https://github.com/garrytan/gstack/pull/5409))
> - Do not burn the one-pass broad docs audit cap on stale or uncompleted attempts: `gstack-docs-candidate result` now verifies that a broad documentation audit echoed a spawned session marker, actually reviewed documentation when blocked, and still matches its Prepare snapshot (unchanged HEAD/index and changed paths equal to `files_updated`) before recording broad-audit completion—preventing stale-input or missing-marker attempts from falsely triggering `DOCS_BROAD_AUDIT_CAP_REACHED` or forcing Attempt 2 into narrow `--verify-of` verification instead of a fresh broad re-audit. ([#5414](https://github.com/garrytan/gstack/pull/5414))
> …

### [v1.111.2.0](https://github.com/garrytan/gstack/releases/tag/v1.111.2.0) — gstack v1.111.2.0
<sub>2026-12-13 · 2d ago</sub>

> **gstack v1.111.2.0 (hotfix release)**
> **What's new**
> - Scoped `/gstack-ship` outside-voice briefs for docs-only diffs and added a fail-closed pre-dispatch incompatibility stop path. ([#5376](https://github.com/garrytan/gstack/pull/5376))
> **Changes for maintainers**
> - Stable release can preview a one-time shorter wait for verified workflow fixes. ([#5375](https://github.com/garrytan/gstack/pull/5375))
> [Compare v1.111.1.0...v1.111.2.0](https://github.com/garrytan/gstack/compare/v1.111.1.0...v1.111.2.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.111.2.0/CHANGELOG.md)
> …

### [v1.111.1.0](https://github.com/garrytan/gstack/releases/tag/v1.111.1.0) — gstack v1.111.1.0
<sub>2026-12-13 · 2d ago</sub>

> **gstack v1.111.1.0**
> **What's new**
> - Codex Persistent-mode safety guard and unattended worker effort pin: Unattended `gstack-crew` Codex workers now pass `-c model_reasoning_effort="high"` (replacing any inherited effort in `~/.codex/config.toml`) and refuse `persistent`, and Codex host test runners default to `high` while rejecting `persistent` without explicit opt-in. ([#5334](https://github.com/garrytan/gstack/pull/5334))
> - Support spaced and quoted plan paths in `gstack-approvals` and reject height-only viewport flags in `gstack-render`: `gstack-approvals plan-check` and `render --plan` now resolve plan directory paths that contain spaces (whether quoted or unquoted, tilde-prefixed or absolute), honor an explicit `HOME` passed to the resolver, and reject malformed quotes or ambiguous unquoted inputs with a clear error instead of looking up a truncated folder name. ([#5342](https://github.com/garrytan/gstack/pull/5342))
> - `$B text` preserves page line breaks: Reading `innerText` from a detached `<body>` clone previously fell back to `textContent`, running text together across `<br>`, list items, and table cells. ([#5356](https://github.com/garrytan/gstack/pull/5356))
> - Clear error for `cookie-import-browser --domain` on blank tabs: Running `$B cookie-import-browser <browser> --domain <host>` when the active tab is not an HTTP(S) page (such as `about:blank`) now returns `no_target_page` telling you to open the target site first (`goto https://<host>`), instead of reporting `target_changed` and telling you to reopen the cookie picker. ([#5328](https://github.com/garrytan/gstack/pull/5328))
> …

### [v1.111.0.0](https://github.com/garrytan/gstack/releases/tag/v1.111.0.0) — gstack v1.111.0.0
<sub>2026-12-12 · 3d ago</sub>

> **gstack v1.111.0.0**
> Minor release adding sandboxed headless `$B run-code`, switching the OpenAI frontier default to GPT-6.3 Astra, isolating cross-repo state folders with committed `.gstack/decisions.jsonl` support, adding GitLab host routing, and shipping two urgent safety fixes (`design/src/auth.ts` home resolution when `HOME` is unset and `bin/gstack-uninstall` ownership scoping) alongside a full reliability sweep across browse, QA, review, and shipping.
> **What's new**
> - Faster, safer browser actions and clearer failure diagnostics: Replaced the unconditional 2-second `networkidle` stall on `click`, `fill`, `select`, and `chain` with fast post-action settling so pages with polling or SSE streams stay responsive while full-page navigations and action-triggered XHRs still settle. ([#5291](https://github.com/garrytan/gstack/pull/5291))
> - Sandboxed headless `$B run-code` over single-tab scoped CDP: Added an opt-in `$B run-code` command that runs a multi-step Playwright function (`Page`/`Locator` plus `saveArtifact`, `snapshot`, `sleep`, and `settle`) in an isolated Bun worker attached strictly to one authorized headless tab via a deny-default CDP proxy. ([#5310](https://github.com/garrytan/gstack/pull/5310))
> - GitLab host routing for shipping helpers: `gstack-issue-guard`, `gstack-issue-links`, and `gstack-ship-release` (`finish` and `push --gate-open`) now detect GitLab remotes (or accept `--host github|gitlab`) and call `glab` with verified flags instead of calling `gh`, handle nested GitLab subgroup paths (`group/sub/repo#N`), report unsupported GitHub-only enrichments explicitly, and fail closed on unrecognized hosts or malformed `glab` JSON. ([#5320](https://github.com/garrytan/gstack/pull/5320))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Fix Mermaid Gantt verification fixture date sensitivity (#5527)](https://github.com/garrytan/gstack/commit/0018547dc8ae41c72dc3097e510484362f064f0d) | garrytan |
| 2026-12-16 | [Fix merge queue permissions, re-run CI checks, remote readiness, and …](https://github.com/garrytan/gstack/commit/eb51608007f45632589041c02f2d0d8733ac6784) | garrytan |
| 2026-12-16 | [Add merge-planner result codes and strict zero-echo redaction (#5514)](https://github.com/garrytan/gstack/commit/f584113a26e7fab12c35f13cdd686295d38dd15d) | garrytan |
| 2026-12-16 | [Add speculative merge-planner primitives reusing shared URL and paths…](https://github.com/garrytan/gstack/commit/7d99ff1e02e7d9f408188fd7bdc677e452cb2c68) | garrytan |
| 2026-12-16 | [Allow whole-PR security review clearing and harden clearing guards (#…](https://github.com/garrytan/gstack/commit/38a9225d3a76b4031ba0470631d67c5315a702e5) | garrytan |
| 2026-12-16 | [v1.112.0.0 release (#5513)](https://github.com/garrytan/gstack/commit/6bcda130f10340fa84911fddfbcbe4474f95b8df) | garrytan |
| 2026-12-15 | [Emit the active review checklist inline from gstack-review-precision …](https://github.com/garrytan/gstack/commit/694b1771f249b2a0777e42cd5afa33276bb21118) | garrytan |
| 2026-12-15 | [Fix two-line review start token parsing in capy-review-pass (#5490)](https://github.com/garrytan/gstack/commit/8581c117eb422cbe27d0fcc00cd5f5e1b5891cd6) | garrytan |
| 2026-12-15 | [Add pure review-convergence evaluator and read-only shadow telemetry …](https://github.com/garrytan/gstack/commit/e7799b812e87b9e2db24ee77b136ae7c8708abbc) | garrytan |
| 2026-12-15 | [Keep absolute install paths intact when rendering external host skill…](https://github.com/garrytan/gstack/commit/f82b2ef09209e3f6cf88ae013a5f2986442861f2) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
