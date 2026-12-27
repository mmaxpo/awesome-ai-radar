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
| ⭐ **Stars** | 146.0k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [76](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 349.0 MB |

## 📦 Recent releases

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · yesterday</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 3d ago</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

### [v1.114.0.0](https://github.com/garrytan/gstack/releases/tag/v1.114.0.0) — gstack v1.114.0.0
<sub>2026-12-23 · 3d ago</sub>

> **gstack 1.114.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> gstack now needs far fewer model reviews, and no review stops because of how many rounds have run.
> **Before you update**
> - **Bun:** 1.4.2 is still the oldest supported version, and `./setup` refuses anything below 1.3.3. On Bun 1.4.2 or older you'll see one harmless extra line when gstack starts. `bun upgrade` removes it.
> - **Windows:** we tested the install, the core skills starting and the security fix, but not a full Claude Code or Codex session. Please update anyway.
> …

### [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — gstack v1.113.3.0
<sub>2026-12-22 · 4d ago</sub>

> **gstack v1.113.3.0**
> **This is a partial fix.** gstack now refuses to land in several cases where a serious review finding was still open; more changes to these checks will follow.
> v1.113.2.0 was never released. Everything it contained is here.
> **After upgrading:** Anyone with a pull request already marked ready needs to run `/gstack-ship` on it again, on the machine that reviewed it.
> **Claude Opus 5.6 data retention:** Default Anthropic Opus routing now uses Claude Opus 5.6 (`anthropic/claude-opus-5-6`), which requires 30-day data retention on the Claude API. If your organization uses zero data retention and is not eligible for Opus 5.6, requests will return a 400 error; the [full changelog](https://github.com/garrytan/gstack/blob/v1.113.3.0/CHANGELOG.md) shows how to stay on Opus 5.5 (`gstack-config set agent_model anthropic/claude-opus-5-5` and `gstack-config set autoplan_shadow_model claude-opus-5-5`).
> **Known limits**
> …

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · 8d ago</sub>

> **gstack v1.113.1.0 (regression release)**
> **Regression release:** `#5613: worked in v1.99.4.0: bin/gstack-settings-hook inline bun -e argv exceeded Windows 32KB CreateProcess limit, breaking ./setup hook registration` (verified: #5613 carries the regression label and commit 5f8995cc2232 references it; v1.99.4.0 (81fb9008351d) is an earlier stable release). Every version since the previous release ships with it.
> **What's new**
> - Cross-branch review continuity: Added `lib/review-task-continuity.ts` and the `bin/gstack-review-continuity` CLI with thin wiring into `lib/branch-review-rounds.ts`, `bin/gstack-review-plan`, and `bin/gstack-review-dispatch` so verified work items retain prior review rounds, findings, costs, blockers, holds (`ship_hold` / `stop_owner_hold`), and test receipts across branch renames without duplicating review ledgers. ([#5621](https://github.com/garrytan/gstack/pull/5621))
> - A Failed Evaluation Is an Engineering Lead (ETHOS.md Principle 12): Added Principle 12 to `ETHOS.md` (including "How They Work Together") and a compact Ethos line in `agents-digest/gstack-AGENTS.md` (staying under its 2,048-byte budget with +0 bytes added to `sections/preamble.md`), framing failed evaluations as engineering leads while separating shipping readiness from goal validity, preserving original failure records, keeping fixes in scope, prohibiting check weakening or unverified shipping, and keeping explicit human decisions binding. ([#5614](https://github.com/garrytan/gstack/pull/5614))
> - Convergence review defaults & non-blocking spend audit: Remove default heuristic convergence stops ($150 cumulative cost, 24h elapsed time, legacy R4/round-count caps, automatic 1.25x/1.20x cost/latency rollback-to-fixed2 triggers, and the unused `stop_risk_escalation` branch) while preserving safety-breach rollback, explicit caller-supplied spending and elapsed-time limits (`GSTACK_OBJECTIVE_MAX_COST_USD`, `GSTACK_OBJECTIVE_MAX_ELAPSED_HOURS`, and explicit `pilot_config` ceilings), and fail-closed churn/oscillation/critical/scope-drift guards. ([#5607](https://github.com/garrytan/gstack/pull/5607))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [Look at the live site again ten minutes after going live (#5925)](https://github.com/garrytan/gstack/commit/e5d29ccd21d36e8a71e18755bb15015ebf4d8794) | garrytan |
| 2026-12-27 | [Bring /plan-devex-review and /devex-review back (#5924)](https://github.com/garrytan/gstack/commit/34db7fa2473e1a5584b733b066e6e01972c12a36) | garrytan |
| 2026-12-26 | [The push check recognizes a key split over commits, and a password in…](https://github.com/garrytan/gstack/commit/2479bc402c0965c7c783e20e2a1f306a17a7d007) | garrytan |
| 2026-12-26 | [Landing a change after many review rounds takes seconds again (#5921)](https://github.com/garrytan/gstack/commit/99206181291fdc9029b9f89998cb4878b8daaffc) | garrytan |
| 2026-12-26 | [Print the usage counts notice without a stray backslash (#5919)](https://github.com/garrytan/gstack/commit/4bd5047a3f525a3e19987ff280610b6c1d5bc7d7) | garrytan |
| 2026-12-26 | [Install the tested release from the README's Claude Code and Codex co…](https://github.com/garrytan/gstack/commit/a4adc3c2d9e482af102608e6068821b7418b1869) | garrytan |
| 2026-12-26 | [Count how gstack is used on new installs, and ask first in Europe (#5…](https://github.com/garrytan/gstack/commit/424d0b7aa29956efc55b86c0cc612a14c65adcf7) | garrytan |
| 2026-12-26 | [Keep the preferences you give /plan-tune, and correct what several sk…](https://github.com/garrytan/gstack/commit/1c36de1ee1e91239490ce14fe6f938d16dbd899f) | garrytan |
| 2026-12-26 | [Let DO_NOT_TRACK turn usage counts off, and show what gstack would se…](https://github.com/garrytan/gstack/commit/0a9cd85dd270defecb7d510a47b7c0b024500517) | garrytan |
| 2026-12-26 | [Remove /plan-devex-review and /devex-review, and clean up dead links …](https://github.com/garrytan/gstack/commit/1192686f0989d6ea2a55bdc7b47c7329ceb26116) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
