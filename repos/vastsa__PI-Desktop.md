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
| 🍴 **Forks** | 872 |
| 🐞 **Open issues + PRs** | [322](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 51% · JavaScript 29% · Rust 16% · CSS 3% · HTML 1% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 232.3 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · 3d ago</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 6d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 11d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 13d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 14d ago</sub>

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
| 2026-12-15 | [Merge pull request #2951 from vastsa/fix/windows-computer-use-feedback](https://github.com/vastsa/PI-Desktop/commit/935688e4c02b19f1c964502692d734ecbe1caf93) | vastsa |
| 2026-12-15 | [fix(computer-use): block input after an unconfirmed release](https://github.com/vastsa/PI-Desktop/commit/0e81c0891abe3c336249539b126dcc993c0d88eb) | vastsa |
| 2026-12-15 | [fix(computer-use): show live input budgets and support Windows holds](https://github.com/vastsa/PI-Desktop/commit/42879492a15ee50a1f468b6f87b0d6aa7dd30cb6) | vastsa |
| 2026-12-15 | [Merge pull request #2946 from vastsa/fix/pi-reply-languages](https://github.com/vastsa/PI-Desktop/commit/d95e542afafad8704ad614db0812ae040c36b5a4) | vastsa |
| 2026-12-15 | [fix(ci): scan comments and fenced examples once for reply labels](https://github.com/vastsa/PI-Desktop/commit/ae1150d439b99c021f160130ea7ea4b740a262d6) | vastsa |
| 2026-12-15 | [Merge origin/main into fix/pi-reply-languages](https://github.com/vastsa/PI-Desktop/commit/986af56e931d9ba4581f539e9ef9653cf5809b5b) | vastsa |
| 2026-12-15 | [Merge pull request #2947 from vastsa/feat/work-panel-launcher-cards](https://github.com/vastsa/PI-Desktop/commit/7e463dcb81f7fa752e7c313d8434a3926bdf6419) | vastsa |
| 2026-12-15 | [style(work-panel): center fixed-width launcher cards](https://github.com/vastsa/PI-Desktop/commit/57ebe18da7bdc87c1aa58c2d46fbead93ef44cc6) | vastsa |
| 2026-12-15 | [fix(ci): follow the original post language in Pi replies](https://github.com/vastsa/PI-Desktop/commit/731ed70e43b43e5cfaa6661f6d4ba83373ee6a72) | vastsa |
| 2026-12-15 | [Merge pull request #2944 from vastsa/fix/pi-review-stories](https://github.com/vastsa/PI-Desktop/commit/265ae6948bfb885554a968737f28c7a7d66aee99) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
