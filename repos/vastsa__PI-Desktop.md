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
| ⭐ **Stars** | 8.6k |
| 🍴 **Forks** | 875 |
| 🐞 **Open issues + PRs** | [316](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 51% · JavaScript 29% · Rust 15% · CSS 3% · HTML 2% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 235.6 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0)
<sub>2026-12-19 · today</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.5](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.5) _(pre-release)_
<sub>2026-12-17 · yesterday</sub>

> **What's Changed**
> * fix(host-core): bound provider tool-call ids separately in file batches by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2873
> * fix(agent-runtime): accept built-in Agent prompt overrides by @13250323479 in https://github.com/vastsa/PI-Desktop/pull/2839
> * fix(goals): continue a resumed goal whose run no turn holds by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2877
> * perf(desktop): enable macOS CADisplayLink and avoid scroll reflows by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2869
> * fix(file-manager): render Markdown previews with GFM by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2863
> …

### [v0.25.0-beta.4](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.4) _(pre-release)_
<sub>2026-12-12 · 7d ago</sub>

> **What's Changed**
> * feat(desktop): split typography into interface, reply, and code axes by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2850
> * feat(transcript): size the thinking excerpt to the row by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2851
> * fix(composer): show TTFT before TPS sampling by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2852
> * chore(triage): let triage own the type label by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2854
> * chore(skills): bundle analysis and release card workflows by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2858
> …

### [v0.25.0-beta.3](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.3) _(pre-release)_
<sub>2026-12-09 · 9d ago</sub>

> **What's Changed**
> * fix: drop echoed results from hosted web_search_call replay by @koeria in https://github.com/vastsa/PI-Desktop/pull/2755
> * fix(chrome): cover the strip between the conversation topbar and window controls by @koeria in https://github.com/vastsa/PI-Desktop/pull/2765
> * fix(mcp): let user headers override the built-in protocol version by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2769
> * test(desktop): stabilize git-timeout and remote MCP timing tests by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2777
> * feat(transcript): show batched thinking excerpts by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2773
> …

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 15d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Merge pull request #3010 from vastsa/feat/stateful-pi-pr-review](https://github.com/vastsa/PI-Desktop/commit/9b1ee51a0091ca35b2ff7de0f24ad290ae2ffad3) | vastsa |
| 2026-12-19 | [fix(ci): balance shard merging by line weight and prioritize producti…](https://github.com/vastsa/PI-Desktop/commit/cbfaa4245c9c9b0152a1b83274137930e800fe78) | vastsa |
| 2026-12-19 | [feat(ci): add stateful incremental and sharded PR reviews](https://github.com/vastsa/PI-Desktop/commit/7cbc50fc753312b8fbaa16c3e8b9a533894a57ad) | vastsa |
| 2026-12-19 | [Merge pull request #3007 from vastsa/chore/release-0.25.0](https://github.com/vastsa/PI-Desktop/commit/845b165c3deaa61f5b6233cb1be46995bb57e76a) | vastsa |
| 2026-12-19 | [chore(release): v0.25.0](https://github.com/vastsa/PI-Desktop/commit/5dae6ce0a585bd4bc12dc60df06f13feab7de957) | vastsa |
| 2026-12-19 | [feat(sidebar): default Recent to five rows and hide the resting divider](https://github.com/vastsa/PI-Desktop/commit/7f2d236333a5fcdb213556297a896b379200d3f6) | vastsa |
| 2026-12-19 | [feat(sidebar): resizable, remembered Recent sessions section](https://github.com/vastsa/PI-Desktop/commit/b02fbb4aa925148f6238fae8a5077d191c3f4415) | vastsa |
| 2026-12-18 | [Merge pull request #2772 from jeffry88/feat/chat-model-hot-switch](https://github.com/vastsa/PI-Desktop/commit/1312fa325a68e3cc87e42a4231fa26dfe23e2c96) | vastsa |
| 2026-12-18 | [docs(plugins): define usage turn model as the admission model](https://github.com/vastsa/PI-Desktop/commit/26757b5416e2a20424879c8866b4bb788552a2df) | vastsa |
| 2026-12-18 | [fix(chat): keep idle model picks generic and show running picks at once](https://github.com/vastsa/PI-Desktop/commit/e8bf45f09fb4e85f975d8f9a2b58b859103b233d) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
