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
| ⭐ **Stars** | 145.9k |
| 🍴 **Forks** | 21.5k |
| 🐞 **Open issues + PRs** | [79](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 349.8 MB |

## 📦 Recent releases

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · today</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 2d ago</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

### [v1.114.0.0](https://github.com/garrytan/gstack/releases/tag/v1.114.0.0) — gstack v1.114.0.0
<sub>2026-12-23 · 2d ago</sub>

> **gstack 1.114.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> gstack now needs far fewer model reviews, and no review stops because of how many rounds have run.
> **Before you update**
> - **Bun:** 1.4.2 is still the oldest supported version, and `./setup` refuses anything below 1.3.3. On Bun 1.4.2 or older you'll see one harmless extra line when gstack starts. `bun upgrade` removes it.
> - **Windows:** we tested the install, the core skills starting and the security fix, but not a full Claude Code or Codex session. Please update anyway.
> …

### [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — gstack v1.113.3.0
<sub>2026-12-22 · 3d ago</sub>

> **gstack v1.113.3.0**
> **This is a partial fix.** gstack now refuses to land in several cases where a serious review finding was still open; more changes to these checks will follow.
> v1.113.2.0 was never released. Everything it contained is here.
> **After upgrading:** Anyone with a pull request already marked ready needs to run `/gstack-ship` on it again, on the machine that reviewed it.
> **Claude Opus 5.6 data retention:** Default Anthropic Opus routing now uses Claude Opus 5.6 (`anthropic/claude-opus-5-6`), which requires 30-day data retention on the Claude API. If your organization uses zero data retention and is not eligible for Opus 5.6, requests will return a 400 error; the [full changelog](https://github.com/garrytan/gstack/blob/v1.113.3.0/CHANGELOG.md) shows how to stay on Opus 5.5 (`gstack-config set agent_model anthropic/claude-opus-5-5` and `gstack-config set autoplan_shadow_model claude-opus-5-5`).
> **Known limits**
> …

### [v1.113.1.0](https://github.com/garrytan/gstack/releases/tag/v1.113.1.0) — gstack v1.113.1.0
<sub>2026-12-18 · 7d ago</sub>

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
| 2026-12-26 | [Make gstack-team-init --help change nothing (#5895)](https://github.com/garrytan/gstack/commit/3f95fc538dbb572fb262ff79c76ce2d4a8afc40d) | garrytan |
| 2026-12-26 | [Cut /design-html to one short page (#5856)](https://github.com/garrytan/gstack/commit/9de764319f264ebe90b9933de66a3e8966e00e59) | garrytan |
| 2026-12-26 | [Build the offline diagram page with es-toolkit 1.54.0 (#5893)](https://github.com/garrytan/gstack/commit/afe4a152d03db8f8705c092d1eb7b9d302d58701) | garrytan |
| 2026-12-26 | [Say in gstack-doctor when a Mac is locked or asleep (#5896)](https://github.com/garrytan/gstack/commit/3c973aef2055abb9e350e71cae02f93d177fd667) | garrytan |
| 2026-12-26 | [Let a clone of only the stable branch upgrade itself (#5892)](https://github.com/garrytan/gstack/commit/b90e3aa9c523e8aef60310c1f966c16bf9194847) | garrytan |
| 2026-12-26 | [The side panel shows you page text before it goes to Claude (#5891)](https://github.com/garrytan/gstack/commit/bbac75df8ca20f8bb4500d7c1814aeb13d4609a9) | garrytan |
| 2026-12-26 | [README: add the test of the cheaper /review, and describe the side pa…](https://github.com/garrytan/gstack/commit/312177ea16933bbbcf845609bf0e0990e2e5f53a) | garrytan |
| 2026-12-26 | [Shorter instruction files, here and in the projects gstack writes to …](https://github.com/garrytan/gstack/commit/9cf4c85066ace406a932e370042b5ed6d2719af0) | garrytan |
| 2026-12-26 | [Track windows a page opens as tabs in headless mode (#5848) (#5888)](https://github.com/garrytan/gstack/commit/759ed4243758be37786b2d61ba9630a17188f624) | garrytan |
| 2026-12-26 | [Fix two /review faults: a command that always failed, and findings dr…](https://github.com/garrytan/gstack/commit/48ef935e74ee9679feb4396aa1676bb3985bb063) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
