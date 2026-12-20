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
| 🐞 **Open issues + PRs** | [319](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 50% · JavaScript 30% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 235.9 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.1-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.1-beta.1) _(pre-release)_
<sub>2026-12-19 · today</sub>

> **What's Changed**
> * feat(ci): add stateful incremental and sharded PR reviews by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3010
> * fix(computer-use): judge elevation by integrity RID in list and bind by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/3006
> * feat(file-manager): vendor pi.file-manager 0.14.0-pi.4 (upstream ffabf503) by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3016
> * fix(agent-runtime): count projected system updates before compaction by @gentlelius in https://github.com/vastsa/PI-Desktop/pull/3014
> * feat(scheduling): decouple async background Bash tasks and cross-turn subagents by @vastsa in https://github.com/vastsa/PI-Desktop/pull/3012
> …

### [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0)
<sub>2026-12-19 · yesterday</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.5) _(pre-release)_
<sub>2026-12-17 · 2d ago</sub>

> **What's Changed**
> * fix(host-core): bound provider tool-call ids separately in file batches by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2873
> * fix(agent-runtime): accept built-in Agent prompt overrides by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/2839
> * fix(goals): continue a resumed goal whose run no turn holds by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2877
> * perf(desktop): enable macOS CADisplayLink and avoid scroll reflows by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2869
> * fix(file-manager): render Markdown previews with GFM by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2863
> …

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · 8d ago</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 10d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [Merge pull request #3015 from zszz3/perf/transcript-window-cap](https://github.com/vastsa/PI-Desktop/commit/e764d10231ac6fd7f5a61a554332ee36482a9bd5) | vastsa |
| 2026-12-20 | [Merge current main and PR 3015 for validation](https://github.com/vastsa/PI-Desktop/commit/8392be35771ed815ca90ef422de26daea571f796) | vastsa |
| 2026-12-20 | [Merge pull request #3036 from vastsa/fix/background-polling-handoff](https://github.com/vastsa/PI-Desktop/commit/0aa034267c8c6944c73965283c6e68b397e35de2) | Tioit-Wang |
| 2026-12-20 | [fix(agent-runtime): yield repeated status checks to background delivery](https://github.com/vastsa/PI-Desktop/commit/d5bfd962ba9320d88d7b24795d0bb76193fa8453) | vastsa |
| 2026-12-20 | [Merge pull request #2971 from skyler-developer/fix/composer-transform…](https://github.com/vastsa/PI-Desktop/commit/2e9e651f0cddda415229d52d92a86f740dd809e5) | vastsa |
| 2026-12-20 | [Merge branch 'main' into fix/composer-transform-spinner-centering](https://github.com/vastsa/PI-Desktop/commit/11ce67bb1b4ccf9c26c34e04b18a4bd444e5172d) | vastsa |
| 2026-12-20 | [Merge pull request #3031 from vastsa/fix/background-task-newest-order](https://github.com/vastsa/PI-Desktop/commit/bece11bd004d52bd4d7b5d562cdacf3b93b9f1b7) | vastsa |
| 2026-12-20 | [Merge branch 'main' into fix/background-task-newest-order](https://github.com/vastsa/PI-Desktop/commit/c855bf0265eb82e3c895abc8f1c0887deb407e55) | vastsa |
| 2026-12-20 | [Merge pull request #2989 from zszz3/fix/disclosure-reading-noop-updates](https://github.com/vastsa/PI-Desktop/commit/2f2a7817ad3452c98cf5451f4b58069852996e79) | vastsa |
| 2026-12-20 | [Merge pull request #3029 from vastsa/fix/typography-axes-effective](https://github.com/vastsa/PI-Desktop/commit/b01cf8fe8e73af47862a20cf8e999330dc990df9) | Tioit-Wang |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
