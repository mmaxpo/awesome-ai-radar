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
| 🍴 **Forks** | 875 |
| 🐞 **Open issues + PRs** | [320](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 51% · JavaScript 29% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.1 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · 5d ago</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 7d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 13d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 14d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 15d ago</sub>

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
| 2026-12-17 | [Merge pull request #2981 from vastsa/feat/global-context-strategies](https://github.com/vastsa/PI-Desktop/commit/8f3e802982f456ff10d8f777853790d6c658570d) | vastsa |
| 2026-12-17 | [fix(context): report strategy failures and require matching cache upd…](https://github.com/vastsa/PI-Desktop/commit/754905460b40d75768fd5b19f2f16bc6c0a9d9a7) | vastsa |
| 2026-12-17 | [chore(context): include the current composer and transcript renderer](https://github.com/vastsa/PI-Desktop/commit/e3656bb9cb289d3366f1296264c32f6c4c687079) | vastsa |
| 2026-12-17 | [Merge pull request #2982 from vastsa/feat/2978-composer-chip-outline-tag](https://github.com/vastsa/PI-Desktop/commit/6729b2e9065ed815ad48742054c0aef65deb733c) | Tioit-Wang |
| 2026-12-17 | [docs(context): align the long-loop scenario with global strategy sele…](https://github.com/vastsa/PI-Desktop/commit/44efd3fc616ccb0c0d1ed24186a64a002ef5e3f6) | vastsa |
| 2026-12-17 | [docs(composer): note that sent monograms use the 3xs step](https://github.com/vastsa/PI-Desktop/commit/8f7c5df8e6ef1b1e76e64913fd30fb5fd613fa52) | v_wyxgwang |
| 2026-12-17 | [fix(composer): paint the extension monogram instead of writing text](https://github.com/vastsa/PI-Desktop/commit/8152d2d9a895e82ec8ef83c2e900fd3a43dbf318) | v_wyxgwang |
| 2026-12-17 | [docs(composer): scope the range suffix to draft chips](https://github.com/vastsa/PI-Desktop/commit/0e351442cf29923ef84b8d7c857a4345e4b09b28) | v_wyxgwang |
| 2026-12-17 | [fix(composer): paint folder reference cards in the folder hue](https://github.com/vastsa/PI-Desktop/commit/25af437fe7e5387065b02427f9c07c21a31e0fed) | v_wyxgwang |
| 2026-12-17 | [fix(composer): keep the node ring on the keyboard path](https://github.com/vastsa/PI-Desktop/commit/55c3b2297f4796c14f07d8f412f2855578ccdf6d) | v_wyxgwang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
