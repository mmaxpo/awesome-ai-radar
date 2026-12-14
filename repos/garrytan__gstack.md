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
| ⭐ **Stars** | 144.0k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [55](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 2% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.111.2.0](https://github.com/garrytan/gstack/releases/tag/v1.111.2.0) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 315.6 MB |

## 📦 Recent releases

### [v1.111.2.0](https://github.com/garrytan/gstack/releases/tag/v1.111.2.0) — gstack v1.111.2.0
<sub>2026-12-13 · today</sub>

> **gstack v1.111.2.0 (hotfix release)**
> **What's new**
> - Scoped `/gstack-ship` outside-voice briefs for docs-only diffs and added a fail-closed pre-dispatch incompatibility stop path. ([#5376](https://github.com/garrytan/gstack/pull/5376))
> **Changes for maintainers**
> - Stable release can preview a one-time shorter wait for verified workflow fixes. ([#5375](https://github.com/garrytan/gstack/pull/5375))
> [Compare v1.111.1.0...v1.111.2.0](https://github.com/garrytan/gstack/compare/v1.111.1.0...v1.111.2.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.111.2.0/CHANGELOG.md)
> …

### [v1.111.1.0](https://github.com/garrytan/gstack/releases/tag/v1.111.1.0) — gstack v1.111.1.0
<sub>2026-12-13 · yesterday</sub>

> **gstack v1.111.1.0**
> **What's new**
> - Codex Persistent-mode safety guard and unattended worker effort pin: Unattended `gstack-crew` Codex workers now pass `-c model_reasoning_effort="high"` (replacing any inherited effort in `~/.codex/config.toml`) and refuse `persistent`, and Codex host test runners default to `high` while rejecting `persistent` without explicit opt-in. ([#5334](https://github.com/garrytan/gstack/pull/5334))
> - Support spaced and quoted plan paths in `gstack-approvals` and reject height-only viewport flags in `gstack-render`: `gstack-approvals plan-check` and `render --plan` now resolve plan directory paths that contain spaces (whether quoted or unquoted, tilde-prefixed or absolute), honor an explicit `HOME` passed to the resolver, and reject malformed quotes or ambiguous unquoted inputs with a clear error instead of looking up a truncated folder name. ([#5342](https://github.com/garrytan/gstack/pull/5342))
> - `$B text` preserves page line breaks: Reading `innerText` from a detached `<body>` clone previously fell back to `textContent`, running text together across `<br>`, list items, and table cells. ([#5356](https://github.com/garrytan/gstack/pull/5356))
> - Clear error for `cookie-import-browser --domain` on blank tabs: Running `$B cookie-import-browser <browser> --domain <host>` when the active tab is not an HTTP(S) page (such as `about:blank`) now returns `no_target_page` telling you to open the target site first (`goto https://<host>`), instead of reporting `target_changed` and telling you to reopen the cookie picker. ([#5328](https://github.com/garrytan/gstack/pull/5328))
> …

### [v1.111.0.0](https://github.com/garrytan/gstack/releases/tag/v1.111.0.0) — gstack v1.111.0.0
<sub>2026-12-12 · 2d ago</sub>

> **gstack v1.111.0.0**
> Minor release adding sandboxed headless `$B run-code`, switching the OpenAI frontier default to GPT-6.3 Astra, isolating cross-repo state folders with committed `.gstack/decisions.jsonl` support, adding GitLab host routing, and shipping two urgent safety fixes (`design/src/auth.ts` home resolution when `HOME` is unset and `bin/gstack-uninstall` ownership scoping) alongside a full reliability sweep across browse, QA, review, and shipping.
> **What's new**
> - Faster, safer browser actions and clearer failure diagnostics: Replaced the unconditional 2-second `networkidle` stall on `click`, `fill`, `select`, and `chain` with fast post-action settling so pages with polling or SSE streams stay responsive while full-page navigations and action-triggered XHRs still settle. ([#5291](https://github.com/garrytan/gstack/pull/5291))
> - Sandboxed headless `$B run-code` over single-tab scoped CDP: Added an opt-in `$B run-code` command that runs a multi-step Playwright function (`Page`/`Locator` plus `saveArtifact`, `snapshot`, `sleep`, and `settle`) in an isolated Bun worker attached strictly to one authorized headless tab via a deny-default CDP proxy. ([#5310](https://github.com/garrytan/gstack/pull/5310))
> - GitLab host routing for shipping helpers: `gstack-issue-guard`, `gstack-issue-links`, and `gstack-ship-release` (`finish` and `push --gate-open`) now detect GitLab remotes (or accept `--host github|gitlab`) and call `glab` with verified flags instead of calling `gh`, handle nested GitLab subgroup paths (`group/sub/repo#N`), report unsupported GitHub-only enrichments explicitly, and fail closed on unrecognized hosts or malformed `glab` JSON. ([#5320](https://github.com/garrytan/gstack/pull/5320))
> …

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · 4d ago</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

### [v1.109.3.0](https://github.com/garrytan/gstack/releases/tag/v1.109.3.0) — gstack v1.109.3.0
<sub>2026-12-09 · 5d ago</sub>

> **gstack v1.109.3.0**
> **What's new**
> - Added a `bun` JSON-parsing and JSON-encoding fallback to `careful/bin/hook-extract.sh` (using `--no-env-file --config="${GSTACK_BUN_CONFIG:-/dev/null}"`) so catastrophic commands such as `rm -rf /` still hard-deny on Bun-only machines without `python3` or `node` on `PATH` instead of degrading to an ask or headless warning. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Extended `careful/bin/check-careful.sh` to match destructive PowerShell commands (`Remove-Item -Recurse/-Force`, `Format-Volume`, `Clear-Disk`, `Clear-Content`, `.NET` `IO.Directory`/`IO.File::Delete`, `Invoke-Expression`, `Start-Process` launching a shell, plus Windows PowerShell short aliases and `cmd /s` switches under native Windows Codex) when hooks report `tool_name=Bash` while keeping ordinary non-destructive commands and simple quoted mentions in `echo`/`printf`/`grep`/`rg` allowed. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Memory ingest now discovers and parses Gemini CLI session transcripts under `~/.gemini/tmp` (streaming JSONL, legacy JSON, and subagent chats), honoring `GEMINI_CONFIG_DIR`/`GEMINI_CLI_HOME`/`HOME`, canonical non-symlink containment, `new@` cutoff timestamps, and `--scan-secrets` rendered-page scanning. ([#5223](https://github.com/garrytan/gstack/pull/5223))
> - Carved `/learn`'s on-demand `taste.md` section across Gemini CLI and all external hosts so `gstack-learn/SKILL.md` matches Claude's lean footprint (~6.3k chars instead of ~16.7k), and guarded `/review` Step 1's `git fetch` to skip remote fetches when `GSTACK_OFFLINE=1` or when no `origin` remote is configured while still reporting stale base coverage. ([#5224](https://github.com/garrytan/gstack/pull/5224))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [v1.111.7.0 release (#5433)](https://github.com/garrytan/gstack/commit/9ef65e34ab3a2c3b0ae38d73528e111b84f05f66) | garrytan |
| 2026-12-14 | [Accept carried review passes bound to the current tree (#5431)](https://github.com/garrytan/gstack/commit/f1b764b7111947a3f5b7475e1636bb9725a1b0d4) | garrytan |
| 2026-12-14 | [Speed up release gate by batching git note reads and hydrating partia…](https://github.com/garrytan/gstack/commit/5a9bf04b5c33b8c5ab0e5762471d52bac4a0067f) | garrytan |
| 2026-12-14 | [Run heavy Linux free-suite shards on ubicloud-standard-8 with fork pr…](https://github.com/garrytan/gstack/commit/0f20bc11128b3df483f38ec3a6cb708849478e79) | garrytan |
| 2026-12-14 | [Allow clean reruns to ship after earlier stopped or abandoned runs (#…](https://github.com/garrytan/gstack/commit/65435dcf7a7c55fe9fe8caf22f7979250043dc81) | garrytan |
| 2026-12-14 | [v1.111.6.0 release (#5425)](https://github.com/garrytan/gstack/commit/b37bc6dcbc9f9de69a6b0e0dbbc9ae48130b6f5e) | garrytan |
| 2026-12-14 | [Warn in pre-gate when new loops run a subprocess per item (#5412)](https://github.com/garrytan/gstack/commit/2b1117f69c8c20bea9bbae484469f0411e4a48b3) | garrytan |
| 2026-12-14 | [Fix scheduled release gates failing when new PRs merge to main (#5409)](https://github.com/garrytan/gstack/commit/5f2a076b3e7f03d32528a68b2fc3921159f47bbc) | garrytan |
| 2026-12-14 | [Balance Free Tests sub-shards and skip redundant cached apt installs …](https://github.com/garrytan/gstack/commit/61efa9aad6c876751c23f2dbb7775bb388c38bbc) | garrytan |
| 2026-12-14 | [Match quarantined review reruns and multi-bullet non-blocking finding…](https://github.com/garrytan/gstack/commit/7daaf304a0878f1df07f32cf46af02e2c8330604) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
