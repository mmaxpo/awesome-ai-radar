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
| ⭐ **Stars** | 8.5k |
| 🍴 **Forks** | 846 |
| 🐞 **Open issues + PRs** | [302](https://github.com/vastsa/PI-Desktop/issues) |
| 💻 **Languages** | TypeScript 52% · JavaScript 28% · Rust 16% · CSS 3% |
| 📜 **License** | LGPL-3.0 |
| 🏷 **Topics** | `pi-desktop` `ai-agent` `coding-agent` `desktop-app` `electron` `global` `i18n` `local-first` `mcp` `pi-agent` `plugins` `react` `rust` `typescript` `pi` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2023-03-22 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 224.6 MB |
| 🌐 **Website** | https://www.aiuo.net |

## 📦 Recent releases

### [v0.25.0-beta.2](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.2) _(pre-release)_
<sub>2026-12-04 · 2d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> * fix(mcp): close the legacy fallback while its endpoint event is still in flight by @SeanLiu326 in https://github.com/vastsa/PI-Desktop/pull/2538
> …

### [v0.25.0-beta.1](https://github.com/vastsa/PI-Desktop/releases/tag/v0.25.0-beta.1) _(pre-release)_
<sub>2026-12-02 · 4d ago</sub>

> **What's Changed**
> * fix(lan-webui): follow Desktop tool permissions by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2703
> * fix(host-core): allow custom agent-permission modes to collaborate by @koeria in https://github.com/vastsa/PI-Desktop/pull/2669
> * fix(browser): replay page state when the toolbar attaches by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2712
> * feat(computer): add the Windows UI Automation backend by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2715
> **Full Changelog**: https://github.com/vastsa/PI-Desktop/compare/v0.24.0...v0.25.0-beta.1

### [v0.24.0](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0)
<sub>2026-12-01 · 4d ago</sub>

> **What's Changed**
> * fix(config-sync): merge entities absent from one side as implicit deletes by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2457
> * fix(chat): fork visible historical replies outside the live window by @koeria in https://github.com/vastsa/PI-Desktop/pull/2430
> * fix(runtime): explicitly disable Responses strict mode when unsupported by @jeffry88 in https://github.com/vastsa/PI-Desktop/pull/2454
> * fix(chrome): keep conversation actions clear of the work-panel toggle by @Linuxdazhao in https://github.com/vastsa/PI-Desktop/pull/2424
> * fix(composer): refresh context usage after compacting a failed turn by @Seraph-x in https://github.com/vastsa/PI-Desktop/pull/2412
> …

### [v0.24.0-beta.8](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.8) _(pre-release)_
<sub>2026-12-01 · 5d ago</sub>

> **What's Changed**
> * docs(e2e): name the Host-backed suites and the prewarm paths by @Tioit-Wang in https://github.com/vastsa/PI-Desktop/pull/2659
> * feat(lan-webui): open on a new conversation with a rail and drawer by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2686
> * feat(chat): redesign subagent and session context views by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2687
> * fix(settings): align model limit shortcuts with catalog specs by @vastsa in https://github.com/vastsa/PI-Desktop/pull/2688
> * feat(plugins): add sidebar plugin pages and view scope by @zszz3 in https://github.com/vastsa/PI-Desktop/pull/2650
> …

### [v0.24.0-beta.7](https://github.com/vastsa/PI-Desktop/releases/tag/v0.24.0-beta.7) _(pre-release)_
<sub>2026-11-29 · 6d ago</sub>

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
| 2026-12-06 | [Merge pull request #2751 from moyunliuyin/fix/config-sync-apply-bundl…](https://github.com/vastsa/PI-Desktop/commit/257e0ce1e6f45d8d2a5f2877e48629e33a9c0b28) | vastsa |
| 2026-12-06 | [Merge branch 'main' into fix/config-sync-apply-bundle-capture-o-n2](https://github.com/vastsa/PI-Desktop/commit/e61fc96c8ce98fe24c8162dfe396bed0c186a62b) | vastsa |
| 2026-12-06 | [Merge pull request #2515 from Abhiram-745/fix/fuzzy-highlight-offsets](https://github.com/vastsa/PI-Desktop/commit/ce1519ba6e2a7bcc4e580154d4d440d3bdf02fc4) | vastsa |
| 2026-12-06 | [Merge branch 'main' into fix/fuzzy-highlight-offsets](https://github.com/vastsa/PI-Desktop/commit/36d2d3f99737ddf0d3700f77ad7c51eb81fbdfff) | vastsa |
| 2026-12-06 | [Merge pull request #2534 from mybolide/fix/remote-project-group-rail](https://github.com/vastsa/PI-Desktop/commit/f44b7bfdf5dceede2b6ae7d2c06a933bb361d0e1) | vastsa |
| 2026-12-06 | [Merge branch 'main' into fix/remote-project-group-rail](https://github.com/vastsa/PI-Desktop/commit/29f27ca0f748dfd3c4916d14b88f42abb2c8b963) | vastsa |
| 2026-12-06 | [Merge pull request #2790 from skyler-developer/fix/remote-plan-artifa…](https://github.com/vastsa/PI-Desktop/commit/63c70fdbaca3b8fe4eadaed2e534e1cf0776a3f9) | vastsa |
| 2026-12-06 | [Merge remote-tracking branch 'origin/main' into review/pr-2751](https://github.com/vastsa/PI-Desktop/commit/326fcc4cf536fd4ed40f160653a55916524b7f87) | vastsa |
| 2026-12-06 | [test(host-core): move config-sync apply tests into their own module](https://github.com/vastsa/PI-Desktop/commit/3f8cbfbfba0745bea5f1dbec9a323b79f08871a9) | vastsa |
| 2026-12-06 | [Merge branch 'main' into fix/fuzzy-highlight-offsets](https://github.com/vastsa/PI-Desktop/commit/be03fc2115f744d0f7db33bbf7d23a6a73798669) | vastsa |

[See all commits ↗](https://github.com/vastsa/PI-Desktop/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vastsa/PI-Desktop.git
```
