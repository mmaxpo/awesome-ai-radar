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
| ⭐ **Stars** | 8.9k |
| 🍴 **Forks** | 923 |
| 🐞 **Open issues + PRs** | [289](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 51% · JavaScript 30% · Rust 15% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 251.4 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.26.0-beta.7](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.7) _(pre-release)_
<sub>2027-01-01 · today</sub>

> **What's Changed**
> * feat(aiuo-host)!: rename pi-host to aiuo-host and add Linux one-click installer by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3372
> * chore(release): prepare v0.26.0-beta.7 by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3373
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.26.0-beta.6...v0.26.0-beta.7

### [v0.26.0-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.6) _(pre-release)_
<sub>2027-01-01 · today</sub>

> **What's Changed**
> * perf(sidebar): keep resize previews local to the frame by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3337
> * chore(repo): remove stray screenshots and design demos by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3338
> * fix(updater): skip preview tags with missing update manifests by @czxieddan in https://github.com/vastsa/PI-Desktop/pull/3340
> * fix(webui): switch projects from the empty chat greeting by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3343
> * feat(launcher): find localized Windows apps, load sharper icons and add native glass by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3342
> …

### [v0.26.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.2) _(pre-release)_
<sub>2026-12-31 · 2d ago</sub>

> **What's Changed**
> * fix(desktop): keep collapsed sidebar plugin pages escapable by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3280
> * feat(racp): manage MCP, skills, subagents and instructions remotely by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3295
> * feat(racp): sign in to MCP servers from an owner device by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3296
> * fix(composer): keep the caret visible past the input's line cap by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3233
> * ci: parallelize Desktop tests and Electron acceptance by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3299
> …

### [v0.26.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.26.0-beta.1) _(pre-release)_
<sub>2026-12-29 · 3d ago</sub>

> **What's Changed**
> * feat(plugins): unify editor layouts, live placement and authoring APIs by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3245
> * fix(agent-runtime): 尊重用户对子代理委派方式的选择 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3215
> * fix(chat): 修复会话跨项目引用的问题 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3219
> * fix(plugins): recover safe agent run failures and preserve outcomes by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3223
> * feat(subagents): 为自定义子代理独立配置 Skill、MCP 和插件加载范围 by @new-Beginner in https://github.com/vastsa/PI-Desktop/pull/3221
> …

### [v0.25.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2)
<sub>2026-12-27 · 6d ago</sub>

> **What's Changed**
> * feat(webui): show the session context card on the LAN WebUI by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3069
> * feat(scheduled): allow reuse tasks to target an existing session by @Woesch-Nich in https://github.com/vastsa/PI-Desktop/pull/3023
> * ci(review): tune Pi review stage effort on DeepSeek by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3075
> * ci: bump actions/github-script from 8 to 9 by @dependabot[bot] in https://github.com/vastsa/PI-Desktop/pull/2990
> * fix(agent-runtime): count pending system updates before compaction by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3076
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [fix(aiuo-host): harden host reliability, installer lifecycle, and upd…](https://github.com/vastsa/PI-Desktop/commit/a47350af3e75d30cee0e5d4eea08467de19d4b0d) | vastsa |
| 2027-01-02 | [fix: PTC 脚本里的工具结果改为返回对象 (#3194)](https://github.com/vastsa/PI-Desktop/commit/5ef2f6e6221e5be416f7a211dd583139d0a81b78) | zszz3 |
| 2027-01-02 | [fix(agent-runtime): bound Responses wire tool-call identities (#3240)](https://github.com/vastsa/PI-Desktop/commit/d94107a4baf656c01f91254a6eb396caa3edad2d) | gentlelius |
| 2027-01-02 | [fix(desktop): refresh mutable images in new replies (#3285)](https://github.com/vastsa/PI-Desktop/commit/639f8eac37c80bb4f450108b7c836ba9aa9c1454) | gentlelius |
| 2027-01-02 | [fix(chat): keep message edit and regenerate reads bounded (#3360)](https://github.com/vastsa/PI-Desktop/commit/5c8f7ec74e729cee5b65652b8a94b336c3feae02) | zszz3 |
| 2027-01-02 | [fix(mcp): run user stdio MCP from home in remote sessions (#3352)](https://github.com/vastsa/PI-Desktop/commit/d0b56857832a31a222a64731a9cfac7c66a62273) | skyler-developer |
| 2027-01-02 | [fix(updater): abort stalled differential downloads on cancellation (#…](https://github.com/vastsa/PI-Desktop/commit/18154dff2eecc8237ae86a9612a9c4e3281f22c8) | czxieddan |
| 2027-01-02 | [fix(aiuo-host): fix standalone model setup, endpoint resolution, and …](https://github.com/vastsa/PI-Desktop/commit/4b636364af36e40adfabd7dc21e491c28b3e389b) | vastsa |
| 2027-01-01 | [fix(aiuo-host): run installed host in background by default with prog…](https://github.com/vastsa/PI-Desktop/commit/97d0d7c67d221f2b58d0114751c1080bef6223cf) | vastsa |
| 2027-01-01 | [feat(remote): pair phone app directly through Public WebUI and public…](https://github.com/vastsa/PI-Desktop/commit/c8a31d9dfe833c284a97e634474513a75d933e10) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
