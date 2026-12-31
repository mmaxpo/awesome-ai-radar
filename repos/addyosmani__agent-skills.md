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
| ⭐ **Stars** | 127.7k |
| 🍴 **Forks** | 13.3k |
| 🐞 **Open issues + PRs** | [135](https://github.com/addyosmani/agent-skills/issues) |
| 💻 **Languages** | JavaScript 77% · Shell 21% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `antigravity` `claude-code` `cursor` `skills` `codex` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2026-02-15 |
| 📦 **Latest release** | [0.6.22](https://github.com/addyosmani/agent-skills/releases/tag/0.6.22) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1.8 MB |
| 🌐 **Website** | https://skills.addy.ie |

## 📦 Recent releases

### [0.6.22](https://github.com/addyosmani/agent-skills/releases/tag/0.6.22) — Agent Skills 0.6.22
<sub>2026-12-30 · yesterday</sub>

> Agent Skills 0.6.22 corrects eight examples and instructions that failed or misled when followed, stops two hooks and the accessibility audit from getting results wrong, and teaches the floor guard to spot focused tests.
> **Skills**
> - **The floor guard reports focused tests** (#943, @abhisheksharma2411). A new `.only`, `fit` or `fdescribe` skips the other tests in its file while the run stays green. It also recognises test files by more names and folders, such as `__tests__/`, `app-test.js` and `AppTest.java` (#942, @abhisheksharma2411). If you installed the guard already, copy the new script to get both, and expect it to flag some changes it used to miss.
> - **The accessibility audit opens the file you name** (#936, @hyofeng, checked by @abhisheksharma2411). With `#`, `?` or `%` in a file name, pa11y could open a different page and report on that.
> - **The upload example checks what a file is** (#914, @Jivhesh, reviewed by @abhisheksharma2411). It used to trust the type the client sent. It now detects the type from the content.
> - **The `git bisect run` example finds the right commit** (#941, @abhisheksharma2411). The old command failed on every commit in Jest and Vitest. The new one skips commits that don't build, and the text says to bisect before you commit a new test.
> …

### [0.6.21](https://github.com/addyosmani/agent-skills/releases/tag/0.6.21) — Agent Skills 0.6.21
<sub>2026-12-22 · 8d ago</sub>

> Agent Skills 0.6.21 fixes a hook bug that could leave stray text in Python, shell and LaTeX files, corrects four examples that caused trouble when copied, and lets the TDD skill follow a repository's own policy on full test runs.
> **Skills**
> - **TDD follows your repository's test policy** (#855, @RealThanhNguyxn with wording from @hyunI0326, reviewed by @federicobartoli, reproduced by @ifen1; #850). If your `AGENTS.md`, README or CONTRIBUTING leaves the full suite to CI, the agent runs the focused tests and reports what it deferred. With no policy, it still runs the full suite before finishing.
> - **Cache headers no longer mark every API response as public** (#890, @spiritcoder666). The old example let a CDN serve one user's response to another.
> - **The contract step in a column rename keeps inserts working** (#895, @ZERLB). A `NOT NULL` column has to become nullable before the app stops writing it. The text also says a `down` migration restores the column but not its data.
> - **The idempotency example records a declined charge** (#891, @spiritcoder666), so a retry gets the decline instead of a 409 every time.
> …

### [0.6.20](https://github.com/addyosmani/agent-skills/releases/tag/0.6.20) — Agent Skills 0.6.20
<sub>2026-12-19 · 11d ago</sub>

> Agent Skills 0.6.20 fixes code examples and constraint gates that did not work as written, points `/webperf` at a trace instead of an audit that leaves out performance, and keeps behavioral evals from reading the contributor's own Claude Code setup.
> **Skills**
> - **Constraint gates that work as installed** (#872, @ayobamiseun). `size-limit` needs a preset to run at all, and `dependency-cruiser` needs a config whose `no-circular` rule is an error, or a circular import exits 0.
> - **Access control example updates only allowed fields** (#865, @abhisheksharma2411). Passing `req.body` through let any owner move a task into another account.
> - **Rate limiter keys on the client behind a proxy** (#851, @abhisheksharma2411), with why `trust proxy` should be a hop count and not `true`.
> - **Safe-delete example resolves its allowed roots** (#866, @abhisheksharma2411), so it no longer refuses every path under macOS `/tmp` and `/var`.
> …

### [0.6.19](https://github.com/addyosmani/agent-skills/releases/tag/0.6.19) — Agent Skills 0.6.19
<sub>2026-12-03 · 28d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore(release): bump plugin manifests to 0.6.22](https://github.com/addyosmani/agent-skills/commit/abeb209c43eb9fff62ab078d48c16d8d11d6257c) | r2 |
| 2026-12-30 | [Merge #936: fix(a11y): audit the intended file when its name contains…](https://github.com/addyosmani/agent-skills/commit/0930287affe0b676917c4d23d3d20ea160c3a2a5) | addyosmani |
| 2026-12-30 | [Merge #920: fix(hooks): do not cache non-2xx responses in sdd-cache-post](https://github.com/addyosmani/agent-skills/commit/df3cf45b18b6d4fe1c5b9bee5874681e1297cca4) | addyosmani |
| 2026-12-30 | [Merge #914: fix(security-and-hardening): check an upload's content, n…](https://github.com/addyosmani/agent-skills/commit/347ba7200371dacd2320e750695f95eacb3fec1b) | addyosmani |
| 2026-12-30 | [Merge #913: fix(test-driven-development): await the async createTask …](https://github.com/addyosmani/agent-skills/commit/59202ea5488f4f8fe4878faa8599bd6fc971e059) | addyosmani |
| 2026-12-30 | [Merge #912: fix(ci-cd-and-automation): tell the preview step which Ve…](https://github.com/addyosmani/agent-skills/commit/4c5b25350cb5d5be746a3ceeb447921cd0e2eb67) | addyosmani |
| 2026-12-30 | [Merge #940: fix(evals): map plural acronyms (PRs, UIs, DBs) to singul…](https://github.com/addyosmani/agent-skills/commit/4d0528c1d9b72a8267b9c7db393c3f4d855a4d97) | addyosmani |
| 2026-12-30 | [Merge #911: fix(hooks): keep code before a simplify-ignore marker out…](https://github.com/addyosmani/agent-skills/commit/b624c336b2893813d2cdf987e58a264da6710c86) | addyosmani |
| 2026-12-30 | [Merge #944: fix(frontend): send the request when the optimistic list …](https://github.com/addyosmani/agent-skills/commit/b0416d1e174c0daf07c73a63b04fe59bab6180fb) | addyosmani |
| 2026-12-30 | [Merge #943: feat(constraints): report focused tests in the floor guard](https://github.com/addyosmani/agent-skills/commit/0f0c8823183ad0bf4c6a37e60b7098711bb30517) | addyosmani |

[See all commits ↗](https://github.com/addyosmani/agent-skills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/addyosmani/agent-skills.git
```
