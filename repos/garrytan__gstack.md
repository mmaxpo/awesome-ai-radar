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
| ⭐ **Stars** | 143.0k |
| 🍴 **Forks** | 21.1k |
| 🐞 **Open issues + PRs** | [36](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.104.5.0](https://github.com/garrytan/gstack/releases/tag/v1.104.5.0) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 280.9 MB |

## 📦 Recent releases

### [v1.104.5.0](https://github.com/garrytan/gstack/releases/tag/v1.104.5.0) — gstack v1.104.5.0
<sub>2026-11-29 · today</sub>

> **gstack v1.104.5.0**
> **What's new**
> - When `/gstack-ship`'s second-model review runs on Codex, it now counts as a second-model review. ([#4889](https://github.com/garrytan/gstack/pull/4889))
> - `browse` can now keep untrusted pages off your machine and private network. ([#4888](https://github.com/garrytan/gstack/pull/4888))
> - A repo can now keep browser end-to-end tests that need running servers out of the pre-merge test run, wherever the tests live. ([#4885](https://github.com/garrytan/gstack/pull/4885))
> - A file deleted or renamed after the final review can now ship as a ruled note, like an edit. ([#4884](https://github.com/garrytan/gstack/pull/4884))
> …

### [v1.104.2.0](https://github.com/garrytan/gstack/releases/tag/v1.104.2.0) — gstack v1.104.2.0
<sub>2026-11-28 · yesterday</sub>

> **gstack v1.104.2.0**
> **What's new**
> - `gstack-design-lint` now names a path it cannot read relative to the folder you ran it from, even when you reach that path through a symlink. ([#4859](https://github.com/garrytan/gstack/pull/4859))
> **Fixes**
> - Pages built by `/design-html` from the bundled Pretext copy now run instead of crashing on their first text-layout call. ([#4860](https://github.com/garrytan/gstack/pull/4860))
> - `/gstack-ship` no longer forces a whole new full review after the Captain rules in a small edit made after the final review. ([#4862](https://github.com/garrytan/gstack/pull/4862))
> …

### [v1.104.1.0](https://github.com/garrytan/gstack/releases/tag/v1.104.1.0) — gstack v1.104.1.0
<sub>2026-11-27 · 2d ago</sub>

> **gstack v1.104.1.0**
> **What's new**
> - Upgrading now removes the old `ship` and `cso` skill folders that 1.104.0.0 left behind. ([#4844](https://github.com/garrytan/gstack/pull/4844))
> - `./setup` on Windows now works when your home folder has an apostrophe in its name, such as `C:\Users\O'Brien`. ([#4845](https://github.com/garrytan/gstack/pull/4845))
> - `/gstack-ship` now handles very large results PRs. ([#4847](https://github.com/garrytan/gstack/pull/4847))
> - make-pdf removes `javascript:` links spelled with tabs, line breaks or entity letters. ([#4848](https://github.com/garrytan/gstack/pull/4848))
> …

### [v1.104.0.0](https://github.com/garrytan/gstack/releases/tag/v1.104.0.0) — gstack v1.104.0.0
<sub>2026-11-26 · 3d ago</sub>

> **gstack v1.104.0.0**
> **What's new**
> - gstack now picks the newest Opus, Fable, Sol and Astra everywhere it chooses a model. ([#4811](https://github.com/garrytan/gstack/pull/4811))
> - New guide section: you don't need to cut back on MCP servers for accuracy, up to about 300 tools, as long as Claude Code's tool search stays on. ([#4814](https://github.com/garrytan/gstack/pull/4814))
> - /gstack-ship honours a ruled edit after the final review, and a stop on a second-model blocker records. ([#4829](https://github.com/garrytan/gstack/pull/4829))
> - make-pdf's new layout handles three more cases. ([#4828](https://github.com/garrytan/gstack/pull/4828))
> …

### [v1.103.3.0](https://github.com/garrytan/gstack/releases/tag/v1.103.3.0) — gstack v1.103.3.0
<sub>2026-11-25 · 4d ago</sub>

> **gstack v1.103.3.0**
> **What's new**
> - A first version's ruled-out line now counts only against the one reply it cites. ([#4800](https://github.com/garrytan/gstack/pull/4800))
> - A first version's plan can say the owner ruled something out, and that line now counts only when he actually said it. ([#4789](https://github.com/garrytan/gstack/pull/4789))
> - /ship's instructions now match how it reviews code. ([#4779](https://github.com/garrytan/gstack/pull/4779))
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [Crowded-screen layout check catches cut-off and overlapping text it u…](https://github.com/garrytan/gstack/commit/e4a69b0b52ec875c17594be28ec7e1a5fd8b0781) | garrytan |
| 2026-11-29 | [First-use check catches cut-off and overlapping text on crowded web s…](https://github.com/garrytan/gstack/commit/b2e9522b2fbb892d0fafbdf6fb311ff9889f1f6a) | garrytan |
| 2026-11-29 | [v1.104.5.0 release (#4892)](https://github.com/garrytan/gstack/commit/0b7af8acfd2756e4ad99b6080c93844f88943c8f) | garrytan |
| 2026-11-29 | [Codex second-model reviews in /gstack-ship now count, and the shippin…](https://github.com/garrytan/gstack/commit/af9c2353997cb0e55789407007aef9e729e04d62) | garrytan |
| 2026-11-28 | [v1.104.4.0 release (#4890)](https://github.com/garrytan/gstack/commit/a299100ed5d76f7fd903a77af2a6388184cf7709) | garrytan |
| 2026-11-28 | [browse can keep untrusted pages off local and private network address…](https://github.com/garrytan/gstack/commit/fb4474ec6c9a64f37704030bd93cc601760ea251) | garrytan |
| 2026-11-28 | [Code changes get a second-model review of their final fixes, and the …](https://github.com/garrytan/gstack/commit/4a40464ea7c8be7c33ec8352fc268e9d60b26224) | garrytan |
| 2026-11-28 | [Let a repo keep server-backed Playwright tests out of the local pre-m…](https://github.com/garrytan/gstack/commit/942a12c6188e997bd5a37201c05aebd765390cb5) | garrytan |
| 2026-11-28 | [A file deleted or renamed after the final review can now ship as a ru…](https://github.com/garrytan/gstack/commit/adba58aa28bac770b12f03c100fc1b100d21e220) | garrytan |
| 2026-11-28 | [v1.104.3.0 release (#4883)](https://github.com/garrytan/gstack/commit/bde36bd266f3c6d6c8c7e556e2599965bd39a911) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
