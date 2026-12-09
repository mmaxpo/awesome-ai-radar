# ranxianglei/billion-context

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ranxianglei/billion-context)

> A context-compression plugin for month-long single sessions (billions of tokens)  and small context windows (a 100K context is enough), billion-context is all you need .

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Context-compression plugin for long coding-agent sessions |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 9.2k |
| 🍴 **Forks** | 747 |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 102.3 MB |

## 📦 Recent releases

### [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219)
<sub>2026-12-06 · 3d ago</sub>

> **What's Changed**
> * [PR] kernel: Remove crush tool result rewriter (owner directive) — mark config keys as INERT, synchronously remove invariant- | kernel: 移除 crush 工具结果重写器（owner 指令）— 配置键 INERT 化，invariant-judge 豁免同步删除 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7966
> * [PR] ci: every PR must include a close/fix object, otherwise CI will always fail (two exemptions: release branches and the no | ci: 每个 PR 必须带 close/fix 对象否则 CI 一律失败（release 分支与 no-close-object 标志两个豁免） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7973
> * [PR] eg_debug: wire evidence table — one row per request (IN/OUT headers + upstream status/headers + id channels) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7976
> * [PR] Remove the auto image-shed — oversized frames draw the upstream's own verdict (#7693) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7916
> * [PR] fix(relay): record eg_debug responses with verbose logging off by @wkkstr in https://github.com/ranxianglei/billion-context/pull/7987
> …

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 10d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 11d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 22d ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 24d ago</sub>

> **What's Changed**
> * [PR] gate: fix upstream recorder leak causing real model gate deadlock (pipe inheritance) | gate: 修上游 recorder 泄漏导致真模型门禁卡死（管道继承） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6671
> * [PR] chore(branch): land 40 single-purpose fixes as one history-preserving batch (wave 5) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6677
> * [PR] fix: map search evidence offsets back to original Unicode text by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6494
> * [PR] fix: interpret cache-diff byte offsets in original text coordinates by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6496
> * [PR] fix: preserve null response bodies in the inline HTTP engine by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6502
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Merge pull request #8468 from ranxianglei/2026-12-09_changelog-turn-a…](https://github.com/ranxianglei/billion-context/commit/9e0e7afc21cbf43bf5bf91fcd75c656689c09ec0) | ranxianglei |
| 2026-12-09 | [docs: correct the turn-aligned CHANGELOG entry — 17 test cases, not 13](https://github.com/ranxianglei/billion-context/commit/1c2062358a0ab70c645e811b241870f521738048) | opencode-agent |
| 2026-12-09 | [Merge pull request #8434 from ranxianglei/2026-12-08_turn-aligned-com…](https://github.com/ranxianglei/billion-context/commit/1e0fe8984e6932bb198699c8d3631fa8ad946513) | ranxianglei |
| 2026-12-08 | [Merge pull request #8452 from ranxianglei/2026-12-09_egress-hid-hard-…](https://github.com/ranxianglei/billion-context/commit/936a5ada214652b1db1bd44ebe7a8038eeb3215b) | ranxianglei |
| 2026-12-08 | [egress 平面开启时,自生成的 h_ 内容哈希 ID 进入 egress_flow 写入 → 整个请求直接 400 报错,不再有任何豁…](https://github.com/ranxianglei/billion-context/commit/3da8707ea76aa93177287e0a311c87f6226a59a3) | ranxianglei |
| 2026-12-08 | [Merge pull request #8440 from ranxianglei/2026-12-08_pi-8402-pin-stal…](https://github.com/ranxianglei/billion-context/commit/20f9d21979498e504d9a476ac5a1c7223417b7b7) | ranxianglei |
| 2026-12-08 | [Merge pull request #8442 from ranxianglei/2026-12-08_pi-8439-residue-…](https://github.com/ranxianglei/billion-context/commit/3fdd660ac5c9c77e1b71b5138608120c4eadcc3a) | ranxianglei |
| 2026-12-08 | [test(pin): P5 regression — stale-skips-ledger keeps the ledger contin…](https://github.com/ranxianglei/billion-context/commit/47c87d72438a28cb29c79350b01caa90de704360) | ranxianglei |
| 2026-12-08 | [test(egress): #8439 residue warn-once dedup assertion; doctrine + fau…](https://github.com/ranxianglei/billion-context/commit/dd24cb16c4618ec21ba443df3526c510ac5e5485) | ranxianglei |
| 2026-12-08 | [gate: forward GATE_TURN_ALIGNED to the container's fast A/B/U lanes (…](https://github.com/ranxianglei/billion-context/commit/5b91865716ae49feb15c754ebdd83d986e410fd9) | opencode-agent |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
