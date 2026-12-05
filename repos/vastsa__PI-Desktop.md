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
| 🍴 **Forks** | 845 |
| 🐞 **Open issues + PRs** | [319](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 52% · JavaScript 28% · Rust 16% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 224.2 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · yesterday</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 3d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 3d ago</sub>

> **What's Changed**
> * fix(config-sync): merge entities absent from one side as implicit deletes by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2457
> * fix(chat): fork visible historical replies outside the live window by @koeria in https://github.com/vastsa/PI-Desktop/pull/2430
> * fix(runtime): explicitly disable Responses strict mode when unsupported by @jeffry88 in https://github.com/vastsa/PI-Desktop/pull/2454
> * fix(chrome): keep conversation actions clear of the work-panel toggle by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2424
> * fix(composer): refresh context usage after compacting a failed turn by @Seraph-x in https://github.com/vastsa/PI-Desktop/pull/2412
> …

### [v0.24.0-beta.8](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.8) _(pre-release)_
<sub>2026-12-01 · 4d ago</sub>

> **What's Changed**
> * docs(e2e): name the Host-backed suites and the prewarm paths by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2659
> * feat(lan-webui): open on a new conversation with a rail and drawer by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2686
> * feat(chat): redesign subagent and session context views by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2687
> * fix(settings): align model limit shortcuts with catalog specs by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2688
> * feat(plugins): add sidebar plugin pages and view scope by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2650
> …

### [v0.24.0-beta.7](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.7) _(pre-release)_
<sub>2026-11-29 · 5d ago</sub>

> **What's Changed**
> * fix(outbox): preserve rejected appends across quarantine interruptions by @ZedingZhang in https://github.com/vastsa/PI-Desktop/pull/2625
> * fix(desktop): make the tasks badge and rows mirror live work by @skyler-developer in https://github.com/vastsa/PI-Desktop/pull/2634
> * fix(chat): right-align Arabic assistant replies with logical text-align by @koeria in https://github.com/vastsa/PI-Desktop/pull/2639
> * fix(session): keep running native Pi turns stoppable after reload by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2578
> * fix(plan): allow revision requests from the pending composer by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2581
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [Merge pull request #2788 from vastsa/perf/streaming-lag](https://github.com/vastsa/PI-Desktop/commit/1ef1e6b879e30c2ec1d06ab80eaaca749bada21a) | vastsa |
| 2026-12-05 | [perf(lan-webui): re-read Desktop's conversation only after WebUI turns](https://github.com/vastsa/PI-Desktop/commit/f51cf6d3777c68dbeeb1f4cbf319af7327835340) | vastsa |
| 2026-12-05 | [perf(chat): keep the session context off the streaming path](https://github.com/vastsa/PI-Desktop/commit/588805d32ee49ac686e90736b3e5c69a1184da8c) | vastsa |
| 2026-12-05 | [Merge pull request #2240 from zszz3/feat/browser-mute](https://github.com/vastsa/PI-Desktop/commit/7d9d781ab8fd3dae70145a2346041b547a859d6a) | vastsa |
| 2026-12-05 | [fix(browser): keep tab mute in the bundled toolbar](https://github.com/vastsa/PI-Desktop/commit/b98b47154280e651eda0b650bda29e9bdeebf917) | vastsa |
| 2026-12-05 | [chore(browser): integrate the pull request with current main](https://github.com/vastsa/PI-Desktop/commit/bc83e97bab8f92d8470281e82fa7f84afe7969ba) | vastsa |
| 2026-12-05 | [Merge pull request #2763 from SeanLiu326/fix/relocation-capability-ke…](https://github.com/vastsa/PI-Desktop/commit/6df2f35b25509bdab6d19a189707ddd89cf32e16) | vastsa |
| 2026-12-05 | [Merge branch 'main' into fix/relocation-capability-key-windows](https://github.com/vastsa/PI-Desktop/commit/ea8f0c6428148a67fd9aa39bdf014d2ad1d31d8d) | SeanLiu326 |
| 2026-12-05 | [Merge pull request #2761 from SeanLiu326/fix/remote-tool-permission-w…](https://github.com/vastsa/PI-Desktop/commit/093f975d45640cec43ada68892d3678a9d8f8ce6) | vastsa |
| 2026-12-05 | [Merge remote-tracking branch 'origin/main' into fix/relocation-capabi…](https://github.com/vastsa/PI-Desktop/commit/8dbe8ebc9ff0379fbf645f7a1a1c03a0ac5deb45) | SeanLiu326 |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
