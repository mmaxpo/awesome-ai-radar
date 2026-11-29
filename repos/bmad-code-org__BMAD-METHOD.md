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
| ⭐ **Stars** | 55.9k |
| 🍴 **Forks** | 6.2k |
| 🐞 **Open issues + PRs** | [13](https://github.com/bmad-code-org/BMAD-METHOD/issues) |
| 💻 **Languages** | Python 87% · HTML 7% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agile` `ai` `context-engineering` `spec-driven-development` `sdlc` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-04-13 |
| 📦 **Latest release** | [v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 58.4 MB |

## 📦 Recent releases

### [v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0) — BMad Method v7.0.0
<sub>2026-11-29 · today</sub>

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

### [v6.12.2](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v6.12.2)
<sub>2026-10-11 · 1mo ago</sub>

> **🐛 Fixes**
> * `install --yes` without `--directory` installs into the current directory instead of stopping at a prompt (#3064).
> * Helper scripts write UTF-8 on Windows (#3050).
> * CIS and TEA install at their last v6 releases (v0.3.2 and v1.27.2); newer releases target v7.
> * The installer notes that v7 is available for preview.

### [v6.12.1](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v6.12.1)
<sub>2026-10-04 · 1mo ago</sub>

> **Every skill now reads the same merged config**, so overrides in `_bmad/custom/config.toml` and `config.user.toml` apply everywhere (#3019).
> **🐛 Fixes**
> * 23 bmm skills, including the v6 shims, load config through `resolve_config.py` instead of reading `_bmad/bmm/config.yaml` directly (#3019).
> * `config.toml` now carries the defaults for user-scope keys, so `bmad-build` and `bmad-build-auto` render on a fresh clone without `config.user.toml`. Re-run the installer to pick this up (#3016).
> * `bmad-create-epics-and-stories` writes `status: draft` and keeps it when final validation fails, listing the open checks. `status: final` is set only when every check passes (#3020).
> * Party mode's create-party collision check now sees aliases and custom-only member codes, via `resolve_party.py --list-codes` (#3015).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [chore(release): v7.0.0](https://github.com/bmad-code-org/BMAD-METHOD/commit/43f13e1fb9ac9b7207dcb3d4472b7df36e1c69d9) | bmadcode |
| 2026-11-29 | [chore(release): prepare v7.0.0 changelog, version floors, docs, and r…](https://github.com/bmad-code-org/BMAD-METHOD/commit/a3a2a22eb37d1bf3762f40daba73f0f3eb733280) | bmadcode |
| 2026-11-29 | [feat(bmad): add knowledge_sources and artifact_destinations core conf…](https://github.com/bmad-code-org/BMAD-METHOD/commit/619667a2d97e9b2837d43db9de3326cc8e20bd97) | bmadcode |
| 2026-11-29 | [feat(method): add UX-first help routing, self-QA checks, 3-tier token…](https://github.com/bmad-code-org/BMAD-METHOD/commit/6b253f1d170158f6f56f5ab5bef062b36b81237d) | bmadcode |
| 2026-11-29 | [feat(bmad): add user model tiers, capabilities, and tooling configura…](https://github.com/bmad-code-org/BMAD-METHOD/commit/f8826e62341ed4109f4573c1e31d593f62883c7e) | bmadcode |
| 2026-11-29 | [test(method): add baseline single-turn and trigger evals for Sally (#…](https://github.com/bmad-code-org/BMAD-METHOD/commit/4ff150609b75bbc901a755dbf8561cca277f3517) | bmadcode |
| 2026-11-28 | [feat(core-tools,method,toolsmith): modular help contract, direct agen…](https://github.com/bmad-code-org/BMAD-METHOD/commit/e775ee90c145ea8a995cecd49aa57dbc40efc190) | bmadcode |
| 2026-11-28 | [feat: eval runs in <skill>/.eval-results, repo topology setup questio…](https://github.com/bmad-code-org/BMAD-METHOD/commit/556b13f411690764117adf927f8c631f8a005130) | bmadcode |
| 2026-11-28 | [feat(bmad): startup check, first-run v7 tour, module catalog, and saf…](https://github.com/bmad-code-org/BMAD-METHOD/commit/7daf1aab91fde640f46375e2596bebb0fcdc5d7f) | bmadcode |
| 2026-11-28 | [docs(readme,site,skills): align v7 README, docs, overview diagram, an…](https://github.com/bmad-code-org/BMAD-METHOD/commit/a840d63e7c577c052ff694ea172eadfb30754adb) | bmadcode |

[See all commits ↗](https://github.com/bmad-code-org/BMAD-METHOD/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bmad-code-org/BMAD-METHOD.git
```
