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
| 🍴 **Forks** | 905 |
| 🐞 **Open issues + PRs** | [245](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 246.7 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.2-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.5) _(pre-release)_
<sub>2026-12-24 · today</sub>

> **What's Changed**
> * fix(i18n): describe shared sidecar OOM as runtime-wide interruption by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3136
> * fix(host-core): require a new report after a blocked completion by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3140
> * fix(transcript): keep upward wheel intent when scroll arrives late by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3139
> * fix(desktop): prevent dev React performance.measure OOM and guard sendToRenderer by @ZhouJ-sh in https://github.com/vastsa/PI-Desktop/pull/3138
> * fix(files): preserve Windows links and resolve deep chat references by @chengzhi-c in https://github.com/vastsa/PI-Desktop/pull/2819
> …

### [v0.25.2-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.4) _(pre-release)_
<sub>2026-12-24 · yesterday</sub>

> **What's Changed**
> * fix(goals): keep accepted continuations active when deadline cleanup fails by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2884
> * fix(work-panel): retain plan opens during file view initialization by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/3113
> * fix(desktop): avoid interruption warnings when quitting an idle app by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2892
> * fix(composer): stabilize runtime TTFT/TPS placeholder metrics by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3119
> * fix(runtime): unify request completion, queue admission and usage across automatic turns by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3115
> …

### [v0.25.2-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.3) _(pre-release)_
<sub>2026-12-23 · 2d ago</sub>

> **What's Changed**
> * fix(agent-runtime): send thought signature sentinel for unsigned Gemini 3+ tool calls by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3090
> * fix(file-manager): keep folder switching working after primary changes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3095
> * feat(projects): 支持跨项目共享副文件夹，保持主文件夹独占 by @ruanimal in https://github.com/vastsa/PI-Desktop/pull/2847
> * fix(host-core): cut transcripts without rewriting the kept prefix by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3092
> * fix(plugins): reveal main window for gesture session/open by @hawchou1995 in https://github.com/vastsa/PI-Desktop/pull/3087
> …

### [v0.25.2-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.2) _(pre-release)_
<sub>2026-12-22 · 3d ago</sub>

> **What's Changed**
> * feat(webui): show the session context card on the LAN WebUI by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3069
> * feat(scheduled): allow reuse tasks to target an existing session by @Woesch-Nich in https://github.com/vastsa/PI-Desktop/pull/3023
> * ci(review): tune Pi review stage effort on DeepSeek by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3075
> * ci: bump actions/github-script from 8 to 9 by @dependabot[bot] in https://github.com/vastsa/PI-Desktop/pull/2990
> * fix(agent-runtime): count pending system updates before compaction by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3076
> …

### [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1)
<sub>2026-12-21 · 3d ago</sub>

> **What's Changed**
> * feat(ci): add stateful incremental and sharded PR reviews by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3010
> * fix(computer-use): judge elevation by integrity RID in list and bind by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3006
> * feat(file-manager): vendor pi.file-manager 0.14.0-pi.4 (upstream ffabf503) by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3016
> * fix(agent-runtime): count projected system updates before compaction by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3014
> * feat(scheduling): decouple async background Bash tasks and cross-turn subagents by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3012
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Merge pull request #3185 from vastsa/fix/model-context-scrub-ui](https://github.com/vastsa/PI-Desktop/commit/b07a10221f0b3c6c3c38fc72dda4a5360920ffd9) | vastsa |
| 2026-12-25 | [fix(models): retry failed context scrub saves](https://github.com/vastsa/PI-Desktop/commit/f0987685d433ec33038e3e3d765882379f54746f) | vastsa |
| 2026-12-25 | [fix(models): stabilize composer context scrub UI and drag](https://github.com/vastsa/PI-Desktop/commit/663e04b8626d08314a9aee0310710c062be19abc) | v_wyxgwang |
| 2026-12-25 | [feat(models): adjust per-model context budgets from the composer (#3184)](https://github.com/vastsa/PI-Desktop/commit/f7905a9e6afd68322e34db88a366d27f4e9967af) | vastsa |
| 2026-12-25 | [docs(models): register the context preference decision](https://github.com/vastsa/PI-Desktop/commit/cb4cc8ae02780d9760e54fd121c1b47560d641a3) | vastsa |
| 2026-12-25 | [test(models): synchronize keyboard input with picker focus](https://github.com/vastsa/PI-Desktop/commit/2b172c2a56d4914fdacaac119f0bd331377bcf11) | vastsa |
| 2026-12-25 | [feat(models): adjust per-model context budgets from the composer](https://github.com/vastsa/PI-Desktop/commit/942969798f7cabbcbae5ffcb2220f42f658a2e31) | vastsa |
| 2026-12-25 | [Merge pull request #3134 from vastsa/pi/issue-3128-51491501995-1](https://github.com/vastsa/PI-Desktop/commit/759c30bbd9bad640272e0b530e042392b2779e5c) | vastsa |
| 2026-12-25 | [Merge remote-tracking branch 'origin/main' into pi/issue-3128-5149150…](https://github.com/vastsa/PI-Desktop/commit/3d26478db48100c835a1da017ad04ad1478aa58f) | github-actions[bot] |
| 2026-12-25 | [fix(work-panel): preserve explicit collapse across session switches](https://github.com/vastsa/PI-Desktop/commit/65d56d651af3f3ca6f12032d46456adb92ed4aca) | github-actions[bot] |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
