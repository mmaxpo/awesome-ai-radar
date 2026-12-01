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
| ⭐ **Stars** | 56.0k |
| 🍴 **Forks** | 6.2k |
| 🐞 **Open issues + PRs** | [31](https://github.com/bmad-code-org/BMAD-METHOD/issues) |
| 💻 **Languages** | Python 88% · HTML 7% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agile` `ai` `context-engineering` `spec-driven-development` `sdlc` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-04-13 |
| 📦 **Latest release** | [v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.1.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 60.5 MB |

## 📦 Recent releases

### [v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.1.0) — BMad Method v7.1.0
<sub>2026-11-30 · yesterday</sub>

> **✨ Features**
> * **Project-local `_bmad/` with git worktree and polyrepo workspace support.** Standardized all BMad configuration, customization, templates, and knowledge on `{project-root}/_bmad/` (removing the unused machine-wide `~/.bmad/` folder so settings never bleed across unrelated projects and every repository stays reproducible) ([#3306](https://github.com/bmad-code-org/BMAD-METHOD/pull/3306)). Instead of a hidden home directory, you now get clean, explicit sharing at every scale:
>   * **Git worktrees:** Read-only config, customization, rendering, knowledge, eval, and ticket scripts automatically follow Git's `.git` → `gitdir` → `commondir` pointer when `_bmad/` is absent locally (supporting standard checkouts, monorepo subdirectories, and bare-repo worktrees), resolve escaping relative paths (such as `../_bmad-obeya` or `../brand/DESIGN.md`) against the main checkout, and inherit your main checkout's gitignored `*.user.toml` personal settings read-only until you create a worktree-local override ([#3308](https://github.com/bmad-code-org/BMAD-METHOD/pull/3308)). Mutating setup and onboarding commands guard against accidental cross-worktree writes unless `--project-root` is passed explicitly.
>   * **Polyrepo workspaces & standalone skills:** Scattered repositories and their linked worktrees can share one workspace `_bmad/` via a common parent folder or `git config bmad.workspace <path>`, stacking outer workspace team and personal layers beneath repository layers (up to 7 central layers) while anchoring `{project-root}` and relative paths to the declaring root ([#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). Set `core.standalone = true` or pass `--no-workspace` to isolate a repository, and run standalone skills cleanly without any `_bmad/` folder when central workspace state is optional.
> * **Cross-skill rules (`rules.toml` / `rules.user.toml`), unified `bmad-customize`, and `--check` validation.** Teams and individuals can apply shared `[agent]` and `[workflow]` overrides across matching skills via globbed `[[rules]]` entries in `_bmad/custom/rules.toml` (committed) and `_bmad/custom/rules.user.toml` (gitignored), skipping keys absent or type-mismatched on a matched skill gracefully with warnings ([#3311](https://github.com/bmad-code-org/BMAD-METHOD/pull/3311), landed in [#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). `bmad-customize` now covers all four customization surfaces—per-skill overrides, cross-skill rules, central/module `_bmad/custom/config*.toml` overrides (leaving setup-owned `_bmad/config.toml` untouched), and facilitation templates—backed by `resolve_config.py --check`, `resolve_customization.py --check`, and sandboxed trigger + behavioral evals.
> * **Module `[bmod.config_defaults]` and compact setup summaries.** Modules can declare silent non-prompted defaults under `[bmod.config_defaults]` in `bmod.toml`—seeded into `_bmad/config.toml` by `bmad setup` without prompting or overwriting existing keys, and also inherited dynamically at runtime as the lowest fallback layer when absent from `_bmad/config.toml` ([#3314](https://github.com/bmad-code-org/BMAD-METHOD/pull/3314), [#3313](https://github.com/bmad-code-org/BMAD-METHOD/pull/3313)). `bmad setup` also presents pending module questions and detected environment defaults in one scannable summary.
> …

### [v7.0.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.1) — BMad Method v7.0.1
<sub>2026-11-30 · yesterday</sub>

> **🐛 Fixes**
> * **Spec-folder folding.** Count `Requirements` lines (and preserve `CAP-` source references) without a list marker when folding pre-release spec folders during migration ([#3305](https://github.com/bmad-code-org/BMAD-METHOD/pull/3305)).
> **📚 Documentation**
> * **README & docs visual system.** Refresh the v7 README banner and delivery-loop overview diagram (including the docs-site SVG) onto the shared visual system ([#3302](https://github.com/bmad-code-org/BMAD-METHOD/pull/3302)).
> * **Install & module docs.** Prioritize `npx bmad-method` and whole-module `npx skills add` commands ahead of collapsible native plugin marketplace examples (`Claude Code`, `OpenAI Codex`, `GitHub Copilot CLI`, `Qwen Code`, `Cursor`, `Antigravity`), mark Game Dev Studio (GDS) as v7 coming soon, and de-emphasize `#dev` tracking in favor of frequent `main` releases ([#3307](https://github.com/bmad-code-org/BMAD-METHOD/pull/3307)).
> **Full Changelog**: https://github.com/bmad-code-org/BMAD-METHOD/compare/v7.0.0...v7.0.1

### [v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0) — BMad Method v7.0.0
<sub>2026-11-29 · 2d ago</sub>

> BMad v7 is a ground-up rebuild on the open Agent Skills format. The legacy v6.12 line remains maintained for bug fixes on the `V6.12` branch (`npx bmad-method@6 install`).
> **BMad installs as skills, with a rebuilt `npx bmad-method` installer.** The repository is the installation. Run `npx bmad-method` (Node.js 22+, maintained in [bmad-installer](https://github.com/bmad-code-org/bmad-installer)) — a thin wrapper over the Skills CLI that picks modules and coding tools once, supports `update`, `status`, and headless CI installs, and guards v6 projects before upgrading — or install modules directly with `npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'` and `npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'` (append `#dev` to track the `dev` branch between releases), or from the Claude Code and Codex marketplaces at `bmad-code-org/bmad-plugins`. [uv](https://docs.astral.sh/uv/) (Python 3.11+) is required for `bmad setup` and helper scripts.
> **One front door: the BMad Agent (`bmad`) and module records (`bmod`).** `bmad` replaces `bmad-help` as your Chief of Staff: it runs `bmad setup` to create and refresh `_bmad/`, checks updates with cached startup checks, offers an interactive first-run v7 tour, browses the official module catalog, removes modules safely after a dry-run preview, runs migrations, manages the active initiative, and serves modular help (`routing.toml` + `[skill.help]`) that specialist agents can query directly. Each module ships a `bmod.toml` record (`bmod-<code>` or a single-skill module) carrying its version, skills, config questions, roster, routing, retired skills, migrations, and optional `[bmod]` scripts. A v6.12 project upgrades with `bmad setup` and `bmad migrate method`.
> **Work scales across four altitudes in a fractal ticket tree, run by Sofia and built by Amelia.** Programs, initiatives, epics, and stories are markdown tickets — each the spec at its level — with `tickets.toml` breakdowns, program rollup, closed-loop OKRs, UX/architecture contract linking, and a git-backed store or external tracker (GitHub Issues, Jira, Linear, Notion, Trello, or Shortcut). Sofia (`bmad-agent-po`) replaces `bmad-spec`, `bmad-sprint-planning`, `bmad-create-epics-and-stories`, and `bmad-correct-course`. Amelia (`bmad-agent-dev`) is rebuilt as a rendered developer agent coordinating `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-qa-generate-e2e-tests`, and `bmad-retrospective`. Builds pick `oneshot` or `full` after planning, load relevant UX and architecture contracts, run configurable review depth (`quick` by default), and stop at `built`; only a person or an orchestrator marks a ticket `done`.
> **Every planning, UX, and architecture document flows through `bmad-facilitate`.** Mary (`bmad-agent-analyst`), John (`bmad-agent-pm`), Sally (`bmad-agent-ux-designer`), and Winston (`bmad-agent-architect`) coach their domain templates through one module-agnostic facilitation engine (freeform by default, plus step-by-step and fast modes, bespoke HTML views, assumption tags, and team template extensions via `bmad-customize`). Standalone `bmad-prd`, `bmad-product-brief`, `bmad-prfaq`, `bmad-ux`, and `bmad-architecture` are removed.
> **Three new official modules ship in this repository.** **Toolsmith** (`skills/toolsmith/`, Smithy `bmad-toolsmith` + `bmad-eval`) replaces BMad Builder for authoring, converting, optimizing, reviewing, packaging, migrating, and evaluating skills, memory agents, and modules. **Founder** (`skills/founder/`, Nadia `bmad-founder-agent-advisor`) coaches 17 business documents, computes runway and cap-table math in Python, and hosts an investor Pitch Room in one business record. **Creative** (`skills/creative/`, Clio `bmad-creative-agent-director`) replaces the Creative Intelligence Suite (CIS) for voice-grounded talks, essays, scripts, stories, characters, worlds, visual decks, creative problem solving, and studio rooms.
> …

### [v6.12.4](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v6.12.4)
<sub>2026-10-14 · 1mo ago</sub>

> **🐛 Fixes**
> * A module pinned in the registry (TEA, at v1.27.2) no longer shows the channel picker, since stable or next would pick a version this installer cannot install. The installer prints the pin and the v7 install command instead. `--pin CODE=TAG` still overrides it.

### [v6.12.3](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v6.12.3)
<sub>2026-10-14 · 1mo ago</sub>

> **🐛 Fixes**
> * Choosing a channel for a module with a registry pin now takes effect. The TEA pin (v1.27.2) used to win over the picker with no message.
> * The channel picker offers stable and pin. `next` is gone from the install picker and the channel review, and `--next=CODE` stays for headless use.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [chore(release): v7.1.0](https://github.com/bmad-code-org/BMAD-METHOD/commit/6f79ae327c59d65be3ee502c0fd0fd625caa7978) | bmadcode |
| 2026-11-30 | [docs(changelog): add v7.1.0 release notes (#3317)](https://github.com/bmad-code-org/BMAD-METHOD/commit/668d0ed05e467d168b377c1b9f92f1353ff2023e) | bmadcode |
| 2026-11-30 | [feat(bmad): add polyrepo workspace linking, root stacking, and no-_bm…](https://github.com/bmad-code-org/BMAD-METHOD/commit/41ee8dc1b0a53d1086460bf45f508a4815c6fbde) | bmadcode |
| 2026-11-30 | [feat(bmad): resolve _bmad root, relative paths, and user config acros…](https://github.com/bmad-code-org/BMAD-METHOD/commit/9bf452168df8b1c2787d5c4c4186c6c7b96603f3) | bmadcode |
| 2026-11-30 | [refactor(bmad)!: remove ~/.bmad/ surfaces and standardize on project-…](https://github.com/bmad-code-org/BMAD-METHOD/commit/2feb30c297443b6ee5ac62dc798e263c800df364) | bmadcode |
| 2026-11-30 | [fix(bmad): exit non-zero when --mark-star-prompted does not persist (…](https://github.com/bmad-code-org/BMAD-METHOD/commit/b15238c097a10fac1ee5528c26e0fdcaca9e99cb) | bmadcode |
| 2026-11-30 | [feat(bmad): add one-time post-setup star ask and training/consulting …](https://github.com/bmad-code-org/BMAD-METHOD/commit/2a33f2707c27434da2e60c179c7c648fee1255ba) | bmadcode |
| 2026-11-30 | [feat(bmad): add bmod.config_defaults and compact setup summary (#3314)](https://github.com/bmad-code-org/BMAD-METHOD/commit/ecd5b314aea9a240c81c21da08b28d57586177bb) | bmadcode |
| 2026-11-30 | [docs(bmad-agent-po): reword the rule for done or dropped tickets (#3312)](https://github.com/bmad-code-org/BMAD-METHOD/commit/a710fe57823f0f2c9bc13b68e54f1251f0a094d8) | alexeyv |
| 2026-11-30 | [chore: bump placeholder version to 7.0.2-next (#3310)](https://github.com/bmad-code-org/BMAD-METHOD/commit/a137e6f353bb943006c2a2e8dc04e7acf7dc696d) | bmadcode |

[See all commits ↗](https://github.com/bmad-code-org/BMAD-METHOD/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
```
