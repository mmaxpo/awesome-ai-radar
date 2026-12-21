# addyosmani/agent-skills

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/addyosmani/agent-skills)

> Production-grade engineering skills for AI coding agents.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Production-grade engineering skills for AI coding agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 126.0k |
| 🍴 **Forks** | 13.1k |
| 🐞 **Open issues + PRs** | [121](https://github.com/addyosmani/agent-skills/issues) |
| 💻 **Languages** | JavaScript 77% · Shell 21% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `antigravity` `claude-code` `cursor` `skills` `codex` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2026-02-15 |
| 📦 **Latest release** | [0.6.20](https://github.com/addyosmani/agent-skills/releases/tag/0.6.20) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1.8 MB |
| 🌐 **Website** | https://skills.addy.ie |

## 📦 Recent releases

### [0.6.20](https://github.com/addyosmani/agent-skills/releases/tag/0.6.20) — Agent Skills 0.6.20
<sub>2026-12-19 · yesterday</sub>

> Agent Skills 0.6.20 fixes code examples and constraint gates that did not work as written, points `/webperf` at a trace instead of an audit that leaves out performance, and keeps behavioral evals from reading the contributor's own Claude Code setup.
> **Skills**
> - **Constraint gates that work as installed** (#872, @ayobamiseun). `size-limit` needs a preset to run at all, and `dependency-cruiser` needs a config whose `no-circular` rule is an error, or a circular import exits 0.
> - **Access control example updates only allowed fields** (#865, @abhisheksharma2411). Passing `req.body` through let any owner move a task into another account.
> - **Rate limiter keys on the client behind a proxy** (#851, @abhisheksharma2411), with why `trust proxy` should be a hop count and not `true`.
> - **Safe-delete example resolves its allowed roots** (#866, @abhisheksharma2411), so it no longer refuses every path under macOS `/tmp` and `/var`.
> …

### [0.6.19](https://github.com/addyosmani/agent-skills/releases/tag/0.6.19) — Agent Skills 0.6.19
<sub>2026-12-03 · 18d ago</sub>

> Agent Skills 0.6.19 makes the performance skill fire on pasted slow code, fixes a drift check that called stale docs current in shallow clones, keeps two skills from being blocked by skill scanners, and closes an SSRF hole in the docs-cache hook.
> **Skills**
> - **performance-optimization fires on pasted code** (#823, @ayobamiseun, reviewed by @nucliweb, part of #620). Asking how to make a pasted slow function fast now loads the skill: 12 of 12 runs against 0 before, with nine adjacent prompts still quiet and a graded case showing a measured fix.
> - **The documentation drift check says "can't tell" in shallow clones** (#821, @stella-h-choi, #817 by @leninworld). In a `--depth 1` checkout, which is the CI default, it used to report every doc as current.
> - **Injection examples are described, not quoted** (#820, @stella-h-choi, #819 by @Hemir95). Pattern-based skill scanners flagged source-driven-development and browser-testing-with-devtools as dangerous because they quoted the attacks they warn about.
> - **Agent-first CLI criteria** (#558, @kaluli123123): when a skill recommends a CLI, prefer one with machine-readable output, non-interactive use and descriptive errors.
> …

### [0.6.18](https://github.com/addyosmani/agent-skills/releases/tag/0.6.18) — Agent Skills 0.6.18
<sub>2026-11-24 · 27d ago</sub>

> Agent Skills 0.6.18 makes every skill carry its own copy of the shared checklists, so installing a single skill no longer leaves its references missing. It also fixes two security references that said more than they did.
> **Skills**
> - **Shared checklists ship with each skill** (#670, @drakulavich, reviewed by @federicobartoli, fixes #597). Skills that use a checklist from the root `references/` now carry a generated copy under `references/shared/`. A per-skill install has everything it links to, and nothing depends on symlinks, so it also works on Windows. CI fails if a copy drifts from its source. **Contributors:** after editing anything in `references/`, run `node scripts/sync-shared-references.js` and commit the copies.
> - **The SSRF example is marked as partial** (#809, @RogueTex, #805). It was labelled GOOD, but `fetch` resolves DNS again after the check. It now says what the precheck doesn't cover and how to close the gap at connection time.
> - **The floor guard no longer prints the lines it flags** (#806, @TanmayShah29, #804). Findings are reported as `file:line`, so a suppressed line holding a secret-like value stays out of terminals and agent logs.
> - **The a11y audit script resolves from the installed skill** (#810, @RogueTex). It works from your own project, not only from this repo's root.
> …

### [0.6.17](https://github.com/addyosmani/agent-skills/releases/tag/0.6.17) — Agent Skills 0.6.17
<sub>2026-11-18 · 1mo ago</sub>

> Agent Skills 0.6.17 adds an accessibility-engineering skill for auditing and fixing WCAG 2.2 AA issues, fixes a rollback workflow that could never log in, and lets you regrade eval runs without paying for them again.
> **New skill**
> - **accessibility-engineering** (#261, @Chukwuebuka-2003, reviewed by @nucliweb). Audits an existing interface with pinned axe-core and pa11y, triages the findings, and walks through the manual keyboard and screen reader checks the tools can't do. It ships an `accessibility-auditor` persona, an `/a11y` command, and an audit script that fails a partial run instead of reporting zero violations. Building new UI stays with frontend-ui-engineering. The shared accessibility checklist now targets WCAG 2.2 AA and matches the skill.
> **Fixes**
> - **Rollback can log in** (#799, @divya0795). The ci-cd-and-automation rollback workflow ran `vercel rollback` on a runner with no Vercel login, so it failed exactly when needed. It now passes the token, like the preview step already did.
> - **Review evidence from the right tree** (#795, @TanmayShah29, reported by @Scroller251-cloud in #788). code-review-and-quality checks that the checkout is clean and on the reviewed ref before running tests or probes, since a working copy can hold another session's edits.
> …

### [0.6.16](https://github.com/addyosmani/agent-skills/releases/tag/0.6.16) — Agent Skills 0.6.16
<sub>2026-11-14 · 1mo ago</sub>

> Agent Skills 0.6.16 lets specs evolve past V1, teaches the docs skill to spot drift, stops the frontend skill from installing toolchains just to verify, and fixes two quality-gate examples that could never fail.
> **Skills**
> - **Spec evolution** (#383, @ayobamiseun). Specs now carry a version and an Out of Scope (Deferred) list, and a change to a shipped feature gets its own small delta spec (`SPEC-<change>.md`) instead of a rewrite. `/spec` writes one when `SPEC.md` already exists, and `/build auto` picks the delta that isn't `Status: implemented` and refuses to run a plan generated from a different spec.
> - **Documentation drift** (#514, @vyasdx). When a doc may be stale, documentation-and-adrs compares the last commit to the code with the last commit to the doc, and says "can't tell" instead of "current" when the history is unordered. Change logs are appended to, never rewritten.
> - **Verify with what the project has** (#732, @TwelveNights). frontend-ui-engineering no longer installs a test runner or type checker just to check its work, and follows the WAI-ARIA APG patterns for menus, dialogs, tabs, listboxes and comboboxes. Measured +0.10 across 11 models, with package installs down from 24% to 4% of runs.
> - **Review findings checked against the code** (#736, @CybotTM). code-review-and-quality checks each finding against the callers, guards and tests that reach the change, labels defects already in the base separately, and treats zero findings as a valid result.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [chore(release): bump plugin manifests to 0.6.20](https://github.com/addyosmani/agent-skills/commit/6d9652ef3c1d10676d2bd61284e66c86cd3c6b41) | r2 |
| 2026-12-19 | [Merge #841: fix(a11y): handle quoted temporary report paths](https://github.com/addyosmani/agent-skills/commit/0ca7614dfb558740aa4a9fe44b79e6369a82d835) | addyosmani |
| 2026-12-19 | [Merge #870: fix(evals): grade only what the performance case can show](https://github.com/addyosmani/agent-skills/commit/921b32042b0dc11005ad47c393d58f21a4da6474) | addyosmani |
| 2026-12-19 | [Merge #847: docs: list constraint-driven-development on the surfaces …](https://github.com/addyosmani/agent-skills/commit/78731b720ad51b1cab8eb45fd2a4b10cd6f875a7) | addyosmani |
| 2026-12-19 | [Merge #842: docs: clarify behavioral eval containment and hook cache …](https://github.com/addyosmani/agent-skills/commit/568860134903c0f131c96c08d89963fe29af4688) | addyosmani |
| 2026-12-19 | [Merge #838: fix(evals): run Tier 3 executor and grader without the co…](https://github.com/addyosmani/agent-skills/commit/375d24a356656aa4a617e5153e33c86667e92e2b) | addyosmani |
| 2026-12-19 | [Merge #868: fix(evals): name the signal when a grader or executor is …](https://github.com/addyosmani/agent-skills/commit/1546e515034f46430decbb133427afac5e557688) | addyosmani |
| 2026-12-19 | [Merge #881: fix(scripts): catch artifact-path drift behind <name> and…](https://github.com/addyosmani/agent-skills/commit/7c384395560e38746f5517e5364c843acf33bff4) | addyosmani |
| 2026-12-19 | [Merge #879: fix(webperf): capture Core Web Vitals with a trace, not l…](https://github.com/addyosmani/agent-skills/commit/903a2eb785e20400ed2c231fbe5eec177c539e03) | addyosmani |
| 2026-12-19 | [Merge #851: fix(security-and-hardening): key the rate limiter on the …](https://github.com/addyosmani/agent-skills/commit/45fa0dce6a1db104b1f6ad9b1616f73f012c9362) | addyosmani |

[See all commits ↗](https://github.com/addyosmani/agent-skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/addyosmani/agent-skills.git
```
