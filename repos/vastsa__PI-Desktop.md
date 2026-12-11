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
| ⭐ **Stars** | 8.5k |
| 🍴 **Forks** | 865 |
| 🐞 **Open issues + PRs** | [297](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 52% · JavaScript 29% · Rust 16% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-10 (yesterday) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 227.3 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 2d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 7d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 9d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 10d ago</sub>

> **What's Changed**
> * fix(config-sync): merge entities absent from one side as implicit deletes by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2457
> * fix(chat): fork visible historical replies outside the live window by @koeria in https://github.com/vastsa/PI-Desktop/pull/2430
> * fix(runtime): explicitly disable Responses strict mode when unsupported by @jeffry88 in https://github.com/vastsa/PI-Desktop/pull/2454
> * fix(chrome): keep conversation actions clear of the work-panel toggle by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2424
> * fix(composer): refresh context usage after compacting a failed turn by @Seraph-x in https://github.com/vastsa/PI-Desktop/pull/2412
> …

### [v0.24.0-beta.8](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.8) _(pre-release)_
<sub>2026-12-01 · 10d ago</sub>

> **What's Changed**
> * docs(e2e): name the Host-backed suites and the prewarm paths by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2659
> * feat(lan-webui): open on a new conversation with a rail and drawer by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2686
> * feat(chat): redesign subagent and session context views by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2687
> * fix(settings): align model limit shortcuts with catalog specs by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2688
> * feat(plugins): add sidebar plugin pages and view scope by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2650
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(plugins): handle destroyed docked view contents (#2845)](https://github.com/vastsa/PI-Desktop/commit/22c68e487e21a8dfba50134f70c0ff62bb789d9e) | Linuxdazhao |
| 2026-12-10 | [Merge pull request #2858 from vastsa/feat/bundle-three-skills](https://github.com/vastsa/PI-Desktop/commit/a56209864bc8ac68f40c17162aa84dd3176a3e08) | Tioit-Wang |
| 2026-12-10 | [chore(skills): bundle analysis and release card workflows](https://github.com/vastsa/PI-Desktop/commit/56a9421b95c5312fb6bc35c3cd5f76b46ccc8467) | v_wyxgwang |
| 2026-12-10 | [Merge pull request #2854 from vastsa/chore/triage-replace-type-label](https://github.com/vastsa/PI-Desktop/commit/96e9b0f3a715ccc10a162b468233f3982534c4db) | Tioit-Wang |
| 2026-12-10 | [chore(triage): let triage own the type label](https://github.com/vastsa/PI-Desktop/commit/3c161cf69de0664a0aa77197bd41a85c44520269) | v_wyxgwang |
| 2026-12-09 | [Merge pull request #2852 from vastsa/fix/composer-runtime-metrics](https://github.com/vastsa/PI-Desktop/commit/808cf83aa507ea96a0adc82e7bb26a6455c86753) | Tioit-Wang |
| 2026-12-09 | [Merge remote-tracking branch 'origin/main' into fix/composer-runtime-…](https://github.com/vastsa/PI-Desktop/commit/da8776f30c31ebb77d86320d143a9d15e2b330ea) | Tioit-Wang |
| 2026-12-09 | [Merge pull request #2851 from vastsa/feat/thinking-excerpt-width](https://github.com/vastsa/PI-Desktop/commit/307480aea7c1539db5e2946d95fe8a63ccea2bf3) | Tioit-Wang |
| 2026-12-09 | [fix(composer): show TTFT before TPS sampling](https://github.com/vastsa/PI-Desktop/commit/b0290b7252ad2c9807421b2d90d7ce4db8def507) | Tioit-Wang |
| 2026-12-09 | [fix(transcript): keep the excerpt E2E font-agnostic](https://github.com/vastsa/PI-Desktop/commit/68dacb2b3a2719d3de4518d119e1d28098899856) | Tioit-Wang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
