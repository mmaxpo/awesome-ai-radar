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
| ⭐ **Stars** | 8.3k |
| 🍴 **Forks** | 835 |
| 🐞 **Open issues + PRs** | [287](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 53% · JavaScript 28% · Rust 15% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.6) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 222.5 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.24.0-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.6) _(pre-release)_
<sub>2026-11-27 · today</sub>

> **What's Changed**
> * feat(chat): fold long prompts and reflow subagent messages by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2606
> * feat(work-panel): retain the File Manager tab across project sessions by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2608
> * fix(tools): deny .npmrc in the workspace credential denylist by @DeryFerd in https://github.com/vastsa/PI-Desktop/pull/2619
> * fix(audit): redact cookie, credential, and private-key audit keys by @DeryFerd in https://github.com/vastsa/PI-Desktop/pull/2620
> * feat(desktop): add a phone-friendly LAN WebUI companion by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2623
> …

### [v0.24.0-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.5) _(pre-release)_
<sub>2026-11-25 · 3d ago</sub>

> **What's Changed**
> * fix(transcript): fold finished groups as the turn moves on by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2585
> * feat(chat): align subagent tabs with the conversation display by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2587
> * chore(release): integrate beta.3 into main by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2590
> * chore(release): prepare v0.24.0-beta.4 by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2591
> * fix(composer): keep an empty last line without a phantom character by @G1oow in https://github.com/vastsa/PI-Desktop/pull/2589
> …

### [v0.24.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.3) _(pre-release)_
<sub>2026-11-25 · 3d ago</sub>

> **What's Changed**
> * fix(desktop): keep image generation model row visible without candidates by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2568
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0-beta.2...v0.24.0-beta.3

### [v0.24.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.2) _(pre-release)_
<sub>2026-11-25 · 3d ago</sub>

> **What's Changed**
> * fix(composer): show full background task commands on expansion by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2497
> * fix(desktop): 工作面板启动器可再打开一个浏览器页签 by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2490
> * fix(agent-runtime): accept job plus multi-id TaskWait selectors by @koeria in https://github.com/vastsa/PI-Desktop/pull/2489
> * fix(windows): 应用内更新时沿用已注册的安装范围 by @ZedingZhang in https://github.com/vastsa/PI-Desktop/pull/2486
> * fix(agent-runtime): 修复开启电脑操作后 Agent 拿不到 Computer 工具 by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2483
> …

### [v0.24.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.1) _(pre-release)_
<sub>2026-11-20 · 8d ago</sub>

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
| 2026-11-28 | [refactor(desktop): remove confirmed unused application code (#2643)](https://github.com/vastsa/PI-Desktop/commit/f92b184304243ba2f558a108858768f87831830b) | vastsa |
| 2026-11-28 | [refactor(desktop): remove confirmed unused application code](https://github.com/vastsa/PI-Desktop/commit/dec1e5584e9b8531f6b79ec77205e930daa7308b) | vastsa |
| 2026-11-28 | [Merge pull request #2642 from vastsa/fix/tool-path-alias-conflict](https://github.com/vastsa/PI-Desktop/commit/ad1554774ff48c2727b70a320ce7fa0579eefbd1) | vastsa |
| 2026-11-28 | [Merge branch 'main' into fix/tool-path-alias-conflict](https://github.com/vastsa/PI-Desktop/commit/477b82bc3339baff8dd75d6c4655756f2523a19b) | vastsa |
| 2026-11-28 | [Merge pull request #2640 from vastsa/fix/renderer-crash-loop-takeover](https://github.com/vastsa/PI-Desktop/commit/6ff8d4fd05ff203e5caa98fd27a29ca249cf8368) | vastsa |
| 2026-11-28 | [Merge branch 'main' into fix/renderer-crash-loop-takeover](https://github.com/vastsa/PI-Desktop/commit/1949d887b31f88e768bfad8827c01c700587635b) | vastsa |
| 2026-11-28 | [Merge pull request #2574 from Linuxdazhao/codex/fix-sidecar-crash-2570](https://github.com/vastsa/PI-Desktop/commit/1e63a4fbeaadbd4234083c9b1c24230563bb6bd6) | vastsa |
| 2026-11-28 | [Merge branch 'main' into codex/fix-sidecar-crash-2570](https://github.com/vastsa/PI-Desktop/commit/c106f702374689a78708f5fcf6ced26124542261) | vastsa |
| 2026-11-28 | [Merge pull request #2583 from Linuxdazhao/codex/macos-zoomed-titlebar…](https://github.com/vastsa/PI-Desktop/commit/083a15fdd03fef77f07c1cdeb6ff4b2c5afffd43) | vastsa |
| 2026-11-28 | [Merge branch 'main' into codex/macos-zoomed-titlebar-drag](https://github.com/vastsa/PI-Desktop/commit/d8000e6ff3fad0b42e0423d7d111f94d19118a9e) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
