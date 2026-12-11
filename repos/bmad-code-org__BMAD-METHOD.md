# bmad-code-org/BMAD-METHOD

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/bmad-code-org/BMAD-METHOD)

> Breakthrough Method for Agile Ai Driven Development

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Agile method + agent roles for AI-driven development |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 56.5k |
| 🍴 **Forks** | 6.3k |
| 🐞 **Open issues + PRs** | [28](https://github.com/bmad-code-org/BMAD-METHOD/issues) |
| 💻 **Languages** | Python 89% · HTML 6% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agile` `ai` `context-engineering` `spec-driven-development` `sdlc` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-04-13 |
| 📦 **Latest release** | [v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 61.1 MB |

## 📦 Recent releases

### [v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1) — BMad Method v7.2.1
<sub>2026-12-07 · 4d ago</sub>

> **BMad v7.2.1 fixes custom knowledge source resolution, makes `_bmad/` updates safe alongside active sessions, closes v6 spec-folding data-loss cases, and smooths ticket-tree and plugin-marketplace ergonomics.**
> **🐛 Fixes**
> * **Project knowledge sources (`[core.knowledge_sources.<id>]`).** `knowledge.py` now resolves project external sources through `config_utils.resolve_knowledge_sources` across workspace and repository layers (instead of the unsupported `[[knowledge.sources]]` table), respects `core.tooling.ignore`, collapses multi-line guidance in `--digest`, and updates the matching reference doc and eval fixture ([#3406](https://github.com/bmad-code-org/BMAD-METHOD/pull/3406)).
> * **In-place `_bmad/` setup updates.** `setup.py` now updates only setup-owned script trees and config files inside an existing `_bmad/` folder instead of swapping the entire directory, preserving concurrent writes in `_bmad/memory/`, `_bmad/render/`, and state files, writing config files atomically, and keeping `--module-answers` retries idempotent after partial failures ([#3410](https://github.com/bmad-code-org/BMAD-METHOD/pull/3410)).
> * **Safer v6 spec-folder folding.** `migrate_v6.py --fold-specs` now refuses folds when a companion file matches the target ticket name (case-insensitively on macOS/Windows), keeps non-`R` requirements prose and `R<n>` lines citing companions or other epics' specs while dropping only resolved pointers to the folded spec, and handles case-variant `.memlog.md` files safely ([#3408](https://github.com/bmad-code-org/BMAD-METHOD/pull/3408)).
> * **Automatic sole-container fallback in `tickets.py`.** When `core.active_initiative` is unset and `{output_folder}` holds exactly one top-level `program-*`, `initiative-*`, or `epic-*` container, `tickets.py` now selects it automatically instead of erroring ([#3403](https://github.com/bmad-code-org/BMAD-METHOD/pull/3403)).
> …

### [v7.2.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.0) — BMad Method v7.2.0
<sub>2026-12-04 · 7d ago</sub>

> **BMad v7.2 locks technical specifications to delivery with deterministic traceability, removes early-flow friction, and hardens cross-platform and Windows reliability.** Technical specs and tickets adopt EARS patterns and pragmatic ASD-STE100 clarity while narrative documents keep a natural human voice, backed by `spec_lint.py` and `tickets.py trace`. Everyday setup, loose exploration, and HTML facilitation are lighter and more creative, and a comprehensive file-I/O and path-safety pass closes Windows and worktree edge cases—all fully backward-compatible with v7.0/v7.1 projects.
> **✨ Features**
> * **End-to-end EARS & pragmatic ASD-STE100 specification model with deterministic linting and tracing.** Technical specifications and delivery workflows now share one unambiguous requirement format and verbatim ID thread from PRD through retrospective ([#3342](https://github.com/bmad-code-org/BMAD-METHOD/pull/3342), [#3380](https://github.com/bmad-code-org/BMAD-METHOD/pull/3380), [#3381](https://github.com/bmad-code-org/BMAD-METHOD/pull/3381), [#3382](https://github.com/bmad-code-org/BMAD-METHOD/pull/3382)):
>   * **Standards, Capabilities Matrix, and altitude-split PO templates:** `guidance-method.md` and technical templates (`prd-program`, `prd`, `prd-epic`, `srs`, `ux-epic`, `arch-epic`, `decision-record`) adopt EARS requirement patterns (`E0X-REQ-xx` / `REQ-NN`) and pragmatic ASD-STE100 clarity rules, while persuasive and narrative templates (`brief`, `prfaq`, `pitch`, `narrative`, `brand-identity`) explicitly keep a natural human voice. Initiative PRDs gain a **Capabilities Matrix** (`CAP-N`) mapping durable capabilities to shippable epics and OKRs. Sofia (`bmad-agent-po`) splits ticket authoring into dedicated `initiative`, `epic`, `story`, `bug`, and `spike` templates (preserving legacy single `ticket_template` overrides when set) and carries verbatim `INIT`, `CAP`, `E0X-REQ`, `INV`, and `OKR` IDs instead of minting `R<n>` wrappers.
>   * **Advisory `spec_lint.py`, `tickets.py trace`, and `bmad-review` STE100 calibration:** `bmod-method` adds `spec_lint.py` (advisory checks for EARS clauses, passive `shall`, vague qualifiers, and sentence bounds) and `tickets.py trace` (deterministic coverage audit across declared requirements, invariants, OKRs, story `context:` paths, and build plans across epics, initiatives, programs, and `backlog/`). `bmad-review` gains `ASD-STE100` style-guide calibration without altering default prose reviews.
>   * **Downstream delivery traceability & STE100 ADRs:** `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-qa-generate-e2e-tests`, and `bmad-retrospective` carry verbatim `REQ`/`CAP`/`INV`/`OKR` IDs and `context:` paths through plans, I/O matrices, verification-gap checks, and epic acceptance verdicts (`tickets.py find` now surfaces `okrs`, `invariants`, and `context`), and `bmad-deep-recon` writes approved ADRs in concise STE100-aligned prose. Legacy v7.0/v7.1 `FR`/`R<n>` IDs and Given/When/Then stories remain fully supported.
> …

### [v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.1.0) — BMad Method v7.1.0
<sub>2026-11-30 · 11d ago</sub>

> **✨ Features**
> * **Project-local `_bmad/` with git worktree and polyrepo workspace support.** Standardized all BMad configuration, customization, templates, and knowledge on `{project-root}/_bmad/` (removing the unused machine-wide `~/.bmad/` folder so settings never bleed across unrelated projects and every repository stays reproducible) ([#3306](https://github.com/bmad-code-org/BMAD-METHOD/pull/3306)). Instead of a hidden home directory, you now get clean, explicit sharing at every scale:
>   * **Git worktrees:** Read-only config, customization, rendering, knowledge, eval, and ticket scripts automatically follow Git's `.git` → `gitdir` → `commondir` pointer when `_bmad/` is absent locally (supporting standard checkouts, monorepo subdirectories, and bare-repo worktrees), resolve escaping relative paths (such as `../_bmad-obeya` or `../brand/DESIGN.md`) against the main checkout, and inherit your main checkout's gitignored `*.user.toml` personal settings read-only until you create a worktree-local override ([#3308](https://github.com/bmad-code-org/BMAD-METHOD/pull/3308)). Mutating setup and onboarding commands guard against accidental cross-worktree writes unless `--project-root` is passed explicitly.
>   * **Polyrepo workspaces & standalone skills:** Scattered repositories and their linked worktrees can share one workspace `_bmad/` via a common parent folder or `git config bmad.workspace <path>`, stacking outer workspace team and personal layers beneath repository layers (up to 7 central layers) while anchoring `{project-root}` and relative paths to the declaring root ([#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). Set `core.standalone = true` or pass `--no-workspace` to isolate a repository, and run standalone skills cleanly without any `_bmad/` folder when central workspace state is optional.
> * **Cross-skill rules (`rules.toml` / `rules.user.toml`), unified `bmad-customize`, and `--check` validation.** Teams and individuals can apply shared `[agent]` and `[workflow]` overrides across matching skills via globbed `[[rules]]` entries in `_bmad/custom/rules.toml` (committed) and `_bmad/custom/rules.user.toml` (gitignored), skipping keys absent or type-mismatched on a matched skill gracefully with warnings ([#3311](https://github.com/bmad-code-org/BMAD-METHOD/pull/3311), landed in [#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). `bmad-customize` now covers all four customization surfaces—per-skill overrides, cross-skill rules, central/module `_bmad/custom/config*.toml` overrides (leaving setup-owned `_bmad/config.toml` untouched), and facilitation templates—backed by `resolve_config.py --check`, `resolve_customization.py --check`, and sandboxed trigger + behavioral evals.
> * **Module `[bmod.config_defaults]` and compact setup summaries.** Modules can declare silent non-prompted defaults under `[bmod.config_defaults]` in `bmod.toml`—seeded into `_bmad/config.toml` by `bmad setup` without prompting or overwriting existing keys, and also inherited dynamically at runtime as the lowest fallback layer when absent from `_bmad/config.toml` ([#3314](https://github.com/bmad-code-org/BMAD-METHOD/pull/3314), [#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). `bmad setup` also presents pending module questions and detected environment defaults in one scannable summary.
> …

### [v7.0.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.1) — BMad Method v7.0.1
<sub>2026-11-30 · 11d ago</sub>

> **🐛 Fixes**
> * **Spec-folder folding.** Count `Requirements` lines (and preserve `CAP-` source references) without a list marker when folding pre-release spec folders during migration ([#3305](https://github.com/bmad-code-org/BMAD-METHOD/pull/3305)).
> **📚 Documentation**
> * **README & docs visual system.** Refresh the v7 README banner and delivery-loop overview diagram (including the docs-site SVG) onto the shared visual system ([#3302](https://github.com/bmad-code-org/BMAD-METHOD/pull/3302)).
> * **Install & module docs.** Prioritize `npx bmad-method` and whole-module `npx skills add` commands ahead of collapsible native plugin marketplace examples (`Claude Code`, `OpenAI Codex`, `GitHub Copilot CLI`, `Qwen Code`, `Cursor`, `Antigravity`), mark Game Dev Studio (GDS) as v7 coming soon, and de-emphasize `#dev` tracking in favor of frequent `main` releases ([#3307](https://github.com/bmad-code-org/BMAD-METHOD/pull/3307)).
> **Full Changelog**: https://github.com/bmad-code-org/BMAD-METHOD/compare/v7.0.0...v7.0.1

### [v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0) — BMad Method v7.0.0
<sub>2026-11-29 · 12d ago</sub>

> BMad v7 is a ground-up rebuild on the open Agent Skills format. The legacy v6.12 line remains maintained for bug fixes on the `V6.12` branch (`npx bmad-method@6 install`).
> **BMad installs as skills, with a rebuilt `npx bmad-method` installer.** The repository is the installation. Run `npx bmad-method` (Node.js 22+, maintained in [bmad-installer](https://github.com/bmad-code-org/bmad-installer)) — a thin wrapper over the Skills CLI that picks modules and coding tools once, supports `update`, `status`, and headless CI installs, and guards v6 projects before upgrading — or install modules directly with `npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'` and `npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'` (append `#dev` to track the `dev` branch between releases), or from the Claude Code and Codex marketplaces at `bmad-code-org/bmad-plugins`. [uv](https://docs.astral.sh/uv/) (Python 3.11+) is required for `bmad setup` and helper scripts.
> **One front door: the BMad Agent (`bmad`) and module records (`bmod`).** `bmad` replaces `bmad-help` as your Chief of Staff: it runs `bmad setup` to create and refresh `_bmad/`, checks updates with cached startup checks, offers an interactive first-run v7 tour, browses the official module catalog, removes modules safely after a dry-run preview, runs migrations, manages the active initiative, and serves modular help (`routing.toml` + `[skill.help]`) that specialist agents can query directly. Each module ships a `bmod.toml` record (`bmod-<code>` or a single-skill module) carrying its version, skills, config questions, roster, routing, retired skills, migrations, and optional `[bmod]` scripts. A v6.12 project upgrades with `bmad setup` and `bmad migrate method`.
> **Work scales across four altitudes in a fractal ticket tree, run by Sofia and built by Amelia.** Programs, initiatives, epics, and stories are markdown tickets — each the spec at its level — with `tickets.toml` breakdowns, program rollup, closed-loop OKRs, UX/architecture contract linking, and a git-backed store or external tracker (GitHub Issues, Jira, Linear, Notion, Trello, or Shortcut). Sofia (`bmad-agent-po`) replaces `bmad-spec`, `bmad-sprint-planning`, `bmad-create-epics-and-stories`, and `bmad-correct-course`. Amelia (`bmad-agent-dev`) is rebuilt as a rendered developer agent coordinating `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-qa-generate-e2e-tests`, and `bmad-retrospective`. Builds pick `oneshot` or `full` after planning, load relevant UX and architecture contracts, run configurable review depth (`quick` by default), and stop at `built`; only a person or an orchestrator marks a ticket `done`.
> **Every planning, UX, and architecture document flows through `bmad-facilitate`.** Mary (`bmad-agent-analyst`), John (`bmad-agent-pm`), Sally (`bmad-agent-ux-designer`), and Winston (`bmad-agent-architect`) coach their domain templates through one module-agnostic facilitation engine (freeform by default, plus step-by-step and fast modes, bespoke HTML views, assumption tags, and team template extensions via `bmad-customize`). Standalone `bmad-prd`, `bmad-product-brief`, `bmad-prfaq`, `bmad-ux`, and `bmad-architecture` are removed.
> **Three new official modules ship in this repository.** **Toolsmith** (`skills/toolsmith/`, Smithy `bmad-toolsmith` + `bmad-eval`) replaces BMad Builder for authoring, converting, optimizing, reviewing, packaging, migrating, and evaluating skills, memory agents, and modules. **Founder** (`skills/founder/`, Nadia `bmad-founder-agent-advisor`) coaches 17 business documents, computes runway and cap-table math in Python, and hosts an investor Pitch Room in one business record. **Creative** (`skills/creative/`, Clio `bmad-creative-agent-director`) replaces the Creative Intelligence Suite (CIS) for voice-grounded talks, essays, scripts, stories, characters, worlds, visual decks, creative problem solving, and studio rooms.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [chore(release): v7.2.1](https://github.com/bmad-code-org/BMAD-METHOD/commit/5b9138e610fb5f9d16e302b4be3f5f031f440864) | bmadcode |
| 2026-12-07 | [feat(github): format Discord release notifications as clean Markdown …](https://github.com/bmad-code-org/BMAD-METHOD/commit/6433bc2c4afde3c7208313bafd8c43427b036c27) | bmadcode |
| 2026-12-07 | [docs(changelog): add v7.2.1 release notes (#3414)](https://github.com/bmad-code-org/BMAD-METHOD/commit/9ed017cfbb12989822125bbbb75392eda545b276) | bmadcode |
| 2026-12-07 | [fix(migrate): stop fold-specs from overwriting tickets and dropping r…](https://github.com/bmad-code-org/BMAD-METHOD/commit/fa1105249b5ee7c378bc6ec8ca296c33455014b5) | SamuelPSantiago |
| 2026-12-07 | [fix(setup): update only setup-owned files in _bmad instead of swappin…](https://github.com/bmad-code-org/BMAD-METHOD/commit/395e72b283da18a0d1e8ecce3c333005eca562b6) | SamuelPSantiago |
| 2026-12-07 | [fix(knowledge): read project knowledge sources from core.knowledge_so…](https://github.com/bmad-code-org/BMAD-METHOD/commit/cfff1cb428300b1829a9cf8974162fc520e9331a) | SamuelPSantiago |
| 2026-12-06 | [feat(github): standardize issue forms, auto-labeling, Discord routing…](https://github.com/bmad-code-org/BMAD-METHOD/commit/dc65c1a098b3cded0ceffb488a568e0b7f95defc) | bmadcode |
| 2026-12-05 | [fix(hooks): keep stop gate fast, prevent timeout thrash, and check do…](https://github.com/bmad-code-org/BMAD-METHOD/commit/5d749398de717af3523106996b64502c953e6006) | bmadcode |
| 2026-12-05 | [fix(tickets): fall back to sole top-level container when active_initi…](https://github.com/bmad-code-org/BMAD-METHOD/commit/c5f21c265cec1e027b51915210f5a4c1ca78ee49) | bmadcode |
| 2026-12-05 | [refactor(tools): replace custom parsers and helpers with stdlib and v…](https://github.com/bmad-code-org/BMAD-METHOD/commit/5dfacf21772fa05a43cc45f2d41c7d8508bf3d53) | bmadcode |

[See all commits ↗](https://github.com/bmad-code-org/BMAD-METHOD/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
```
