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
| 🍴 **Forks** | 904 |
| 🐞 **Open issues + PRs** | [288](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 246.4 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.2-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.4) _(pre-release)_
<sub>2026-12-24 · today</sub>

> **What's Changed**
> * fix(goals): keep accepted continuations active when deadline cleanup fails by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2884
> * fix(work-panel): retain plan opens during file view initialization by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/3113
> * fix(desktop): avoid interruption warnings when quitting an idle app by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2892
> * fix(composer): stabilize runtime TTFT/TPS placeholder metrics by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3119
> * fix(runtime): unify request completion, queue admission and usage across automatic turns by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3115
> …

### [v0.25.2-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.3) _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> **What's Changed**
> * fix(agent-runtime): send thought signature sentinel for unsigned Gemini 3+ tool calls by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3090
> * fix(file-manager): keep folder switching working after primary changes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3095
> * feat(projects): 支持跨项目共享副文件夹，保持主文件夹独占 by @ruanimal in https://github.com/vastsa/PI-Desktop/pull/2847
> * fix(host-core): cut transcripts without rewriting the kept prefix by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3092
> * fix(plugins): reveal main window for gesture session/open by @hawchou1995 in https://github.com/vastsa/PI-Desktop/pull/3087
> …

### [v0.25.2-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.2) _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> **What's Changed**
> * feat(webui): show the session context card on the LAN WebUI by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3069
> * feat(scheduled): allow reuse tasks to target an existing session by @Woesch-Nich in https://github.com/vastsa/PI-Desktop/pull/3023
> * ci(review): tune Pi review stage effort on DeepSeek by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3075
> * ci: bump actions/github-script from 8 to 9 by @dependabot[bot] in https://github.com/vastsa/PI-Desktop/pull/2990
> * fix(agent-runtime): count pending system updates before compaction by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3076
> …

### [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1)
<sub>2026-12-21 · 2d ago</sub>

> **What's Changed**
> * feat(ci): add stateful incremental and sharded PR reviews by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3010
> * fix(computer-use): judge elevation by integrity RID in list and bind by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3006
> * feat(file-manager): vendor pi.file-manager 0.14.0-pi.4 (upstream ffabf503) by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3016
> * fix(agent-runtime): count projected system updates before compaction by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3014
> * feat(scheduling): decouple async background Bash tasks and cross-turn subagents by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3012
> …

### [v0.25.1-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.3) _(pre-release)_
<sub>2026-12-21 · 2d ago</sub>

> **What's Changed**
> * chore(release): bundle File Manager 0.16.0 and prepare v0.25.1-beta.3 by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3068
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.25.1-beta.2...v0.25.1-beta.3

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Merge pull request #3157 from vastsa/fix/3153-cooperative-steering](https://github.com/vastsa/PI-Desktop/commit/43dadef31ae0c46e8abf5b392cf9e75b5c05a5eb) | vastsa |
| 2026-12-24 | [Merge main after landing request segments](https://github.com/vastsa/PI-Desktop/commit/e4d5ddc4ce976acbbb7d5fddf3abf43069e21741) | vastsa |
| 2026-12-24 | [Merge pull request #3156 from vastsa/fix/3151-request-segments](https://github.com/vastsa/PI-Desktop/commit/d9f228bdf5818e21387f55a03a3ef8a4259d5147) | vastsa |
| 2026-12-24 | [test(steering): accept skipped tool rows in run header contract](https://github.com/vastsa/PI-Desktop/commit/a6d53aa624b8381aa6d5d019d8dd9e1ab3c2c448) | vastsa |
| 2026-12-24 | [test(steering): integrate the chronological interruption check](https://github.com/vastsa/PI-Desktop/commit/8b41530129cc3575c4dcc2902f3306c403c7d3b3) | vastsa |
| 2026-12-24 | [test(chat): verify interrupted continuations in transcript order](https://github.com/vastsa/PI-Desktop/commit/35799ef927775ae329deea1d49646be9d93c9e6e) | vastsa |
| 2026-12-24 | [fix(steering): invalidate pending tool admissions without stopping work](https://github.com/vastsa/PI-Desktop/commit/a417ff9780e90cc5e123e2ee4eacd297b2fdf45a) | vastsa |
| 2026-12-24 | [fix(chat): preserve transcript boundaries across automatic continuations](https://github.com/vastsa/PI-Desktop/commit/b36c1179fe74de73508ad5c2186a2f5ffc7bfc68) | vastsa |
| 2026-12-24 | [Merge pull request #2849 from Linuxdazhao/perf/thread-scroll-mask](https://github.com/vastsa/PI-Desktop/commit/ca9eafaf974dd47222084687cdd528b643524fda) | vastsa |
| 2026-12-24 | [fix(chat): narrow transcript mask optimization to theme surfaces](https://github.com/vastsa/PI-Desktop/commit/663da977d64e0b6aae8a8de24ec82c14d80fad90) | Linuxdazhao |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
