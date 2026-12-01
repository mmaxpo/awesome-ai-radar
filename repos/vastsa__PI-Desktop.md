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
| ⭐ **Stars** | 8.4k |
| 🍴 **Forks** | 842 |
| 🐞 **Open issues + PRs** | [301](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 52% · JavaScript 28% · Rust 15% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 223.4 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · today</sub>

> **What's Changed**
> * fix(config-sync): merge entities absent from one side as implicit deletes by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2457
> * fix(chat): fork visible historical replies outside the live window by @koeria in https://github.com/vastsa/PI-Desktop/pull/2430
> * fix(runtime): explicitly disable Responses strict mode when unsupported by @jeffry88 in https://github.com/vastsa/PI-Desktop/pull/2454
> * fix(chrome): keep conversation actions clear of the work-panel toggle by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2424
> * fix(composer): refresh context usage after compacting a failed turn by @Seraph-x in https://github.com/vastsa/PI-Desktop/pull/2412
> …

### [v0.24.0-beta.8](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.8) _(pre-release)_
<sub>2026-12-01 · today</sub>

> **What's Changed**
> * docs(e2e): name the Host-backed suites and the prewarm paths by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2659
> * feat(lan-webui): open on a new conversation with a rail and drawer by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2686
> * feat(chat): redesign subagent and session context views by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2687
> * fix(settings): align model limit shortcuts with catalog specs by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2688
> * feat(plugins): add sidebar plugin pages and view scope by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2650
> …

### [v0.24.0-beta.7](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.7) _(pre-release)_
<sub>2026-11-29 · 2d ago</sub>

> **What's Changed**
> * fix(outbox): preserve rejected appends across quarantine interruptions by @ZedingZhang in https://github.com/vastsa/PI-Desktop/pull/2625
> * fix(desktop): make the tasks badge and rows mirror live work by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2634
> * fix(chat): right-align Arabic assistant replies with logical text-align by @koeria in https://github.com/vastsa/PI-Desktop/pull/2639
> * fix(session): keep running native Pi turns stoppable after reload by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2578
> * fix(plan): allow revision requests from the pending composer by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2581
> …

### [v0.24.0-beta.6](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.6) _(pre-release)_
<sub>2026-11-27 · 4d ago</sub>

> **What's Changed**
> * feat(chat): fold long prompts and reflow subagent messages by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2606
> * feat(work-panel): retain the File Manager tab across project sessions by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2608
> * fix(tools): deny .npmrc in the workspace credential denylist by @DeryFerd in https://github.com/vastsa/PI-Desktop/pull/2619
> * fix(audit): redact cookie, credential, and private-key audit keys by @DeryFerd in https://github.com/vastsa/PI-Desktop/pull/2620
> * feat(desktop): add a phone-friendly LAN WebUI companion by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2623
> …

### [v0.24.0-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.5) _(pre-release)_
<sub>2026-11-25 · 6d ago</sub>

> **What's Changed**
> * fix(transcript): fold finished groups as the turn moves on by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2585
> * feat(chat): align subagent tabs with the conversation display by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2587
> * chore(release): integrate beta.3 into main by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2590
> * chore(release): prepare v0.24.0-beta.4 by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2591
> * fix(composer): keep an empty last line without a phantom character by @G1oow in https://github.com/vastsa/PI-Desktop/pull/2589
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Merge pull request #2703 from vastsa/fix/webui-permission-parity](https://github.com/vastsa/PI-Desktop/commit/c2662c9ed74e612cede0f0c3a341d87ee5deff4d) | vastsa |
| 2026-12-01 | [fix(lan-webui): follow Desktop tool permissions](https://github.com/vastsa/PI-Desktop/commit/96fbecbad43c39d028f7da03d5a8a17df8366269) | vastsa |
| 2026-12-01 | [Merge pull request #2700 from vastsa/chore/release-0.24.0](https://github.com/vastsa/PI-Desktop/commit/516814bf519994b2677bc2addbdd9fb93fa51e18) | vastsa |
| 2026-12-01 | [fix(models): preserve retired Sonnet relay metadata](https://github.com/vastsa/PI-Desktop/commit/c9593ef785d92a750ea55a31b14e326549a2cb21) | vastsa |
| 2026-12-01 | [chore(release): v0.24.0](https://github.com/vastsa/PI-Desktop/commit/97a88459b4cbd94e79ba4a981a7048015aaae82a) | vastsa |
| 2026-12-01 | [fix(host): preserve token counts across usage replays (#2693)](https://github.com/vastsa/PI-Desktop/commit/21222d191f6e883ddd96ea2f9070b8c9b434fe0b) | Linuxdazhao |
| 2026-12-01 | [Merge pull request #2695 from vastsa/fix/session-context-card-style](https://github.com/vastsa/PI-Desktop/commit/c721cd115322ccdcd01a4f3fa39fabccf8af4cbb) | vastsa |
| 2026-12-01 | [Merge remote-tracking branch 'origin/main' into fix/session-context-c…](https://github.com/vastsa/PI-Desktop/commit/f2b0b89c2ed784337ae0b8716c4dc1d0b5ce06e4) | vastsa |
| 2026-12-01 | [fix(lan-webui): center the compose mascot on phones](https://github.com/vastsa/PI-Desktop/commit/6780200fd3396c9455edc09eff0b3f1db8b09fe1) | vastsa |
| 2026-12-01 | [feat(chat): float the session context card as a frosted layer](https://github.com/vastsa/PI-Desktop/commit/1825620d5adf953574230da4d85396db808da0de) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
