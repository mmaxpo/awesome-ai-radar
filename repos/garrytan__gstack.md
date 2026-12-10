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
| ⭐ **Stars** | 143.4k |
| 🍴 **Forks** | 21.3k |
| 🐞 **Open issues + PRs** | [39](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 307.1 MB |

## 📦 Recent releases

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · today</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

### [v1.109.3.0](https://github.com/garrytan/gstack/releases/tag/v1.109.3.0) — gstack v1.109.3.0
<sub>2026-12-09 · yesterday</sub>

> **gstack v1.109.3.0**
> **What's new**
> - Added a `bun` JSON-parsing and JSON-encoding fallback to `careful/bin/hook-extract.sh` (using `--no-env-file --config="${GSTACK_BUN_CONFIG:-/dev/null}"`) so catastrophic commands such as `rm -rf /` still hard-deny on Bun-only machines without `python3` or `node` on `PATH` instead of degrading to an ask or headless warning. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Extended `careful/bin/check-careful.sh` to match destructive PowerShell commands (`Remove-Item -Recurse/-Force`, `Format-Volume`, `Clear-Disk`, `Clear-Content`, `.NET` `IO.Directory`/`IO.File::Delete`, `Invoke-Expression`, `Start-Process` launching a shell, plus Windows PowerShell short aliases and `cmd /s` switches under native Windows Codex) when hooks report `tool_name=Bash` while keeping ordinary non-destructive commands and simple quoted mentions in `echo`/`printf`/`grep`/`rg` allowed. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Memory ingest now discovers and parses Gemini CLI session transcripts under `~/.gemini/tmp` (streaming JSONL, legacy JSON, and subagent chats), honoring `GEMINI_CONFIG_DIR`/`GEMINI_CLI_HOME`/`HOME`, canonical non-symlink containment, `new@` cutoff timestamps, and `--scan-secrets` rendered-page scanning. ([#5223](https://github.com/garrytan/gstack/pull/5223))
> - Carved `/learn`'s on-demand `taste.md` section across Gemini CLI and all external hosts so `gstack-learn/SKILL.md` matches Claude's lean footprint (~6.3k chars instead of ~16.7k), and guarded `/review` Step 1's `git fetch` to skip remote fetches when `GSTACK_OFFLINE=1` or when no `origin` remote is configured while still reporting stale base coverage. ([#5224](https://github.com/garrytan/gstack/pull/5224))
> …

### [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — gstack v1.109.2.0
<sub>2026-12-08 · 2d ago</sub>

> **gstack v1.109.2.0 (security release)**
> **Security release:** `Security cut for GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q (#5205 dompurify 3.5.1) plus Windows safety-hook fail-open fix (#5203)` (verified: commit a7786eff7afb names GHSA-hrxw-jjj6-2g2j). Every version since the previous release ships with it.
> **What's new**
> - Published two AI engineering research reports under `docs/research/` — a 30-day multi-agent engineering trace compendium (`docs/research/2026-12-month-agent-trace-compendium.md`) and a 15-entry (16-repository) open-source harness and empirical LLM survey on writing-as-thinking and fewer moving parts (`docs/research/2026-12-writing-and-simplicity-survey.md`) — with an index at `docs/research/README.md` linked from `docs/README.md`. ([#5212](https://github.com/garrytan/gstack/pull/5212))
> - Added the audited four-week software factory scorecard extract (`docs/research/2026-12-four-week-factory-audit.md`, covering Nov 7 to Dec 5, 2026) and linked its headline figures from `capy/README.md` while keeping the Oct 15 to 29, 2026 baseline intact. ([#5211](https://github.com/garrytan/gstack/pull/5211))
> - Declared `lib/diagram-render/dist/diagram-render.html` under `review_built` and `review_exclude_paths` in `.gstack/ship-policy.json` (raising `min_gstack_version` to `1.109.1.0`), so future deterministic rebuilds of the offline diagram-render bundle can be verified byte-for-byte in isolated staging and excluded from review diffs while keeping source inputs, lockfile, and `BUILD_INFO.json` in full review. ([#5201](https://github.com/garrytan/gstack/pull/5201))
> …

### [v1.109.1.0](https://github.com/garrytan/gstack/releases/tag/v1.109.1.0) — gstack v1.109.1.0
<sub>2026-12-08 · 2d ago</sub>

> **gstack v1.109.1.0**
> **What's new**
> - Added the `ux_design` (alias `design`) model role to `gstack-models resolve` and the optional `ux_design_model` preference slot in `config.yaml` and `preferences.yaml` (falling back to `agent_model` or `host` when unset), plus aligned cross-modal evaluation judge guidance in `docs/model-policy.md`. ([#5192](https://github.com/garrytan/gstack/pull/5192))
> - Extended `/port` (`bin/gstack-port`) with target-driven slice planning (`gstack-port plan --verify`), dependency graph cutting (`edges_cmd`), deterministic text-cutting fixes (block comments, multi-line strings, balanced brackets, whole newly added files), and workspace-safe scratch worktree verification. ([#5166](https://github.com/garrytan/gstack/pull/5166))
> - Added `bin/gstack-ablation-audit`, a zero-dependency CLI for auditing agent instruction ablations across three subcommands: `audit-transcripts` (workspace-scoped Claude Code and Codex JSONL file-open accounting, unobserved on-demand skill protection, and contamination leak detection), `blind-pack` (deterministic `Arm X` / `Arm Y` diff anonymization with a separate unblind key, residual leak scan, and verbosity-bias telemetry), and `check-bounds` (Intention-to-Treat before Per-Protocol reporting with baseline ceiling, floor, and noise-band cut refusals). ([#5139](https://github.com/garrytan/gstack/pull/5139))
> - Added 10 deterministic static checks to `gstack-design-lint` covering HTML metadata (`duplicate-meta-tag`, `relative-og-image`, `og-canonical-mismatch`, `invalid-json-ld`), accessibility (`unlabeled-icon-button`, `positive-tabindex`, `clickable-non-interactive`, `unlabeled-form-control`), and motion performance (`static-will-change`, `continuous-blur-animation`), and tightened the design ship floor to require absolute social image URLs, matching `og:url`/`canonical` tags, and never blocking paste in text fields. ([#5127](https://github.com/garrytan/gstack/pull/5127))
> …

### [v1.109.0.0](https://github.com/garrytan/gstack/releases/tag/v1.109.0.0) — gstack v1.109.0.0
<sub>2026-12-06 · 4d ago</sub>

> **gstack v1.109.0.0**
> **What's new**
> - Document daily issue-intake triage, cross-repository `/spec` issue filing, and multi-agent planning guidelines (thanks @ElNeMeR70): - Add a daily issue-intake automation template (`captain/templates/automation-issue-intake.md`) and document the triage schedule for both Capy and standalone setups in `docs/triage.md`. - Document how `/spec` files issues into another repository your team owns via `GH_REPO` or `gh repo set-default`, including `--repo-visibility`, exit `3` fallback handling, and Capy `HOST_PUBLISH:` hand-off in `spec/sections/gate-and-file.md.tmpl`. - Clarify how workers handle mid-build findings that invalidate an approved plan, when to escalate `/autoplan` from `--kind feature` to `--full`, and when to start with `/office-hours` or `/plan-ceo-review`. ([#5093](https://github.com/garrytan/gstack/pull/5093))
> - Hardened decision-preservation and restore-backfill edge cases in `bin/gstack-context-checkpoint`: - Recognized non-code Q&A placeholders such as `No code changes` (and qualified variants like `No code changes (Q&A only)`) as stub entries so short inquiry turns merge still-open active decisions, reversals, and open promises into the saved file without keeping placeholder text. - Let `--replace` checkpoints seed their own new decisions, reversals, and promises for later stub saves and restores while still blocking older pre-replace history. - Accumulated reversals across intermediate checkpoints during multi-hop `restore` backfill so an intermediate reversal keeps older superseded decisions and promises suppressed. - Pruned contradicted prior opposite reversal lines when a decision is re-reversed (while keeping unrelated reversals intact), honored explicit `Open Promises: None` on dirty-checkout same-HEAD restores, deduplicated overlapping promises in sparse-stub restore backfills, ranked same-second `--clear`/`--replace` checkpoints ahead of older same-second saves on default restore, and removed the 200-file pre-branch cap during `save` discovery. ([#5109](https://github.com/garrytan/gstack/pull/5109))
> - Prevented JSONL append data loss when an existing log file's last line lacks a trailing newline, and unblocked the `v1.27.0.0` upgrade migration when a user's brain repository has a custom name (thanks @Barack-zero-to-one): - `appendJsonl` in `lib/jsonl-store.ts` now checks the last byte of an existing non-empty file over the same `O_APPEND` file descriptor and prepends a newline when missing, keeping both the previous record and the newly written record readable across decision logs, evidence stores, memory helpers, and redaction audit logs. - `gstack-upgrade/migrations/v1.27.0.0.sh` now inspects the repository name recorded in the remote URL before attempting a GitHub rename, skipping the rename when the repository uses a custom name so `./setup` and `/gstack-upgrade` finish cleanly and later migrations run. ([#5095](https://github.com/garrytan/gstack/pull/5095))
> - `/land-and-deploy` and `/landing-report` now read pinned version files, and `/spec` now anchors code references by symbol or section (thanks @mikhailsal and @harsha0602): - Added `gstack-version-bump at <ref>` and updated `/land-and-deploy` Step 3.4 and `/landing-report` Step 2 to use it instead of reading `<ref>:VERSION` directly, so repositories pinning their version in `package.json` or another file through `.gstack/version-path` run duplicate-version drift checks and show real version labels instead of `unavailable: bad version` or `0.0.0.0`. - Updated `/spec` discovery, Current State, Files Reference, and Full Inventory guidance to cite repo-relative paths with symbol or section names (and commit-pinned line links when exact code is evidence) instead of bare line numbers that drift after later edits. ([#5104](https://github.com/garrytan/gstack/pull/5104))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Recognize plain manual-integration wording in the pre-push hook bound…](https://github.com/garrytan/gstack/commit/42cdafbb61bc48e67cfa115b7b6895e5d716874b) | garrytan |
| 2026-12-10 | [v1.110.3.0 release (#5267)](https://github.com/garrytan/gstack/commit/be20e6f4fc329c3b0be59cb9243e42aad029c3fc) | garrytan |
| 2026-12-10 | [Fix Codex and external host home-directory skill path rewrites (#5266)](https://github.com/garrytan/gstack/commit/b76f9964e7ea9536914907e3e14621fdecae730d) | garrytan |
| 2026-12-10 | [Add safe 3-way slice cutting and revert protection to /port (#5263)](https://github.com/garrytan/gstack/commit/5b55109a3e5ad94b1d3f481aa01cb8e3723d9524) | garrytan |
| 2026-12-10 | [The secrets check stops reading GitHub comment URLs as phone numbers …](https://github.com/garrytan/gstack/commit/c5ac3d0d4d1ccd24a6eaded0444a679b89c989c5) | garrytan |
| 2026-12-10 | [Clarify owner vs. controller approval rulings and --owner-ref require…](https://github.com/garrytan/gstack/commit/e052fefe3db09942cd3bb60f8e69178bc8d21c74) | garrytan |
| 2026-12-10 | [Fix design compare missing uppercase images and allowing empty lists …](https://github.com/garrytan/gstack/commit/aa6e98214868857a55408ccf37b6902cd3e9b91c) | garrytan |
| 2026-12-10 | [v1.110.2.0 release (#5261)](https://github.com/garrytan/gstack/commit/4d6a0045de52c7fafa2e22d4bf78278eacb14f75) | garrytan |
| 2026-12-10 | [Relocate browse state and Chromium profile out of cloud-synced folder…](https://github.com/garrytan/gstack/commit/2ed6cc19b72766557a8d12271af47d5e7eaf945b) | garrytan |
| 2026-12-10 | [v1.110.1.0 release (#5257)](https://github.com/garrytan/gstack/commit/beea6d41d9c3f5e0e3c0c3be8487d89be72acfaa) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
