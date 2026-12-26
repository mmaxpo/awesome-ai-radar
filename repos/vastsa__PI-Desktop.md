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
| 🍴 **Forks** | 909 |
| 🐞 **Open issues + PRs** | [245](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.2-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.6) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 245.0 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.2-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.6) _(pre-release)_
<sub>2026-12-25 · today</sub>

> **What's Changed**
> * fix(goals): recover manual resume when Agent Host is unavailable by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2891
> * fix(host-core): preserve the actual Bash stderr tail beyond capture limits by @caulif in https://github.com/vastsa/PI-Desktop/pull/3165
> * fix(google): prevent unsupported THINKING_LEVEL_MINIMAL on Gemini Pro models by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3171
> * fix(agent-runtime): stop retrying deterministic client request errors by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3169
> * perf(host-core): 限制 Read 和 Grep 为大文件生成行锚点标签时的内存占用 by @caulif in https://github.com/vastsa/PI-Desktop/pull/3182
> …

### [v0.25.2-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.5) _(pre-release)_
<sub>2026-12-24 · yesterday</sub>

> **What's Changed**
> * fix(i18n): describe shared sidecar OOM as runtime-wide interruption by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3136
> * fix(host-core): require a new report after a blocked completion by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/3140
> * fix(transcript): keep upward wheel intent when scroll arrives late by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3139
> * fix(desktop): prevent dev React performance.measure OOM and guard sendToRenderer by @ZhouJ-sh in https://github.com/vastsa/PI-Desktop/pull/3138
> * fix(files): preserve Windows links and resolve deep chat references by @chengzhi-c in https://github.com/vastsa/PI-Desktop/pull/2819
> …

### [v0.25.2-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.4) _(pre-release)_
<sub>2026-12-24 · 2d ago</sub>

> **What's Changed**
> * fix(goals): keep accepted continuations active when deadline cleanup fails by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2884
> * fix(work-panel): retain plan opens during file view initialization by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/3113
> * fix(desktop): avoid interruption warnings when quitting an idle app by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2892
> * fix(composer): stabilize runtime TTFT/TPS placeholder metrics by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3119
> * fix(runtime): unify request completion, queue admission and usage across automatic turns by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3115
> …

### [v0.25.2-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.3) _(pre-release)_
<sub>2026-12-23 · 3d ago</sub>

> **What's Changed**
> * fix(agent-runtime): send thought signature sentinel for unsigned Gemini 3+ tool calls by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3090
> * fix(file-manager): keep folder switching working after primary changes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3095
> * feat(projects): 支持跨项目共享副文件夹，保持主文件夹独占 by @ruanimal in https://github.com/vastsa/PI-Desktop/pull/2847
> * fix(host-core): cut transcripts without rewriting the kept prefix by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3092
> * fix(plugins): reveal main window for gesture session/open by @hawchou1995 in https://github.com/vastsa/PI-Desktop/pull/3087
> …

### [v0.25.2-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.2) _(pre-release)_
<sub>2026-12-22 · 4d ago</sub>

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
| 2026-12-26 | [Merge pull request #3193 from hobbescalvin414-tech/fix/local-image-fi…](https://github.com/vastsa/PI-Desktop/commit/daeb6ddb21b251070aa2278a9fbf0ad7871a3dda) | vastsa |
| 2026-12-26 | [Merge branch 'main' into fix/local-image-file-urls](https://github.com/vastsa/PI-Desktop/commit/8464d9df997135a9f4c4c5b6b52d2db76f9d3848) | vastsa |
| 2026-12-26 | [Merge pull request #3176 from XingLiu0923/fix/gemini-tool-schema-requ…](https://github.com/vastsa/PI-Desktop/commit/0d08e7cf7f20112d3ec0d480ada3c09f2bba6ca1) | vastsa |
| 2026-12-26 | [Merge branch 'main' into fix/gemini-tool-schema-required-ref-loops](https://github.com/vastsa/PI-Desktop/commit/63a3d18b83cc7f0e65a85ec586aad8541b326d81) | vastsa |
| 2026-12-26 | [fix(chat): preserve local file URL images in assistant replies](https://github.com/vastsa/PI-Desktop/commit/5787054cae7943077e725914d8c01f752f5b057d) | hid12301689 |
| 2026-12-26 | [Merge pull request #3188 from hobbescalvin414-tech/fix/copy-final-answer](https://github.com/vastsa/PI-Desktop/commit/fa3ede25527159e936c261171c87870a10c52783) | vastsa |
| 2026-12-26 | [fix(agent-runtime): relax required-only $ref loops in Google tool sch…](https://github.com/vastsa/PI-Desktop/commit/e6e4ad4e1e690e793739cbd54158df8f87564977) | XingLiu0923 |
| 2026-12-26 | [Merge branch 'main' into fix/copy-final-answer](https://github.com/vastsa/PI-Desktop/commit/05855d6eabc94215189df9517bc5ce560df761e3) | vastsa |
| 2026-12-26 | [Merge pull request #3173 from YankongLi/fix/ssh-multi-device-host-reuse](https://github.com/vastsa/PI-Desktop/commit/19b0c77b0fbfcbeb0dfcc097019c06ef981153fd) | vastsa |
| 2026-12-26 | [Merge branch 'main' into fix/copy-final-answer](https://github.com/vastsa/PI-Desktop/commit/6313eaad11d25cc3bc433cf43960547277b06f52) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
