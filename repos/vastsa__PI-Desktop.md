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
| ⭐ **Stars** | 8.7k |
| 🍴 **Forks** | 882 |
| 🐞 **Open issues + PRs** | [285](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 242.7 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.1-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.2) _(pre-release)_
<sub>2026-12-21 · today</sub>

> **What's Changed**
> * fix(desktop): resolve catalog-sourced model limits on the send path by @Qingfeng-233 in https://github.com/vastsa/PI-Desktop/pull/3027
> * fix(lan-webui): keep the composer pinned above Safari's keyboard by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3025
> * fix(desktop): make reply typography reach the reply surfaces by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3029
> * fix(chat): stop disclosure reading syncs from queuing idle updates by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2989
> * fix(background-tasks): order tasks newest-first by start time by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3031
> …

### [v0.25.1-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.1) _(pre-release)_
<sub>2026-12-19 · yesterday</sub>

> **What's Changed**
> * feat(ci): add stateful incremental and sharded PR reviews by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3010
> * fix(computer-use): judge elevation by integrity RID in list and bind by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3006
> * feat(file-manager): vendor pi.file-manager 0.14.0-pi.4 (upstream ffabf503) by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3016
> * fix(agent-runtime): count projected system updates before compaction by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3014
> * feat(scheduling): decouple async background Bash tasks and cross-turn subagents by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3012
> …

### [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0)
<sub>2026-12-19 · 2d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.5) _(pre-release)_
<sub>2026-12-17 · 3d ago</sub>

> **What's Changed**
> * fix(host-core): bound provider tool-call ids separately in file batches by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2873
> * fix(agent-runtime): accept built-in Agent prompt overrides by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/2839
> * fix(goals): continue a resumed goal whose run no turn holds by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2877
> * perf(desktop): enable macOS CADisplayLink and avoid scroll reflows by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2869
> * fix(file-manager): render Markdown previews with GFM by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2863
> …

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · 9d ago</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Merge pull request #3061 from vastsa/chore/release-0.25.1-beta.2](https://github.com/vastsa/PI-Desktop/commit/a5ac0b39de51cc4b902d2c8d9d5e980c8f522d1d) | Tioit-Wang |
| 2026-12-21 | [chore(release): prepare v0.25.1-beta.2](https://github.com/vastsa/PI-Desktop/commit/a9d612b3a92cd48e3af5137f6a2f23f037c49dc0) | Tioit-Wang |
| 2026-12-21 | [Merge pull request #3047 from skyler-developer/fix/browser-login-popup](https://github.com/vastsa/PI-Desktop/commit/6089a58abbb1b10fdf41698e12a0b99b05f831a2) | vastsa |
| 2026-12-21 | [test(browser): wait for native popup fixture input readiness](https://github.com/vastsa/PI-Desktop/commit/f33f04bd67685eed80c6667df32907f8867a2e9b) | vastsa |
| 2026-12-21 | [docs(adr): record controlled browser login popups in ADR 0328](https://github.com/vastsa/PI-Desktop/commit/63a55e9663d79500456bc9ab14b01fe202fe2b90) | skyler-developer |
| 2026-12-21 | [test(browser): wait for page load before native click in popup E2E](https://github.com/vastsa/PI-Desktop/commit/8c67fed454d337cf0b8ada57a9011f1d580e24f0) | skyler-developer |
| 2026-12-21 | [fix(browser): gate login popups on visible panes and trusted input](https://github.com/vastsa/PI-Desktop/commit/8932faad3c4587f28b61df598cc2ab831d458cb3) | skyler-developer |
| 2026-12-21 | [fix(browser): allow page-managed login popups in the embedded browser](https://github.com/vastsa/PI-Desktop/commit/9da417a101170fbdab50228a7c5842cab3426b09) | skyler-developer |
| 2026-12-21 | [Merge pull request #3059 from vastsa/fix/issue-3045-load-error-audit](https://github.com/vastsa/PI-Desktop/commit/dad375c156a391c5fc5052b0b71388fc1b9014f1) | vastsa |
| 2026-12-21 | [fix(plugins): audit host crashes during init as load errors](https://github.com/vastsa/PI-Desktop/commit/90ca2a71baf5f756dc4ab949677f634c6f9addd8) | Tioit-Wang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
