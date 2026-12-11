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
| ⭐ **Stars** | 143.6k |
| 🍴 **Forks** | 21.3k |
| 🐞 **Open issues + PRs** | [41](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 307.8 MB |

## 📦 Recent releases

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · yesterday</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

### [v1.109.3.0](https://github.com/garrytan/gstack/releases/tag/v1.109.3.0) — gstack v1.109.3.0
<sub>2026-12-09 · 2d ago</sub>

> **gstack v1.109.3.0**
> **What's new**
> - Added a `bun` JSON-parsing and JSON-encoding fallback to `careful/bin/hook-extract.sh` (using `--no-env-file --config="${GSTACK_BUN_CONFIG:-/dev/null}"`) so catastrophic commands such as `rm -rf /` still hard-deny on Bun-only machines without `python3` or `node` on `PATH` instead of degrading to an ask or headless warning. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Extended `careful/bin/check-careful.sh` to match destructive PowerShell commands (`Remove-Item -Recurse/-Force`, `Format-Volume`, `Clear-Disk`, `Clear-Content`, `.NET` `IO.Directory`/`IO.File::Delete`, `Invoke-Expression`, `Start-Process` launching a shell, plus Windows PowerShell short aliases and `cmd /s` switches under native Windows Codex) when hooks report `tool_name=Bash` while keeping ordinary non-destructive commands and simple quoted mentions in `echo`/`printf`/`grep`/`rg` allowed. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Memory ingest now discovers and parses Gemini CLI session transcripts under `~/.gemini/tmp` (streaming JSONL, legacy JSON, and subagent chats), honoring `GEMINI_CONFIG_DIR`/`GEMINI_CLI_HOME`/`HOME`, canonical non-symlink containment, `new@` cutoff timestamps, and `--scan-secrets` rendered-page scanning. ([#5223](https://github.com/garrytan/gstack/pull/5223))
> - Carved `/learn`'s on-demand `taste.md` section across Gemini CLI and all external hosts so `gstack-learn/SKILL.md` matches Claude's lean footprint (~6.3k chars instead of ~16.7k), and guarded `/review` Step 1's `git fetch` to skip remote fetches when `GSTACK_OFFLINE=1` or when no `origin` remote is configured while still reporting stale base coverage. ([#5224](https://github.com/garrytan/gstack/pull/5224))
> …

### [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — gstack v1.109.2.0
<sub>2026-12-08 · 3d ago</sub>

> **gstack v1.109.2.0 (security release)**
> **Security release:** `Security cut for GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q (#5205 dompurify 3.5.1) plus Windows safety-hook fail-open fix (#5203)` (verified: commit a7786eff7afb names GHSA-hrxw-jjj6-2g2j). Every version since the previous release ships with it.
> **What's new**
> - Published two AI engineering research reports under `docs/research/` — a 30-day multi-agent engineering trace compendium (`docs/research/2026-12-month-agent-trace-compendium.md`) and a 15-entry (16-repository) open-source harness and empirical LLM survey on writing-as-thinking and fewer moving parts (`docs/research/2026-12-writing-and-simplicity-survey.md`) — with an index at `docs/research/README.md` linked from `docs/README.md`. ([#5212](https://github.com/garrytan/gstack/pull/5212))
> - Added the audited four-week software factory scorecard extract (`docs/research/2026-12-four-week-factory-audit.md`, covering Nov 7 to Dec 5, 2026) and linked its headline figures from `capy/README.md` while keeping the Oct 15 to 29, 2026 baseline intact. ([#5211](https://github.com/garrytan/gstack/pull/5211))
> - Declared `lib/diagram-render/dist/diagram-render.html` under `review_built` and `review_exclude_paths` in `.gstack/ship-policy.json` (raising `min_gstack_version` to `1.109.1.0`), so future deterministic rebuilds of the offline diagram-render bundle can be verified byte-for-byte in isolated staging and excluded from review diffs while keeping source inputs, lockfile, and `BUILD_INFO.json` in full review. ([#5201](https://github.com/garrytan/gstack/pull/5201))
> …

### [v1.109.1.0](https://github.com/garrytan/gstack/releases/tag/v1.109.1.0) — gstack v1.109.1.0
<sub>2026-12-08 · 3d ago</sub>

> **gstack v1.109.1.0**
> **What's new**
> - Added the `ux_design` (alias `design`) model role to `gstack-models resolve` and the optional `ux_design_model` preference slot in `config.yaml` and `preferences.yaml` (falling back to `agent_model` or `host` when unset), plus aligned cross-modal evaluation judge guidance in `docs/model-policy.md`. ([#5192](https://github.com/garrytan/gstack/pull/5192))
> - Extended `/port` (`bin/gstack-port`) with target-driven slice planning (`gstack-port plan --verify`), dependency graph cutting (`edges_cmd`), deterministic text-cutting fixes (block comments, multi-line strings, balanced brackets, whole newly added files), and workspace-safe scratch worktree verification. ([#5166](https://github.com/garrytan/gstack/pull/5166))
> - Added `bin/gstack-ablation-audit`, a zero-dependency CLI for auditing agent instruction ablations across three subcommands: `audit-transcripts` (workspace-scoped Claude Code and Codex JSONL file-open accounting, unobserved on-demand skill protection, and contamination leak detection), `blind-pack` (deterministic `Arm X` / `Arm Y` diff anonymization with a separate unblind key, residual leak scan, and verbosity-bias telemetry), and `check-bounds` (Intention-to-Treat before Per-Protocol reporting with baseline ceiling, floor, and noise-band cut refusals). ([#5139](https://github.com/garrytan/gstack/pull/5139))
> - Added 10 deterministic static checks to `gstack-design-lint` covering HTML metadata (`duplicate-meta-tag`, `relative-og-image`, `og-canonical-mismatch`, `invalid-json-ld`), accessibility (`unlabeled-icon-button`, `positive-tabindex`, `clickable-non-interactive`, `unlabeled-form-control`), and motion performance (`static-will-change`, `continuous-blur-animation`), and tightened the design ship floor to require absolute social image URLs, matching `og:url`/`canonical` tags, and never blocking paste in text fields. ([#5127](https://github.com/garrytan/gstack/pull/5127))
> …

### [v1.109.0.0](https://github.com/garrytan/gstack/releases/tag/v1.109.0.0) — gstack v1.109.0.0
<sub>2026-12-06 · 5d ago</sub>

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
| 2026-12-11 | [Improve skill selection descriptions, trim guard, and root skill list…](https://github.com/garrytan/gstack/commit/a5c8778e47f0f82c31488671211a2e1e487e5e6e) | garrytan |
| 2026-12-11 | [Scope test-knockout diff mode to changed functions (#5294)](https://github.com/garrytan/gstack/commit/d81418500bd7bdee007322346ccd86424e69b954) | garrytan |
| 2026-12-11 | [Add macOS Spotlight hygiene CLI, doctor warning, and setup hint (#5292)](https://github.com/garrytan/gstack/commit/9269394ec1c9113c76b026066623faa09c2ab9c1) | garrytan |
| 2026-12-11 | [Fix /review offline Codex preflight, pre-clean checks, and single-she…](https://github.com/garrytan/gstack/commit/6a290f110075d30f3f123dc4822a7f7464c31ac0) | garrytan |
| 2026-12-11 | [Keep consumer .gitignore files clean when syncing gbrain (#5293)](https://github.com/garrytan/gstack/commit/eced0ded2dedbbee3da7a59f2557fff4f82ab7bb) | garrytan |
| 2026-12-11 | [Accept review-log flags in any argument order (#5287)](https://github.com/garrytan/gstack/commit/ad04e947bdc05b40839f1dad3d77e547bdc42655) | garrytan |
| 2026-12-11 | [Let gstack-checks detect and run local repo checks when offline or wi…](https://github.com/garrytan/gstack/commit/3025105903651cc1324a1faa8b76dafb0d9d91ff) | garrytan |
| 2026-12-11 | [Fix analytics crash/overcount and smartypants closing quotes after da…](https://github.com/garrytan/gstack/commit/5feb5551353d3882f1b3c1296ccdacf167f076e0) | garrytan |
| 2026-12-11 | [Quiet routine unmatched paths on stderr in gstack-gate-diff by defaul…](https://github.com/garrytan/gstack/commit/c43e70055601b981a9899c5407426fda5ef8db76) | garrytan |
| 2026-12-11 | [Let visual gate save screenshots on filesystems without hard links (#…](https://github.com/garrytan/gstack/commit/72dfe61ada2d3bea5a8021203fbe1cd02db099a7) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
