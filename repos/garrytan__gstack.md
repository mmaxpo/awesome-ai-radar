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
| ⭐ **Stars** | 144.2k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [56](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.111.7.0](https://github.com/garrytan/gstack/releases/tag/v1.111.7.0) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 320.9 MB |

## 📦 Recent releases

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

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · 5d ago</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Emit the active review checklist inline from gstack-review-precision …](https://github.com/garrytan/gstack/commit/694b1771f249b2a0777e42cd5afa33276bb21118) | garrytan |
| 2026-12-15 | [Fix two-line review start token parsing in capy-review-pass (#5490)](https://github.com/garrytan/gstack/commit/8581c117eb422cbe27d0fcc00cd5f5e1b5891cd6) | garrytan |
| 2026-12-15 | [Add pure review-convergence evaluator and read-only shadow telemetry …](https://github.com/garrytan/gstack/commit/e7799b812e87b9e2db24ee77b136ae7c8708abbc) | garrytan |
| 2026-12-15 | [Keep absolute install paths intact when rendering external host skill…](https://github.com/garrytan/gstack/commit/f82b2ef09209e3f6cf88ae013a5f2986442861f2) | garrytan |
| 2026-12-15 | [Fix headed browse disconnect exiting before sending HTTP 200 response…](https://github.com/garrytan/gstack/commit/1e5afd991b3b9592a1cd62d3511b162f508d1362) | garrytan |
| 2026-12-15 | [Adopt late-indexed workflow runs when GitHub misses them by commit SH…](https://github.com/garrytan/gstack/commit/59263ffc4d11dcf310d05dd54c3241515fd312a7) | garrytan |
| 2026-12-15 | [Fix brain-sync deadlock on embedded .git repos and name mismatched pa…](https://github.com/garrytan/gstack/commit/1ccd8fa9241e7165f6acb34a13b1a11f9c58d741) | garrytan |
| 2026-12-15 | [Fix macOS zsh abort when skills run Aside web commands (#5478) (#5484)](https://github.com/garrytan/gstack/commit/ca80a6f88297cb3229abe1539ed93cfcfe0d139f) | garrytan |
| 2026-12-15 | [Accept single-backticked standalone session markers in ship docs audi…](https://github.com/garrytan/gstack/commit/50daeaf698ca61f85972067f7f2e70dd08824123) | garrytan |
| 2026-12-15 | [Fix /autoplan immutable file check under umask 0077 (#5476)](https://github.com/garrytan/gstack/commit/00a8d7d38b7b38b0d54641c7dbe82b0bff66e5fd) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
