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
| ⭐ **Stars** | 126.7k |
| 🍴 **Forks** | 13.2k |
| 🐞 **Open issues + PRs** | [142](https://github.com/addyosmani/agent-skills/issues) |
| 💻 **Languages** | JavaScript 77% · Shell 21% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `antigravity` `claude-code` `cursor` `skills` `codex` |
| 🕒 **Last activity** | 2026-12-23 (yesterday) |
| 📅 **Created** | 2026-02-15 |
| 📦 **Latest release** | [0.6.21](https://github.com/addyosmani/agent-skills/releases/tag/0.6.21) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1.7 MB |
| 🌐 **Website** | https://skills.addy.ie |

## 📦 Recent releases

### [0.6.21](https://github.com/addyosmani/agent-skills/releases/tag/0.6.21) — Agent Skills 0.6.21
<sub>2026-12-22 · 2d ago</sub>

> Agent Skills 0.6.21 fixes a hook bug that could leave stray text in Python, shell and LaTeX files, corrects four examples that caused trouble when copied, and lets the TDD skill follow a repository's own policy on full test runs.
> **Skills**
> - **TDD follows your repository's test policy** (#855, @RealThanhNguyxn with wording from @hyunI0326, reviewed by @federicobartoli, reproduced by @ifen1; #850). If your `AGENTS.md`, README or CONTRIBUTING leaves the full suite to CI, the agent runs the focused tests and reports what it deferred. With no policy, it still runs the full suite before finishing.
> - **Cache headers no longer mark every API response as public** (#890, @spiritcoder666). The old example let a CDN serve one user's response to another.
> - **The contract step in a column rename keeps inserts working** (#895, @ZERLB). A `NOT NULL` column has to become nullable before the app stops writing it. The text also says a `down` migration restores the column but not its data.
> - **The idempotency example records a declined charge** (#891, @spiritcoder666), so a retry gets the decline instead of a 409 every time.
> …

### [0.6.20](https://github.com/addyosmani/agent-skills/releases/tag/0.6.20) — Agent Skills 0.6.20
<sub>2026-12-19 · 5d ago</sub>

> Agent Skills 0.6.20 fixes code examples and constraint gates that did not work as written, points `/webperf` at a trace instead of an audit that leaves out performance, and keeps behavioral evals from reading the contributor's own Claude Code setup.
> **Skills**
> - **Constraint gates that work as installed** (#872, @ayobamiseun). `size-limit` needs a preset to run at all, and `dependency-cruiser` needs a config whose `no-circular` rule is an error, or a circular import exits 0.
> - **Access control example updates only allowed fields** (#865, @abhisheksharma2411). Passing `req.body` through let any owner move a task into another account.
> - **Rate limiter keys on the client behind a proxy** (#851, @abhisheksharma2411), with why `trust proxy` should be a hop count and not `true`.
> - **Safe-delete example resolves its allowed roots** (#866, @abhisheksharma2411), so it no longer refuses every path under macOS `/tmp` and `/var`.
> …

### [0.6.19](https://github.com/addyosmani/agent-skills/releases/tag/0.6.19) — Agent Skills 0.6.19
<sub>2026-12-03 · 22d ago</sub>

> Agent Skills 0.6.19 makes the performance skill fire on pasted slow code, fixes a drift check that called stale docs current in shallow clones, keeps two skills from being blocked by skill scanners, and closes an SSRF hole in the docs-cache hook.
> **Skills**
> - **performance-optimization fires on pasted code** (#823, @ayobamiseun, reviewed by @nucliweb, part of #620). Asking how to make a pasted slow function fast now loads the skill: 12 of 12 runs against 0 before, with nine adjacent prompts still quiet and a graded case showing a measured fix.
> - **The documentation drift check says "can't tell" in shallow clones** (#821, @stella-h-choi, #817 by @leninworld). In a `--depth 1` checkout, which is the CI default, it used to report every doc as current.
> - **Injection examples are described, not quoted** (#820, @stella-h-choi, #819 by @Hemir95). Pattern-based skill scanners flagged source-driven-development and browser-testing-with-devtools as dangerous because they quoted the attacks they warn about.
> - **Agent-first CLI criteria** (#558, @kaluli123123): when a skill recommends a CLI, prefer one with machine-readable output, non-interactive use and descriptive errors.
> …

### [0.6.18](https://github.com/addyosmani/agent-skills/releases/tag/0.6.18) — Agent Skills 0.6.18
<sub>2026-11-24 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [chore(release): bump plugin manifests to 0.6.21](https://github.com/addyosmani/agent-skills/commit/702dac3bb2282d8c88c003acb15070e21331cd08) | r2 |
| 2026-12-22 | [Merge #896: docs(opencode): say where the skills and AGENTS.md go](https://github.com/addyosmani/agent-skills/commit/745e6cb931d34779e5ba73144179b8b32a69ee06) | addyosmani |
| 2026-12-22 | [Merge #895: fix(deprecation-and-migration): keep inserts working in t…](https://github.com/addyosmani/agent-skills/commit/16d1f52bc2c2c71e38356c372bf9036035926633) | addyosmani |
| 2026-12-22 | [Merge #891: fix(api-and-interface-design): record a declined charge i…](https://github.com/addyosmani/agent-skills/commit/8b24d44c64942b59145392f752993103906e67e8) | addyosmani |
| 2026-12-22 | [Merge #890: fix(performance-optimization): do not mark every API resp…](https://github.com/addyosmani/agent-skills/commit/c91f1ce199571dd9545b1a531ed82380dd04b221) | addyosmani |
| 2026-12-22 | [Merge #889: fix(performance-optimization): break createdAt ties in th…](https://github.com/addyosmani/agent-skills/commit/830c24996df6d885c620ed7b9acfbd97ab49eb34) | addyosmani |
| 2026-12-22 | [Merge #887: docs(security): point to the 2025 OWASP ordering, not 2021](https://github.com/addyosmani/agent-skills/commit/d8ffb338ac0cc3535ba1860fbae9efd87d130196) | addyosmani |
| 2026-12-22 | [Merge #886: fix(hooks): keep # and % placeholders literal in simplify…](https://github.com/addyosmani/agent-skills/commit/420e5058b5a30bd0bea85de591b4d137832567cb) | addyosmani |
| 2026-12-22 | [Merge #885: fix(scripts): compare command descriptions as YAML and TO…](https://github.com/addyosmani/agent-skills/commit/a1c75b388c4e3a7f46cbcec55b5263a6cadc761d) | addyosmani |
| 2026-12-22 | [Merge #878: docs(skills): show one plan+tasks review in the spec-driv…](https://github.com/addyosmani/agent-skills/commit/598587220fbcab24ed8025802a9a70832ab9989f) | addyosmani |

[See all commits ↗](https://github.com/addyosmani/agent-skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/addyosmani/agent-skills.git
```
