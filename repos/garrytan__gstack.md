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
| ⭐ **Stars** | 142.9k |
| 🍴 **Forks** | 21.1k |
| 🐞 **Open issues + PRs** | [40](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 91% · Shell 4% · Go Template 3% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.104.2.0](https://github.com/garrytan/gstack/releases/tag/v1.104.2.0) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 277.8 MB |

## 📦 Recent releases

### [v1.104.2.0](https://github.com/garrytan/gstack/releases/tag/v1.104.2.0) — gstack v1.104.2.0
<sub>2026-11-28 · today</sub>

> **gstack v1.104.2.0**
> **What's new**
> - `gstack-design-lint` now names a path it cannot read relative to the folder you ran it from, even when you reach that path through a symlink. ([#4859](https://github.com/garrytan/gstack/pull/4859))
> **Fixes**
> - Pages built by `/design-html` from the bundled Pretext copy now run instead of crashing on their first text-layout call. ([#4860](https://github.com/garrytan/gstack/pull/4860))
> - `/gstack-ship` no longer forces a whole new full review after the Captain rules in a small edit made after the final review. ([#4862](https://github.com/garrytan/gstack/pull/4862))
> …

### [v1.104.1.0](https://github.com/garrytan/gstack/releases/tag/v1.104.1.0) — gstack v1.104.1.0
<sub>2026-11-27 · yesterday</sub>

> **gstack v1.104.1.0**
> **What's new**
> - Upgrading now removes the old `ship` and `cso` skill folders that 1.104.0.0 left behind. ([#4844](https://github.com/garrytan/gstack/pull/4844))
> - `./setup` on Windows now works when your home folder has an apostrophe in its name, such as `C:\Users\O'Brien`. ([#4845](https://github.com/garrytan/gstack/pull/4845))
> - `/gstack-ship` now handles very large results PRs. ([#4847](https://github.com/garrytan/gstack/pull/4847))
> - make-pdf removes `javascript:` links spelled with tabs, line breaks or entity letters. ([#4848](https://github.com/garrytan/gstack/pull/4848))
> …

### [v1.104.0.0](https://github.com/garrytan/gstack/releases/tag/v1.104.0.0) — gstack v1.104.0.0
<sub>2026-11-26 · 2d ago</sub>

> **gstack v1.104.0.0**
> **What's new**
> - gstack now picks the newest Opus, Fable, Sol and Astra everywhere it chooses a model. ([#4811](https://github.com/garrytan/gstack/pull/4811))
> - New guide section: you don't need to cut back on MCP servers for accuracy, up to about 300 tools, as long as Claude Code's tool search stays on. ([#4814](https://github.com/garrytan/gstack/pull/4814))
> - /gstack-ship honours a ruled edit after the final review, and a stop on a second-model blocker records. ([#4829](https://github.com/garrytan/gstack/pull/4829))
> - make-pdf's new layout handles three more cases. ([#4828](https://github.com/garrytan/gstack/pull/4828))
> …

### [v1.103.3.0](https://github.com/garrytan/gstack/releases/tag/v1.103.3.0) — gstack v1.103.3.0
<sub>2026-11-25 · 3d ago</sub>

> **gstack v1.103.3.0**
> **What's new**
> - A first version's ruled-out line now counts only against the one reply it cites. ([#4800](https://github.com/garrytan/gstack/pull/4800))
> - A first version's plan can say the owner ruled something out, and that line now counts only when he actually said it. ([#4789](https://github.com/garrytan/gstack/pull/4789))
> - /ship's instructions now match how it reviews code. ([#4779](https://github.com/garrytan/gstack/pull/4779))
> **Fixes**
> …

### [v1.103.1.0](https://github.com/garrytan/gstack/releases/tag/v1.103.1.0) — gstack v1.103.1.0
<sub>2026-11-24 · 4d ago</sub>

> **gstack v1.103.1.0**
> **What's new**
> - `/ship` now tells you what to change when GitHub refuses a push for email privacy. ([#4748](https://github.com/garrytan/gstack/pull/4748))
> - `gstack-approvals rule` and `round-grant` now say which `--owner-ref` check failed. ([#4748](https://github.com/garrytan/gstack/pull/4748))
> - The merge queue's bisect now accepts a red judge case whose name holds a space. ([#4748](https://github.com/garrytan/gstack/pull/4748))
> - /cso reports every security finding the code supports instead of dropping most of them. ([#4739](https://github.com/garrytan/gstack/pull/4739))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [/gstack-ship keeps settled review findings closed, and a missing run …](https://github.com/garrytan/gstack/commit/44df37961bdad86e9e4cacf5c99b3c391f69266e) | garrytan |
| 2026-11-28 | [The PR body check ignores comment openers quoted in code, and the rev…](https://github.com/garrytan/gstack/commit/09e2f44f270a9fe6aa510b73049441957b593451) | garrytan |
| 2026-11-28 | [Update marked, socks, ngrok, @types/bun and five CI actions to checke…](https://github.com/garrytan/gstack/commit/586e51b10e41149bfe4cea36fac4f3b5e17174f3) | garrytan |
| 2026-11-28 | [Secrets check catches Google keys in encoded text, reads later declar…](https://github.com/garrytan/gstack/commit/d785fc4acf1a1fc96666b487ebc2f9db662b35fc) | garrytan |
| 2026-11-28 | [Stop mistaking ordinary text for Capy ids and check every part of a p…](https://github.com/garrytan/gstack/commit/dade7cacf16c0605f766fcb059288348304b89b2) | garrytan |
| 2026-11-28 | [/review now always runs its Codex second-model review and the Red Tea…](https://github.com/garrytan/gstack/commit/3af268b2b6137d01cbf9346287e0f1b2f89434e0) | garrytan |
| 2026-11-28 | [Keep home paths and Capy ids out of PR bodies on public repos (GST-19…](https://github.com/garrytan/gstack/commit/bbe63d1de3541162005afad40450860e791a0d61) | garrytan |
| 2026-11-28 | [Secrets check catches keys in JavaScript, TypeScript and Go declarati…](https://github.com/garrytan/gstack/commit/f7beb0a71b6412a4ab67992ccc4451d18b8fa1d4) | garrytan |
| 2026-11-28 | [Ship's review records close five gaps, and --for gstack-ship installs…](https://github.com/garrytan/gstack/commit/36a8ae067ca30f2623d6d6146d390d5190720834) | garrytan |
| 2026-11-28 | [The stable release no longer skips a tested commit because a report-o…](https://github.com/garrytan/gstack/commit/260a5054c36a4338dfe96a2cf192cc215ee022db) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
