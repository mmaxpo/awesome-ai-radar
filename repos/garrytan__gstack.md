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
| ⭐ **Stars** | 143.2k |
| 🍴 **Forks** | 21.1k |
| 🐞 **Open issues + PRs** | [43](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.106.1.0](https://github.com/garrytan/gstack/releases/tag/v1.106.1.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 287.1 MB |

## 📦 Recent releases

### [v1.106.1.0](https://github.com/garrytan/gstack/releases/tag/v1.106.1.0) — gstack v1.106.1.0
<sub>2026-12-01 · today</sub>

> **gstack v1.106.1.0**
> **What's new**
> - `/retro` now drafts a weekly "Three things that changed" digest in `docs/weekly/`, alongside an optional local social draft that is never auto-posted. ([#4954](https://github.com/garrytan/gstack/pull/4954))
> - Every documentation page in `docs/` now has a reader-grouped index (`docs/README.md`), an automated completeness check, and a written assessment of hosting a dedicated docs site. ([#4958](https://github.com/garrytan/gstack/pull/4958))
> - `gstack-factory-scorecard --plumbing-paths <glob,glob>` adds a self-plumbing PR share line. ([#4953](https://github.com/garrytan/gstack/pull/4953))
> - `/ubicloud` can clean up leftover VMs from any owner once their own time limit has passed. ([#4952](https://github.com/garrytan/gstack/pull/4952))
> …

### [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — gstack v1.105.4.0
<sub>2026-11-30 · yesterday</sub>

> **gstack v1.105.4.0 (regression release)**
> **Regression release:** `#4923: worked in v1.104.5.0: /gstack-ship failed closed with APPROVAL_DIFF_UNREADABLE on pull requests touching files with tabs` (verified: #4923 carries the regression label and commit 72eb8c3bb551 references it; v1.104.5.0 (0b7af8acfd27) is an earlier stable release). Every version since the previous release ships with it.
> **Fixes**
> - `/gstack-ship` no longer refuses a valid pull request that touches a file with tabs in it, such as a TSV file, a Makefile or Go code. ([#4923](https://github.com/garrytan/gstack/pull/4923))
> - QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge. ([#4922](https://github.com/garrytan/gstack/pull/4922))
> [Compare v1.105.3.0...v1.105.4.0](https://github.com/garrytan/gstack/compare/v1.105.3.0...v1.105.4.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.105.4.0/CHANGELOG.md)

### [v1.105.3.0](https://github.com/garrytan/gstack/releases/tag/v1.105.3.0) — gstack v1.105.3.0
<sub>2026-11-30 · yesterday</sub>

> **gstack v1.105.3.0**
> **What's new**
> - /setup-gbrain now indexes your repo with gbrain 0.60 and works with Codex and `gbrain setup claude-code`. ([#4914](https://github.com/garrytan/gstack/pull/4914))
> - Memory ingest now finds your Claude Code and Codex transcripts when they live outside the home folder. ([#4913](https://github.com/garrytan/gstack/pull/4913))
> - The stable release now holds back a commit that the weekly benchmark measured as worse than the current stable release. ([#4910](https://github.com/garrytan/gstack/pull/4910))
> - /make-pdf now gets picked when you ask for any PDF, not only when you hand it a markdown file. ([#4900](https://github.com/garrytan/gstack/pull/4900))
> …

### [v1.104.5.0](https://github.com/garrytan/gstack/releases/tag/v1.104.5.0) — gstack v1.104.5.0
<sub>2026-11-29 · 2d ago</sub>

> **gstack v1.104.5.0**
> **What's new**
> - When `/gstack-ship`'s second-model review runs on Codex, it now counts as a second-model review. ([#4889](https://github.com/garrytan/gstack/pull/4889))
> - `browse` can now keep untrusted pages off your machine and private network. ([#4888](https://github.com/garrytan/gstack/pull/4888))
> - A repo can now keep browser end-to-end tests that need running servers out of the pre-merge test run, wherever the tests live. ([#4885](https://github.com/garrytan/gstack/pull/4885))
> - A file deleted or renamed after the final review can now ship as a ruled note, like an edit. ([#4884](https://github.com/garrytan/gstack/pull/4884))
> …

### [v1.104.2.0](https://github.com/garrytan/gstack/releases/tag/v1.104.2.0) — gstack v1.104.2.0
<sub>2026-11-28 · 3d ago</sub>

> **gstack v1.104.2.0**
> **What's new**
> - `gstack-design-lint` now names a path it cannot read relative to the folder you ran it from, even when you reach that path through a symlink. ([#4859](https://github.com/garrytan/gstack/pull/4859))
> **Fixes**
> - Pages built by `/design-html` from the bundled Pretext copy now run instead of crashing on their first text-layout call. ([#4860](https://github.com/garrytan/gstack/pull/4860))
> - `/gstack-ship` no longer forces a whole new full review after the Captain rules in a small edit made after the final review. ([#4862](https://github.com/garrytan/gstack/pull/4862))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [v1.106.3.0 release (#4989)](https://github.com/garrytan/gstack/commit/880ff81e1778adc9176c52af47f65f25b35afd1d) | garrytan |
| 2026-12-01 | [Stop plan and security reviews from inventing restrictions or restric…](https://github.com/garrytan/gstack/commit/727223c4e1a96446695f4382317e2430230f28e3) | garrytan |
| 2026-12-01 | [v1.106.2.0 release (#4983)](https://github.com/garrytan/gstack/commit/245281c0a80612b6963aae0256df2457ff2c410a) | garrytan |
| 2026-12-01 | [Remove jq from /review and /gstack-ship version-queue checks (GST-467…](https://github.com/garrytan/gstack/commit/59e0fafa0ae89924edeb809e2b465734ae26cfcf) | garrytan |
| 2026-12-01 | [Wrap browse tabs, network, storage, and inspect output as untrusted c…](https://github.com/garrytan/gstack/commit/b6c59dfe6145181e8ff3773f854073722dd16f18) | garrytan |
| 2026-12-01 | [Stop skill routing from misfiring on "green", scattered words, and sy…](https://github.com/garrytan/gstack/commit/53ede5317f59f4f0aa6ed043b8b04b3412cb22cf) | garrytan |
| 2026-12-01 | [Fix flaky tests on Windows, Linux process cleanup, and parallel runs …](https://github.com/garrytan/gstack/commit/58d4ae65dba8b333de5f3f4201115afcf0af4fbb) | garrytan |
| 2026-12-01 | [Document GitHub marketplace install for the Claude Code plugin (GST-4…](https://github.com/garrytan/gstack/commit/2402a652da5b678b1e7154bc2ac433b3ec26d9c2) | garrytan |
| 2026-12-01 | [Update README links, inventory plans, and stale host pointers (GST-46…](https://github.com/garrytan/gstack/commit/e394c3f54081e6eeb7b73d5dec6b59f349a9a62b) | garrytan |
| 2026-12-01 | [Fix six shipping check, merge-diff, version refresh, and review-skip …](https://github.com/garrytan/gstack/commit/6d546f348ae2397911da4481ac8f3caf301bae46) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
