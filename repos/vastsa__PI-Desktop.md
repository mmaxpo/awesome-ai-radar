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
| ⭐ **Stars** | 8.8k |
| 🍴 **Forks** | 923 |
| 🐞 **Open issues + PRs** | [309](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 31% · Rust 15% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 248.7 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.26.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.2) _(pre-release)_
<sub>2026-12-31 · today</sub>

> **What's Changed**
> * fix(desktop): keep collapsed sidebar plugin pages escapable by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3280
> * feat(racp): manage MCP, skills, subagents and instructions remotely by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3295
> * feat(racp): sign in to MCP servers from an owner device by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3296
> * fix(composer): keep the caret visible past the input's line cap by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3233
> * ci: parallelize Desktop tests and Electron acceptance by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3299
> …

### [v0.26.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.1) _(pre-release)_
<sub>2026-12-29 · yesterday</sub>

> **What's Changed**
> * feat(plugins): unify editor layouts, live placement and authoring APIs by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3245
> * fix(agent-runtime): 尊重用户对子代理委派方式的选择 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3215
> * fix(chat): 修复会话跨项目引用的问题 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3219
> * fix(plugins): recover safe agent run failures and preserve outcomes by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3223
> * feat(subagents): 为自定义子代理独立配置 Skill、MCP 和插件加载范围 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3221
> …

### [v0.25.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2)
<sub>2026-12-27 · 4d ago</sub>

> **What's Changed**
> * feat(webui): show the session context card on the LAN WebUI by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3069
> * feat(scheduled): allow reuse tasks to target an existing session by @Woesch-Nich in https://github.com/vastsa/PI-Desktop/pull/3023
> * ci(review): tune Pi review stage effort on DeepSeek by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3075
> * ci: bump actions/github-script from 8 to 9 by @dependabot[bot] in https://github.com/vastsa/PI-Desktop/pull/2990
> * fix(agent-runtime): count pending system updates before compaction by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3076
> …

### [v0.25.2-beta.8](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.8) _(pre-release)_
<sub>2026-12-27 · 4d ago</sub>

> **What's Changed**
> * feat(chat): unify immediate drafts and Send now with a two-second quiet window by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3190
> * fix(ssh): avoid restarting the remote host when pairing another device by @YankongLi in https://github.com/vastsa/PI-Desktop/pull/3173
> * fix(chat): omit marked progress from copied conversations by @hobbescalvin414-tech in https://github.com/vastsa/PI-Desktop/pull/3188
> * fix(agent-runtime): relax required-only $ref loops in Google tool schemas by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3176
> * fix(chat): preserve local file URL images in assistant replies by @hobbescalvin414-tech in https://github.com/vastsa/PI-Desktop/pull/3193
> …

### [v0.25.2-beta.7](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.7) _(pre-release)_
<sub>2026-12-27 · 4d ago</sub>

> **What's Changed**
> * feat(chat): unify immediate drafts and Send now with a two-second quiet window by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3190
> * fix(ssh): avoid restarting the remote host when pairing another device by @YankongLi in https://github.com/vastsa/PI-Desktop/pull/3173
> * fix(chat): omit marked progress from copied conversations by @hobbescalvin414-tech in https://github.com/vastsa/PI-Desktop/pull/3188
> * fix(agent-runtime): relax required-only $ref loops in Google tool schemas by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3176
> * fix(chat): preserve local file URL images in assistant replies by @hobbescalvin414-tech in https://github.com/vastsa/PI-Desktop/pull/3193
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [Merge pull request #3346 from vastsa/fix/webui-desktop-density](https://github.com/vastsa/PI-Desktop/commit/e63e8191b007010ad71f71c88686343d5bab47f0) | vastsa |
| 2026-12-31 | [fix(webui): use Desktop density under a mouse](https://github.com/vastsa/PI-Desktop/commit/f51c5cbc306590927554dc7f84afeec2ef431d52) | vastsa |
| 2026-12-31 | [Merge pull request #3341 from vastsa/fix/ci-reliability](https://github.com/vastsa/PI-Desktop/commit/079bf0598849b6243f795ee3b9cdb2ff7b524bea) | vastsa |
| 2026-12-31 | [chore(release): integrate current main before landing](https://github.com/vastsa/PI-Desktop/commit/a713c29be8bf54293ee9881fa3612f95eb6782db) | vastsa |
| 2026-12-31 | [Merge pull request #3345 from vastsa/feat/webui-phone-workflow](https://github.com/vastsa/PI-Desktop/commit/d088cb20f4ed14a50ecdb50aea363725b47c783b) | vastsa |
| 2026-12-31 | [feat(webui): protect phone drafts and add touch shortcuts](https://github.com/vastsa/PI-Desktop/commit/343900b7aab9f651963b44adaf468d0fbe0f2e03) | vastsa |
| 2026-12-31 | [Merge pull request #3342 from vastsa/fix/launcher-windows-native](https://github.com/vastsa/PI-Desktop/commit/d611d67effe5ea52f85eee7dcc1caf54cd4e1d50) | vastsa |
| 2026-12-31 | [chore(launcher): integrate the current main before validation](https://github.com/vastsa/PI-Desktop/commit/f94dc4272304470885dd95e95c5dd6a707c3913d) | vastsa |
| 2026-12-31 | [Merge pull request #3343 from vastsa/fix/webui-home-project-picker](https://github.com/vastsa/PI-Desktop/commit/18e040270a9c7b10b897711bec0907cd6dd8f0e6) | vastsa |
| 2026-12-31 | [fix(launcher): use the shared color space for glass tints](https://github.com/vastsa/PI-Desktop/commit/6aa2ced1f4785d3cda063d097e2ed229ddd96f27) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
