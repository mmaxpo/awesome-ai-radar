# garrytan/gstack

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/garrytan/gstack)

> Use Garry Tan's exact Claude Code setup: 23 opinionated tools that serve as CEO, Designer, Eng Manager, Release Manager, Doc Engineer, and QA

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
| ⭐ **Stars** | 143.1k |
| 🍴 **Forks** | 21.1k |
| 🐞 **Open issues + PRs** | [37](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 283.4 MB |

## 📦 Recent releases

### [v1.105.4.0](https://github.com/garrytan/gstack/releases/tag/v1.105.4.0) — gstack v1.105.4.0
<sub>2026-11-30 · today</sub>

> **gstack v1.105.4.0 (regression release)**
> **Regression release:** `#4923: worked in v1.104.5.0: /gstack-ship failed closed with APPROVAL_DIFF_UNREADABLE on pull requests touching files with tabs` (verified: #4923 carries the regression label and commit 72eb8c3bb551 references it; v1.104.5.0 (0b7af8acfd27) is an earlier stable release). Every version since the previous release ships with it.
> **Fixes**
> - `/gstack-ship` no longer refuses a valid pull request that touches a file with tabs in it, such as a TSV file, a Makefile or Go code. ([#4923](https://github.com/garrytan/gstack/pull/4923))
> - QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge. ([#4922](https://github.com/garrytan/gstack/pull/4922))
> [Compare v1.105.3.0...v1.105.4.0](https://github.com/garrytan/gstack/compare/v1.105.3.0...v1.105.4.0) · [Full changelog](https://github.com/garrytan/gstack/blob/v1.105.4.0/CHANGELOG.md)

### [v1.105.3.0](https://github.com/garrytan/gstack/releases/tag/v1.105.3.0) — gstack v1.105.3.0
<sub>2026-11-30 · today</sub>

> **gstack v1.105.3.0**
> **What's new**
> - /setup-gbrain now indexes your repo with gbrain 0.60 and works with Codex and `gbrain setup claude-code`. ([#4914](https://github.com/garrytan/gstack/pull/4914))
> - Memory ingest now finds your Claude Code and Codex transcripts when they live outside the home folder. ([#4913](https://github.com/garrytan/gstack/pull/4913))
> - The stable release now holds back a commit that the weekly benchmark measured as worse than the current stable release. ([#4910](https://github.com/garrytan/gstack/pull/4910))
> - /make-pdf now gets picked when you ask for any PDF, not only when you hand it a markdown file. ([#4900](https://github.com/garrytan/gstack/pull/4900))
> …

### [v1.104.5.0](https://github.com/garrytan/gstack/releases/tag/v1.104.5.0) — gstack v1.104.5.0
<sub>2026-11-29 · yesterday</sub>

> **gstack v1.104.5.0**
> **What's new**
> - When `/gstack-ship`'s second-model review runs on Codex, it now counts as a second-model review. ([#4889](https://github.com/garrytan/gstack/pull/4889))
> - `browse` can now keep untrusted pages off your machine and private network. ([#4888](https://github.com/garrytan/gstack/pull/4888))
> - A repo can now keep browser end-to-end tests that need running servers out of the pre-merge test run, wherever the tests live. ([#4885](https://github.com/garrytan/gstack/pull/4885))
> - A file deleted or renamed after the final review can now ship as a ruled note, like an edit. ([#4884](https://github.com/garrytan/gstack/pull/4884))
> …

### [v1.104.2.0](https://github.com/garrytan/gstack/releases/tag/v1.104.2.0) — gstack v1.104.2.0
<sub>2026-11-28 · 2d ago</sub>

> **gstack v1.104.2.0**
> **What's new**
> - `gstack-design-lint` now names a path it cannot read relative to the folder you ran it from, even when you reach that path through a symlink. ([#4859](https://github.com/garrytan/gstack/pull/4859))
> **Fixes**
> - Pages built by `/design-html` from the bundled Pretext copy now run instead of crashing on their first text-layout call. ([#4860](https://github.com/garrytan/gstack/pull/4860))
> - `/gstack-ship` no longer forces a whole new full review after the Captain rules in a small edit made after the final review. ([#4862](https://github.com/garrytan/gstack/pull/4862))
> …

### [v1.104.1.0](https://github.com/garrytan/gstack/releases/tag/v1.104.1.0) — gstack v1.104.1.0
<sub>2026-11-27 · 3d ago</sub>

> **gstack v1.104.1.0**
> **What's new**
> - Upgrading now removes the old `ship` and `cso` skill folders that 1.104.0.0 left behind. ([#4844](https://github.com/garrytan/gstack/pull/4844))
> - `./setup` on Windows now works when your home folder has an apostrophe in its name, such as `C:\Users\O'Brien`. ([#4845](https://github.com/garrytan/gstack/pull/4845))
> - `/gstack-ship` now handles very large results PRs. ([#4847](https://github.com/garrytan/gstack/pull/4847))
> - make-pdf removes `javascript:` links spelled with tabs, line breaks or entity letters. ([#4848](https://github.com/garrytan/gstack/pull/4848))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Refresh the free-suite duration seeds (#4917)](https://github.com/garrytan/gstack/commit/3ece09991a6b938d5ddc7ffaaa75f5e1eda1f5fc) | github-actions[bot] |
| 2026-11-30 | [v1.105.5.0 release (#4929)](https://github.com/garrytan/gstack/commit/df2afaf4eedda5618a12274e73c91192324bc36a) | garrytan |
| 2026-11-30 | [Finishing a release no longer asks for a new review of files hidden f…](https://github.com/garrytan/gstack/commit/f68aa4baa63d3e3aacf992e3a70cfe2b69f976d2) | garrytan |
| 2026-11-30 | [/gstack-ship reviews run on Capy threads that use an OpenAI model (GS…](https://github.com/garrytan/gstack/commit/7bd5661a7b78f908e54bc77e6032abd8d051ee75) | garrytan |
| 2026-11-30 | [Layout check waits for the page to settle at each screen size, and th…](https://github.com/garrytan/gstack/commit/a9bb1d7f93bbfcbe5c3d5c9d074df9b32df4464a) | garrytan |
| 2026-11-30 | [v1.105.4.0 release (#4924)](https://github.com/garrytan/gstack/commit/72eb8c3bb551ef44829173d2a48682c998e66b4e) | garrytan |
| 2026-11-30 | [/gstack-ship no longer refuses a pull request that changes a file wit…](https://github.com/garrytan/gstack/commit/63b3fb958ee327e5bd63366dcdc4b50dade21c51) | garrytan |
| 2026-11-30 | [QM edition ships gstack-review again as a read-only review that repor…](https://github.com/garrytan/gstack/commit/e065e12ef1ad050cc80e29af0e7e2780cc77d2ff) | garrytan |
| 2026-11-30 | [v1.105.3.0 release (#4921)](https://github.com/garrytan/gstack/commit/4f96df4d7574a47e4f62ef0d94f3c50530aa44ae) | garrytan |
| 2026-11-30 | [The targeted money and security review survives a main merge that onl…](https://github.com/garrytan/gstack/commit/80fc4fdc0792da9121da9301600433c9cb2ac5ee) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
