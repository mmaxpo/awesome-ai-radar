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
| ⭐ **Stars** | 143.8k |
| 🍴 **Forks** | 21.4k |
| 🐞 **Open issues + PRs** | [35](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.111.0.0](https://github.com/garrytan/gstack/releases/tag/v1.111.0.0) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 313.7 MB |

## 📦 Recent releases

### [v1.111.0.0](https://github.com/garrytan/gstack/releases/tag/v1.111.0.0) — gstack v1.111.0.0
<sub>2026-12-12 · today</sub>

> **gstack v1.111.0.0**
> Minor release adding sandboxed headless `$B run-code`, switching the OpenAI frontier default to GPT-6.3 Astra, isolating cross-repo state folders with committed `.gstack/decisions.jsonl` support, adding GitLab host routing, and shipping two urgent safety fixes (`design/src/auth.ts` home resolution when `HOME` is unset and `bin/gstack-uninstall` ownership scoping) alongside a full reliability sweep across browse, QA, review, and shipping.
> **What's new**
> - Faster, safer browser actions and clearer failure diagnostics: Replaced the unconditional 2-second `networkidle` stall on `click`, `fill`, `select`, and `chain` with fast post-action settling so pages with polling or SSE streams stay responsive while full-page navigations and action-triggered XHRs still settle. ([#5291](https://github.com/garrytan/gstack/pull/5291))
> - Sandboxed headless `$B run-code` over single-tab scoped CDP: Added an opt-in `$B run-code` command that runs a multi-step Playwright function (`Page`/`Locator` plus `saveArtifact`, `snapshot`, `sleep`, and `settle`) in an isolated Bun worker attached strictly to one authorized headless tab via a deny-default CDP proxy. ([#5310](https://github.com/garrytan/gstack/pull/5310))
> - GitLab host routing for shipping helpers: `gstack-issue-guard`, `gstack-issue-links`, and `gstack-ship-release` (`finish` and `push --gate-open`) now detect GitLab remotes (or accept `--host github|gitlab`) and call `glab` with verified flags instead of calling `gh`, handle nested GitLab subgroup paths (`group/sub/repo#N`), report unsupported GitHub-only enrichments explicitly, and fail closed on unrecognized hosts or malformed `glab` JSON. ([#5320](https://github.com/garrytan/gstack/pull/5320))
> …

### [v1.110.3.0](https://github.com/garrytan/gstack/releases/tag/v1.110.3.0) — gstack v1.110.3.0
<sub>2026-12-10 · 2d ago</sub>

> **gstack v1.110.3.0**
> **What's new**
> - Clearer approval-ruling docs. ([#5264](https://github.com/garrytan/gstack/pull/5264))
> - Design compare image inputs: `$D compare` now matches uppercase `.PNG`, `.JPG`, and `.JPEG` files in `--images` globs, drops empty or whitespace-only entries, and exits with a clear error naming the input instead of writing a 0-option board when no images resolve. ([#5262](https://github.com/garrytan/gstack/pull/5262))
> - Add `gstack-port cut` for always-3-way tree-level slice cutting (`git merge-tree --write-tree --merge-base`), fail-closed pre-config remote base fetch, and prerequisite slice containment checks, replacing unsafe whole-file `git restore --source` cut recipes. ([#5263](https://github.com/garrytan/gstack/pull/5263))
> - Relocate browse state and `chromium-profile` out of cloud-synced folders (macOS `Library/CloudStorage`, iCloud Drive, OneDrive, Dropbox, Google Drive, Box, pCloud, Nextcloud, ownCloud, and Windows `%OneDrive%` roots, including symlinks into them) to an isolated owner-only local directory under `~/.gstack/browse-state/`, preventing cloud sync storms and credential/cookie uploads (#5258, thanks @YogiAdhik). ([#5259](https://github.com/garrytan/gstack/pull/5259))
> …

### [v1.109.3.0](https://github.com/garrytan/gstack/releases/tag/v1.109.3.0) — gstack v1.109.3.0
<sub>2026-12-09 · 3d ago</sub>

> **gstack v1.109.3.0**
> **What's new**
> - Added a `bun` JSON-parsing and JSON-encoding fallback to `careful/bin/hook-extract.sh` (using `--no-env-file --config="${GSTACK_BUN_CONFIG:-/dev/null}"`) so catastrophic commands such as `rm -rf /` still hard-deny on Bun-only machines without `python3` or `node` on `PATH` instead of degrading to an ask or headless warning. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Extended `careful/bin/check-careful.sh` to match destructive PowerShell commands (`Remove-Item -Recurse/-Force`, `Format-Volume`, `Clear-Disk`, `Clear-Content`, `.NET` `IO.Directory`/`IO.File::Delete`, `Invoke-Expression`, `Start-Process` launching a shell, plus Windows PowerShell short aliases and `cmd /s` switches under native Windows Codex) when hooks report `tool_name=Bash` while keeping ordinary non-destructive commands and simple quoted mentions in `echo`/`printf`/`grep`/`rg` allowed. ([#5217](https://github.com/garrytan/gstack/pull/5217))
> - Memory ingest now discovers and parses Gemini CLI session transcripts under `~/.gemini/tmp` (streaming JSONL, legacy JSON, and subagent chats), honoring `GEMINI_CONFIG_DIR`/`GEMINI_CLI_HOME`/`HOME`, canonical non-symlink containment, `new@` cutoff timestamps, and `--scan-secrets` rendered-page scanning. ([#5223](https://github.com/garrytan/gstack/pull/5223))
> - Carved `/learn`'s on-demand `taste.md` section across Gemini CLI and all external hosts so `gstack-learn/SKILL.md` matches Claude's lean footprint (~6.3k chars instead of ~16.7k), and guarded `/review` Step 1's `git fetch` to skip remote fetches when `GSTACK_OFFLINE=1` or when no `origin` remote is configured while still reporting stale base coverage. ([#5224](https://github.com/garrytan/gstack/pull/5224))
> …

### [v1.109.2.0](https://github.com/garrytan/gstack/releases/tag/v1.109.2.0) — gstack v1.109.2.0
<sub>2026-12-08 · 4d ago</sub>

> **gstack v1.109.2.0 (security release)**
> **Security release:** `Security cut for GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q (#5205 dompurify 3.5.1) plus Windows safety-hook fail-open fix (#5203)` (verified: commit a7786eff7afb names GHSA-hrxw-jjj6-2g2j). Every version since the previous release ships with it.
> **What's new**
> - Published two AI engineering research reports under `docs/research/` — a 30-day multi-agent engineering trace compendium (`docs/research/2026-12-month-agent-trace-compendium.md`) and a 15-entry (16-repository) open-source harness and empirical LLM survey on writing-as-thinking and fewer moving parts (`docs/research/2026-12-writing-and-simplicity-survey.md`) — with an index at `docs/research/README.md` linked from `docs/README.md`. ([#5212](https://github.com/garrytan/gstack/pull/5212))
> - Added the audited four-week software factory scorecard extract (`docs/research/2026-12-four-week-factory-audit.md`, covering Nov 7 to Dec 5, 2026) and linked its headline figures from `capy/README.md` while keeping the Oct 15 to 29, 2026 baseline intact. ([#5211](https://github.com/garrytan/gstack/pull/5211))
> - Declared `lib/diagram-render/dist/diagram-render.html` under `review_built` and `review_exclude_paths` in `.gstack/ship-policy.json` (raising `min_gstack_version` to `1.109.1.0`), so future deterministic rebuilds of the offline diagram-render bundle can be verified byte-for-byte in isolated staging and excluded from review diffs while keeping source inputs, lockfile, and `BUILD_INFO.json` in full review. ([#5201](https://github.com/garrytan/gstack/pull/5201))
> …

### [v1.109.1.0](https://github.com/garrytan/gstack/releases/tag/v1.109.1.0) — gstack v1.109.1.0
<sub>2026-12-08 · 4d ago</sub>

> **gstack v1.109.1.0**
> **What's new**
> - Added the `ux_design` (alias `design`) model role to `gstack-models resolve` and the optional `ux_design_model` preference slot in `config.yaml` and `preferences.yaml` (falling back to `agent_model` or `host` when unset), plus aligned cross-modal evaluation judge guidance in `docs/model-policy.md`. ([#5192](https://github.com/garrytan/gstack/pull/5192))
> - Extended `/port` (`bin/gstack-port`) with target-driven slice planning (`gstack-port plan --verify`), dependency graph cutting (`edges_cmd`), deterministic text-cutting fixes (block comments, multi-line strings, balanced brackets, whole newly added files), and workspace-safe scratch worktree verification. ([#5166](https://github.com/garrytan/gstack/pull/5166))
> - Added `bin/gstack-ablation-audit`, a zero-dependency CLI for auditing agent instruction ablations across three subcommands: `audit-transcripts` (workspace-scoped Claude Code and Codex JSONL file-open accounting, unobserved on-demand skill protection, and contamination leak detection), `blind-pack` (deterministic `Arm X` / `Arm Y` diff anonymization with a separate unblind key, residual leak scan, and verbosity-bias telemetry), and `check-bounds` (Intention-to-Treat before Per-Protocol reporting with baseline ceiling, floor, and noise-band cut refusals). ([#5139](https://github.com/garrytan/gstack/pull/5139))
> - Added 10 deterministic static checks to `gstack-design-lint` covering HTML metadata (`duplicate-meta-tag`, `relative-og-image`, `og-canonical-mismatch`, `invalid-json-ld`), accessibility (`unlabeled-icon-button`, `positive-tabindex`, `clickable-non-interactive`, `unlabeled-form-control`), and motion performance (`static-will-change`, `continuous-blur-animation`), and tightened the design ship floor to require absolute social image URLs, matching `og:url`/`canonical` tags, and never blocking paste in text fields. ([#5127](https://github.com/garrytan/gstack/pull/5127))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [Keep unattended Codex workers off Persistent mode and warn active ses…](https://github.com/garrytan/gstack/commit/2359c0272d64f5286d106a4e3549d64f79a9cb73) | garrytan |
| 2026-12-12 | [Allow land --pin on merge: direct repos with no VERSION file (#5331)](https://github.com/garrytan/gstack/commit/1c17151f1136a4f917f1d524a81814058ca21ff6) | garrytan |
| 2026-12-12 | [Tighten review precision gate deduplication, diff scoping, and severi…](https://github.com/garrytan/gstack/commit/00f9dc6a37b33525ad20026244267e2840fa4436) | garrytan |
| 2026-12-12 | [Stop failing install checks from creating new verdict files on non-Ca…](https://github.com/garrytan/gstack/commit/ec8f2bab52d6a7708b767e4d2160c7acd2b71a8e) | garrytan |
| 2026-12-12 | [Return clear error for cookie-import-browser --domain on blank tabs (…](https://github.com/garrytan/gstack/commit/e38580f12d0304298fe92a5918bba21624eaffb6) | garrytan |
| 2026-12-12 | [v1.111.0.0 release (#5333)](https://github.com/garrytan/gstack/commit/04fe900d96099ed9b5c499d22cf945ba72ff229b) | garrytan |
| 2026-12-12 | [Fix two flaky tests in pre-push hook consent and port signal verifica…](https://github.com/garrytan/gstack/commit/aca69b8f54cc81613ada0328e1886aaa49623fdd) | garrytan |
| 2026-12-12 | [Keep separate repos from sharing state folders and load team decision…](https://github.com/garrytan/gstack/commit/ee7d7ba4f299c4c35b218a0eb689df81482c6b16) | garrytan |
| 2026-12-12 | [Fix design API key path when HOME is unset or blank (#5324)](https://github.com/garrytan/gstack/commit/39c77bb1bc5c5f22c1667db3deb8956afe719793) | garrytan |
| 2026-12-12 | [Read DOCX test archives in TypeScript without external unzip (#5325)](https://github.com/garrytan/gstack/commit/14d0f91c40a8539072e303fb5ddbc1d74e8fdde7) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
