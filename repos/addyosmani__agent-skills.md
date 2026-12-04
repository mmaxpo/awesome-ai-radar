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
| ⭐ **Stars** | 122.5k |
| 🍴 **Forks** | 12.7k |
| 🐞 **Open issues + PRs** | [102](https://github.com/addyosmani/agent-skills/issues) |
| 💻 **Languages** | JavaScript 77% · Shell 21% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `antigravity` `claude-code` `cursor` `skills` `codex` |
| 🕒 **Last activity** | 2026-12-03 (yesterday) |
| 📅 **Created** | 2026-02-15 |
| 📦 **Latest release** | [0.6.19](https://github.com/addyosmani/agent-skills/releases/tag/0.6.19) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 2.3 MB |
| 🌐 **Website** | https://skills.addy.ie |

## 📦 Recent releases

### [0.6.19](https://github.com/addyosmani/agent-skills/releases/tag/0.6.19) — Agent Skills 0.6.19
<sub>2026-12-03 · yesterday</sub>

> Agent Skills 0.6.19 makes the performance skill fire on pasted slow code, fixes a drift check that called stale docs current in shallow clones, keeps two skills from being blocked by skill scanners, and closes an SSRF hole in the docs-cache hook.
> **Skills**
> - **performance-optimization fires on pasted code** (#823, @ayobamiseun, reviewed by @nucliweb, part of #620). Asking how to make a pasted slow function fast now loads the skill: 12 of 12 runs against 0 before, with nine adjacent prompts still quiet and a graded case showing a measured fix.
> - **The documentation drift check says "can't tell" in shallow clones** (#821, @stella-h-choi, #817 by @leninworld). In a `--depth 1` checkout, which is the CI default, it used to report every doc as current.
> - **Injection examples are described, not quoted** (#820, @stella-h-choi, #819 by @Hemir95). Pattern-based skill scanners flagged source-driven-development and browser-testing-with-devtools as dangerous because they quoted the attacks they warn about.
> - **Agent-first CLI criteria** (#558, @kaluli123123): when a skill recommends a CLI, prefer one with machine-readable output, non-interactive use and descriptive errors.
> …

### [0.6.18](https://github.com/addyosmani/agent-skills/releases/tag/0.6.18) — Agent Skills 0.6.18
<sub>2026-11-24 · 9d ago</sub>

> Agent Skills 0.6.18 makes every skill carry its own copy of the shared checklists, so installing a single skill no longer leaves its references missing. It also fixes two security references that said more than they did.
> **Skills**
> - **Shared checklists ship with each skill** (#670, @drakulavich, reviewed by @federicobartoli, fixes #597). Skills that use a checklist from the root `references/` now carry a generated copy under `references/shared/`. A per-skill install has everything it links to, and nothing depends on symlinks, so it also works on Windows. CI fails if a copy drifts from its source. **Contributors:** after editing anything in `references/`, run `node scripts/sync-shared-references.js` and commit the copies.
> - **The SSRF example is marked as partial** (#809, @RogueTex, #805). It was labelled GOOD, but `fetch` resolves DNS again after the check. It now says what the precheck doesn't cover and how to close the gap at connection time.
> - **The floor guard no longer prints the lines it flags** (#806, @TanmayShah29, #804). Findings are reported as `file:line`, so a suppressed line holding a secret-like value stays out of terminals and agent logs.
> - **The a11y audit script resolves from the installed skill** (#810, @RogueTex). It works from your own project, not only from this repo's root.
> …

### [0.6.17](https://github.com/addyosmani/agent-skills/releases/tag/0.6.17) — Agent Skills 0.6.17
<sub>2026-11-18 · 15d ago</sub>

> Agent Skills 0.6.17 adds an accessibility-engineering skill for auditing and fixing WCAG 2.2 AA issues, fixes a rollback workflow that could never log in, and lets you regrade eval runs without paying for them again.
> **New skill**
> - **accessibility-engineering** (#261, @Chukwuebuka-2003, reviewed by @nucliweb). Audits an existing interface with pinned axe-core and pa11y, triages the findings, and walks through the manual keyboard and screen reader checks the tools can't do. It ships an `accessibility-auditor` persona, an `/a11y` command, and an audit script that fails a partial run instead of reporting zero violations. Building new UI stays with frontend-ui-engineering. The shared accessibility checklist now targets WCAG 2.2 AA and matches the skill.
> **Fixes**
> - **Rollback can log in** (#799, @divya0795). The ci-cd-and-automation rollback workflow ran `vercel rollback` on a runner with no Vercel login, so it failed exactly when needed. It now passes the token, like the preview step already did.
> - **Review evidence from the right tree** (#795, @TanmayShah29, reported by @Scroller251-cloud in #788). code-review-and-quality checks that the checkout is clean and on the reviewed ref before running tests or probes, since a working copy can hold another session's edits.
> …

### [0.6.16](https://github.com/addyosmani/agent-skills/releases/tag/0.6.16) — Agent Skills 0.6.16
<sub>2026-11-14 · 20d ago</sub>

> Agent Skills 0.6.16 lets specs evolve past V1, teaches the docs skill to spot drift, stops the frontend skill from installing toolchains just to verify, and fixes two quality-gate examples that could never fail.
> **Skills**
> - **Spec evolution** (#383, @ayobamiseun). Specs now carry a version and an Out of Scope (Deferred) list, and a change to a shipped feature gets its own small delta spec (`SPEC-<change>.md`) instead of a rewrite. `/spec` writes one when `SPEC.md` already exists, and `/build auto` picks the delta that isn't `Status: implemented` and refuses to run a plan generated from a different spec.
> - **Documentation drift** (#514, @vyasdx). When a doc may be stale, documentation-and-adrs compares the last commit to the code with the last commit to the doc, and says "can't tell" instead of "current" when the history is unordered. Change logs are appended to, never rewritten.
> - **Verify with what the project has** (#732, @TwelveNights). frontend-ui-engineering no longer installs a test runner or type checker just to check its work, and follows the WAI-ARIA APG patterns for menus, dialogs, tabs, listboxes and comboboxes. Measured +0.10 across 11 models, with package installs down from 24% to 4% of runs.
> - **Review findings checked against the code** (#736, @CybotTM). code-review-and-quality checks each finding against the callers, guards and tests that reach the change, labels defects already in the base separately, and treats zero findings as a valid result.
> …

### [0.6.15](https://github.com/addyosmani/agent-skills/releases/tag/0.6.15) — Agent Skills 0.6.15
<sub>2026-10-31 · 1mo ago</sub>

> Agent Skills 0.6.15 stops the security skill's staged-secret check from printing the secret it finds, fixes two simplify-ignore bugs that could corrupt protected code, and makes the constraints skill's security and accessibility gates actually fail CI.
> **Security**
> - **The staged-secret check no longer echoes credentials** (#718, @santhiprakash, reported by @xmxxc in #717). The old `git diff --cached | grep` printed every matching line, so a staged key landed in the terminal and in any agent's transcript. It also read as clean when git failed. The check is now `git diff --cached -i -G'…' --name-only`: it prints only file names, and a git failure exits non-zero by itself. Fixed in all three places it was documented.
> **Hooks**
> - **simplify-ignore restores re-indented placeholders cleanly** (#766, @Quinnod345, #765). If `/code-simplify` un-indented a placeholder or edited its reason, Stop wrote back a broken comment around the block, a syntax error in any `/* */` language. Blocks marked with `-- simplify-ignore-start` (SQL, Lua, Haskell) no longer warn that they were deleted, and a missing lock directory no longer stops Stop before every file is restored.
> **Skills**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [chore(release): bump plugin manifests to 0.6.19](https://github.com/addyosmani/agent-skills/commit/57d90c8b288b6d87787e6451f24af6e095ef4488) | r2 |
| 2026-12-03 | [Merge #558: define agent-first CLI support criteria](https://github.com/addyosmani/agent-skills/commit/39aa3f79f5ea1379befd035a8e9db6172cc0d38d) | addyosmani |
| 2026-12-03 | [Merge #812: check TOML command structure the description scrape can't…](https://github.com/addyosmani/agent-skills/commit/92bb59e609322d8389c29b41a148d02f598d570c) | addyosmani |
| 2026-12-03 | [Merge #722: pass lighthouse_audit's required page id](https://github.com/addyosmani/agent-skills/commit/22d4b17fe758b82a73b2fc98bec6257bff766830) | addyosmani |
| 2026-12-03 | [Merge #730: keep body-parser 4xx errors out of the 500 handler](https://github.com/addyosmani/agent-skills/commit/ca35f51edd1b5fecbc5aa40b3240797c3b5bbbec) | addyosmani |
| 2026-12-03 | [Merge #731: create the worktree branch so the example runs](https://github.com/addyosmani/agent-skills/commit/7f07be04df2d9e1f4d3014e05c2d8c7576fef55e) | addyosmani |
| 2026-12-03 | [Merge #830: keep sdd-cache requests off non-public hosts and redirects](https://github.com/addyosmani/agent-skills/commit/992177a6c8687248ab5e164e62d5f94de12462f2) | addyosmani |
| 2026-12-03 | [Merge #832: drop the undeclared perl dependency from simplify-ignore](https://github.com/addyosmani/agent-skills/commit/806011385cf72a593cd31094a4168442c3282652) | addyosmani |
| 2026-12-03 | [Merge #827: drop the per-skill install caveat about shared checklists](https://github.com/addyosmani/agent-skills/commit/82a4b068c9eb60ae4d9ef532397bd6957aca2f56) | addyosmani |
| 2026-12-03 | [Merge #825: remove stale contributor script count](https://github.com/addyosmani/agent-skills/commit/cba8b91836d0fe900e3dbfc9ab1529b89a0f612c) | addyosmani |

[See all commits ↗](https://github.com/addyosmani/agent-skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/addyosmani/agent-skills.git
```
