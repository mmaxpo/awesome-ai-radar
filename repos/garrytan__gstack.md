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
| ⭐ **Stars** | 143.9k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [41](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.111.1.0](https://github.com/garrytan/gstack/releases/tag/v1.111.1.0) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 318.9 MB |

## 📦 Recent releases

### [v1.111.1.0](https://github.com/garrytan/gstack/releases/tag/v1.111.1.0) — gstack v1.111.1.0
<sub>2026-12-13 · today</sub>

> **gstack v1.111.1.0**
> **What's new**
> - Codex Persistent-mode safety guard and unattended worker effort pin: Unattended `gstack-crew` Codex workers now pass `-c model_reasoning_effort="high"` (replacing any inherited effort in `~/.codex/config.toml`) and refuse `persistent`, and Codex host test runners default to `high` while rejecting `persistent` without explicit opt-in. ([#5334](https://github.com/garrytan/gstack/pull/5334))
> - Support spaced and quoted plan paths in `gstack-approvals` and reject height-only viewport flags in `gstack-render`: `gstack-approvals plan-check` and `render --plan` now resolve plan directory paths that contain spaces (whether quoted or unquoted, tilde-prefixed or absolute), honor an explicit `HOME` passed to the resolver, and reject malformed quotes or ambiguous unquoted inputs with a clear error instead of looking up a truncated folder name. ([#5342](https://github.com/garrytan/gstack/pull/5342))
> - `$B text` preserves page line breaks: Reading `innerText` from a detached `<body>` clone previously fell back to `textContent`, running text together across `<br>`, list items, and table cells. ([#5356](https://github.com/garrytan/gstack/pull/5356))
> - Clear error for `cookie-import-browser --domain` on blank tabs: Running `$B cookie-import-browser <browser> --domain <host>` when the active tab is not an HTTP(S) page (such as `about:blank`) now returns `no_target_page` telling you to open the target site first (`goto https://<host>`), instead of reporting `target_changed` and telling you to reopen the cookie picker. ([#5328](https://github.com/garrytan/gstack/pull/5328))
> …

### [v1.111.0.0](https://github.com/garrytan/gstack/releases/tag/v1.111.0.0) — gstack v1.111.0.0
<sub>2026-12-12 · yesterday</sub>

> **gstack v1.111.0.0**
> Minor release adding sandboxed headless `$B run-code`, switching the OpenAI frontier default to GPT-6.3 Astra, isolating cross-repo state folders with committed `.gstack/decisions.jsonl` support, adding GitLab host routing, and shipping two urgent safety fixes (`design/src/auth.ts` home resolution when `HOME` is unset and `bin/gstack-uninstall` ownership scoping) alongside a full reliability sweep across browse, QA, review, and shipping.
> **What's new**
> - Faster, safer browser actions and clearer failure diagnostics: Replaced the unconditional 2-second `networkidle` stall on `click`, `fill`, `select`, and `chain` with fast post-action settling so pages with polling or SSE streams stay responsive while full-page navigations and action-triggered XHRs still settle. ([#5291](https://github.com/garrytan/gstack/pull/5291))
> - Sandboxed headless `$B run-code` over single-tab scoped CDP: Added an opt-in `$B run-code` command that runs a multi-step Playwright function (`Page`/`Locator` plus `saveArtifact`, `snapshot`, `sleep`, and `settle`) in an isolated Bun worker attached strictly to one authorized headless tab via a deny-default CDP proxy. ([#5310](https://github.com/garrytan/gstack/pull/5310))
> - GitLab host routing for shipping helpers: `gstack-issue-guard`, `gstack-issue-links`, and `gstack-ship-release` (`finish` and `push --gate-open`) now detect GitLab remotes (or accept `--host github|gitlab`) and call `glab` with verified flags instead of calling `gh`, handle nested GitLab subgroup paths (`group/sub/repo#N`), report unsupported GitHub-only enrichments explicitly, and fail closed on unrecognized hosts or malformed `glab` JSON. ([#5320](https://github.com/garrytan/gstack/pull/5320))
> …

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · 3d ago</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

### [v1.109.3.0](https://github.com/garrytan/gstack/releases/tag/v1.109.3.0) — gstack v1.109.3.0
<sub>2026-12-09 · 4d ago</sub>

> **gstack v1.109.3.0**
> **What's new**
> - Added a `bun` JSON-parsing and JSON-encoding fallback to `careful/bin/hook-extract.sh` (using `--no-env-file --config="${GSTACK_BUN_CONFIG:-/dev/null}"`) so catastrophic commands such as `rm -rf /` still hard-deny on Bun-only machines without `python3` or `node` on `PATH` instead of degrading to an ask or headless warning. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Extended `careful/bin/check-careful.sh` to match destructive PowerShell commands (`Remove-Item -Recurse/-Force`, `Format-Volume`, `Clear-Disk`, `Clear-Content`, `.NET` `IO.Directory`/`IO.File::Delete`, `Invoke-Expression`, `Start-Process` launching a shell, plus Windows PowerShell short aliases and `cmd /s` switches under native Windows Codex) when hooks report `tool_name=Bash` while keeping ordinary non-destructive commands and simple quoted mentions in `echo`/`printf`/`grep`/`rg` allowed. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Memory ingest now discovers and parses Gemini CLI session transcripts under `~/.gemini/tmp` (streaming JSONL, legacy JSON, and subagent chats), honoring `GEMINI_CONFIG_DIR`/`GEMINI_CLI_HOME`/`HOME`, canonical non-symlink containment, `new@` cutoff timestamps, and `--scan-secrets` rendered-page scanning. ([#5223](https://github.com/garrytan/gstack/pull/5223))
> - Carved `/learn`'s on-demand `taste.md` section across Gemini CLI and all external hosts so `gstack-learn/SKILL.md` matches Claude's lean footprint (~6.3k chars instead of ~16.7k), and guarded `/review` Step 1's `git fetch` to skip remote fetches when `GSTACK_OFFLINE=1` or when no `origin` remote is configured while still reporting stale base coverage. ([#5224](https://github.com/garrytan/gstack/pull/5224))
> …

### [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — gstack v1.109.2.0
<sub>2026-12-08 · 5d ago</sub>

> **gstack v1.109.2.0 (security release)**
> **Security release:** `Security cut for GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q (#5205 dompurify 3.5.1) plus Windows safety-hook fail-open fix (#5203)` (verified: commit a7786eff7afb names GHSA-hrxw-jjj6-2g2j). Every version since the previous release ships with it.
> **What's new**
> - Published two AI engineering research reports under `docs/research/` — a 30-day multi-agent engineering trace compendium (`docs/research/2026-12-month-agent-trace-compendium.md`) and a 15-entry (16-repository) open-source harness and empirical LLM survey on writing-as-thinking and fewer moving parts (`docs/research/2026-12-writing-and-simplicity-survey.md`) — with an index at `docs/research/README.md` linked from `docs/README.md`. ([#5212](https://github.com/garrytan/gstack/pull/5212))
> - Added the audited four-week software factory scorecard extract (`docs/research/2026-12-four-week-factory-audit.md`, covering Nov 7 to Dec 5, 2026) and linked its headline figures from `capy/README.md` while keeping the Oct 15 to 29, 2026 baseline intact. ([#5211](https://github.com/garrytan/gstack/pull/5211))
> - Declared `lib/diagram-render/dist/diagram-render.html` under `review_built` and `review_exclude_paths` in `.gstack/ship-policy.json` (raising `min_gstack_version` to `1.109.1.0`), so future deterministic rebuilds of the offline diagram-render bundle can be verified byte-for-byte in isolated staging and excluded from review diffs while keeping source inputs, lockfile, and `BUILD_INFO.json` in full review. ([#5201](https://github.com/garrytan/gstack/pull/5201))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [v1.111.1.0 release (#5370)](https://github.com/garrytan/gstack/commit/2f2e799f262306c130b2c251f99dbd0311b74cbe) | garrytan |
| 2026-12-13 | [Cut extra subprocess forks at skill startup and fix strace fork count…](https://github.com/garrytan/gstack/commit/f6efe3dd5c47d603d37474a6daa11bd3b2fe86b7) | garrytan |
| 2026-12-13 | [Stop failing the hook consent test on plain decline wording (#5366)](https://github.com/garrytan/gstack/commit/cb058bff3c9b295e2abb9a0610f4eba38bc44bc2) | garrytan |
| 2026-12-13 | [Clarify Vorflux sandbox CI reuse and documentation audit recovery doc…](https://github.com/garrytan/gstack/commit/f14f19666c6209291571bdb62e6dc53418a50922) | garrytan |
| 2026-12-13 | [Fix /plan-ceo-review stop gate timeout on Windows (#5365)](https://github.com/garrytan/gstack/commit/6841b5b9b09a4e56acfdcf5351f79a77a65079e3) | garrytan |
| 2026-12-13 | [Add stateful reference-model and virtual-time testing guidance to eng…](https://github.com/garrytan/gstack/commit/890dfcdb87724eff75b8e1b2b189b6480f550830) | garrytan |
| 2026-12-13 | [Stop prompting the owner for routine shipping budget adjustments (#5357)](https://github.com/garrytan/gstack/commit/e9b8f940411a02d9f5df854fffaf251cd6cdf842) | garrytan |
| 2026-12-13 | [Keep prior review rounds when a ship run stops early (#5359)](https://github.com/garrytan/gstack/commit/36a8d6b3f62afd3a06fad661745ea9172e0b7526) | garrytan |
| 2026-12-13 | [Prevent hook and learning data loss in gstack-redact and gstack-learn…](https://github.com/garrytan/gstack/commit/528efbea46777c8facc87c56b7a34a86250af6c9) | garrytan |
| 2026-12-13 | [Preserve page line breaks in $B text and diff (#5356)](https://github.com/garrytan/gstack/commit/e9951946cc06dc7690fc1fee3f33507649df0407) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
