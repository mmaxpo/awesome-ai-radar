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
| 🍴 **Forks** | 900 |
| 🐞 **Open issues + PRs** | [285](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 246.8 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.2-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.3) _(pre-release)_
<sub>2026-12-23 · today</sub>

> **What's Changed**
> * fix(agent-runtime): send thought signature sentinel for unsigned Gemini 3+ tool calls by @XingLiu0923 in https://github.com/vastsa/PI-Desktop/pull/3090
> * fix(file-manager): keep folder switching working after primary changes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3095
> * feat(projects): 支持跨项目共享副文件夹，保持主文件夹独占 by @ruanimal in https://github.com/vastsa/PI-Desktop/pull/2847
> * fix(host-core): cut transcripts without rewriting the kept prefix by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3092
> * fix(plugins): reveal main window for gesture session/open by @hawchou1995 in https://github.com/vastsa/PI-Desktop/pull/3087
> …

### [v0.25.2-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.2-beta.2) _(pre-release)_
<sub>2026-12-22 · yesterday</sub>

> **What's Changed**
> * feat(webui): show the session context card on the LAN WebUI by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3069
> * feat(scheduled): allow reuse tasks to target an existing session by @Woesch-Nich in https://github.com/vastsa/PI-Desktop/pull/3023
> * ci(review): tune Pi review stage effort on DeepSeek by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3075
> * ci: bump actions/github-script from 8 to 9 by @dependabot[bot] in https://github.com/vastsa/PI-Desktop/pull/2990
> * fix(agent-runtime): count pending system updates before compaction by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/3076
> …

### [v0.25.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1)
<sub>2026-12-21 · yesterday</sub>

> **What's Changed**
> * feat(ci): add stateful incremental and sharded PR reviews by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3010
> * fix(computer-use): judge elevation by integrity RID in list and bind by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3006
> * feat(file-manager): vendor pi.file-manager 0.14.0-pi.4 (upstream ffabf503) by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3016
> * fix(agent-runtime): count projected system updates before compaction by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3014
> * feat(scheduling): decouple async background Bash tasks and cross-turn subagents by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3012
> …

### [v0.25.1-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.3) _(pre-release)_
<sub>2026-12-21 · yesterday</sub>

> **What's Changed**
> * chore(release): bundle File Manager 0.16.0 and prepare v0.25.1-beta.3 by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3068
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.25.1-beta.2...v0.25.1-beta.3

### [v0.25.1-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.2) _(pre-release)_
<sub>2026-12-21 · 2d ago</sub>

> **What's Changed**
> * fix(desktop): resolve catalog-sourced model limits on the send path by @Qingfeng-233 in https://github.com/vastsa/PI-Desktop/pull/3027
> * fix(lan-webui): keep the composer pinned above Safari's keyboard by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3025
> * fix(desktop): make reply typography reach the reply surfaces by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3029
> * fix(chat): stop disclosure reading syncs from queuing idle updates by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2989
> * fix(background-tasks): order tasks newest-first by start time by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3031
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Merge pull request #2892 from Linuxdazhao/codex/skip-idle-quit-dialog](https://github.com/vastsa/PI-Desktop/commit/7f7f50691ccbb77f946e08d9fee54c9c0d6644df) | vastsa |
| 2026-12-23 | [Merge branch 'main' into codex/skip-idle-quit-dialog](https://github.com/vastsa/PI-Desktop/commit/1034acb701399651bce3d12abbf4baa7ebfcebb7) | vastsa |
| 2026-12-23 | [fix(chat): keep linked code paths inline with surrounding prose](https://github.com/vastsa/PI-Desktop/commit/6f9d837cbc7342c1357d8738ea1041d79134f561) | vastsa |
| 2026-12-23 | [fix(desktop): protect outstanding subagent work during Quit](https://github.com/vastsa/PI-Desktop/commit/38050dfb4247f99d0c791d9bd30e87ce01238484) | Linuxdazhao |
| 2026-12-23 | [Merge pull request #3113 from 13250323479/fix/retain-initial-plan-open](https://github.com/vastsa/PI-Desktop/commit/551789f13ae18aedfd0b44cd28ee4472c256cab8) | vastsa |
| 2026-12-23 | [fix(work-panel): retain plan opens during file view initialization](https://github.com/vastsa/PI-Desktop/commit/d0836afdb6cf30f713fb1f8970d3cbc5a38d3a97) | wayne |
| 2026-12-23 | [test(desktop): bind quit continuation regression to explicit debounce](https://github.com/vastsa/PI-Desktop/commit/fea247cb67b0c7df50d62f7db7d035ab32b1eef0) | Linuxdazhao |
| 2026-12-23 | [Merge pull request #2884 from Linuxdazhao/codex/goal-deadline-after-d…](https://github.com/vastsa/PI-Desktop/commit/6f236c728537444af565e5a9fc220e8175cac6eb) | vastsa |
| 2026-12-23 | [Merge remote-tracking branch 'origin/main' into review/automation-288…](https://github.com/vastsa/PI-Desktop/commit/ebbef90155ea78c2724b0b7b4e80efa91b22d2c7) | vastsa |
| 2026-12-23 | [Merge pull request #3109 from vastsa/chore/release-0.25.2-beta.3](https://github.com/vastsa/PI-Desktop/commit/3a6fedd80460e3b834913171626d41b251a16297) | Tioit-Wang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
