# vastsa/PI-Desktop

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vastsa/PI-Desktop)

> Local-first AI coding agent desktop: Electron + Rust host core + pi Agent Harness + user-installable plugins

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Chat-first desktop coding agent |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 8.6k |
| 🍴 **Forks** | 869 |
| 🐞 **Open issues + PRs** | [315](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 51% · JavaScript 29% · Rust 16% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 231.4 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · yesterday</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 4d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 9d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 11d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 12d ago</sub>

> **What's Changed**
> * fix(config-sync): merge entities absent from one side as implicit deletes by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2457
> * fix(chat): fork visible historical replies outside the live window by @koeria in https://github.com/vastsa/PI-Desktop/pull/2430
> * fix(runtime): explicitly disable Responses strict mode when unsupported by @jeffry88 in https://github.com/vastsa/PI-Desktop/pull/2454
> * fix(chrome): keep conversation actions clear of the work-panel toggle by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2424
> * fix(composer): refresh context usage after compacting a failed turn by @Seraph-x in https://github.com/vastsa/PI-Desktop/pull/2412
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Merge pull request #2914 from vastsa/fix/renderer-stall-recovery](https://github.com/vastsa/PI-Desktop/commit/aa0cec2ed8caacfe67e079ba06432e9d393bb194) | vastsa |
| 2026-12-13 | [fix(desktop): recover a frozen window without stopping running turns](https://github.com/vastsa/PI-Desktop/commit/6f5c2156db308ea62a1691bafd67168d4fa610d7) | vastsa |
| 2026-12-13 | [Merge pull request #2871 from new-Beginner/feat/review-syntax-highlig…](https://github.com/vastsa/PI-Desktop/commit/b99311181e0659c73c47a8d8d7bb6e071eb4e247) | vastsa |
| 2026-12-13 | [fix(review): refresh diff contrast when the palette changes](https://github.com/vastsa/PI-Desktop/commit/82f70d351abcac9607cdc58157742ad0a9e0b019) | vastsa |
| 2026-12-13 | [chore(review): integrate current main with PR 2871](https://github.com/vastsa/PI-Desktop/commit/1730cdc80aa4827b4c2fda741b78246269e177ca) | vastsa |
| 2026-12-13 | [Merge pull request #2907 from Linuxdazhao/codex/trim-followed-history](https://github.com/vastsa/PI-Desktop/commit/d08190e3d79af5d740ea597a2cc4501aa9b6ebad) | vastsa |
| 2026-12-13 | [Merge branch 'main' into codex/trim-followed-history](https://github.com/vastsa/PI-Desktop/commit/d2c8c6e13d6f0e6ca57920e5d82a1ce4504dad1c) | vastsa |
| 2026-12-13 | [Merge pull request #2906 from Linuxdazhao/codex/bound-session-previews](https://github.com/vastsa/PI-Desktop/commit/eba609d5b54a3e262e704c7ab37160092175ab72) | vastsa |
| 2026-12-13 | [Merge branch 'main' into codex/bound-session-previews](https://github.com/vastsa/PI-Desktop/commit/38884eab82bba0e99117a08db6ff6aa19c13f6c7) | vastsa |
| 2026-12-13 | [Merge pull request #2901 from vastsa/fix/goal-autoflow](https://github.com/vastsa/PI-Desktop/commit/db168d01cc45c12132c3ff90fd0d1800060d36be) | Tioit-Wang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
