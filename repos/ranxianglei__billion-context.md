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
| ⭐ **Stars** | 9.8k |
| 🍴 **Forks** | 783 |
| 🐞 **Open issues + PRs** | [2.4k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 117.4 MB |

## 📦 Recent releases

### [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219)
<sub>2026-12-06 · 21d ago</sub>

> **What's Changed**
> * [PR] kernel: Remove crush tool result rewriter (owner directive) — mark config keys as INERT, synchronously remove invariant- | kernel: 移除 crush 工具结果重写器（owner 指令）— 配置键 INERT 化，invariant-judge 豁免同步删除 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7966
> * [PR] ci: every PR must include a close/fix object, otherwise CI will always fail (two exemptions: release branches and the no | ci: 每个 PR 必须带 close/fix 对象否则 CI 一律失败（release 分支与 no-close-object 标志两个豁免） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7973
> * [PR] eg_debug: wire evidence table — one row per request (IN/OUT headers + upstream status/headers + id channels) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7976
> * [PR] Remove the auto image-shed — oversized frames draw the upstream's own verdict (#7693) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7916
> * [PR] fix(relay): record eg_debug responses with verbose logging off by @wkkstr in https://github.com/ranxianglei/billion-context/pull/7987
> …

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 27d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 29d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 1mo ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 1mo ago</sub>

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
| 2026-12-27 | [Merge pull request #9574 from ranxianglei/2026-12-27_9572-gate-coverage](https://github.com/ranxianglei/billion-context/commit/a1ced1cce320539540ad80c8ce7d953413780218) | ranxianglei |
| 2026-12-27 | [test(ws-delta): #9572 评审 minor 落地——注释精确化,回显/身体契约归 #9382 套件(零断言变化)](https://github.com/ranxianglei/billion-context/commit/6049013d473fe868549797c827703e54b6d01e49) | ranxianglei |
| 2026-12-27 | [test(ws-delta): #9572 egress 让位门禁的差分钉——OFF 腿阳性对照 + ON 腿让位/接管断言](https://github.com/ranxianglei/billion-context/commit/d50e167bb8587e6f7afce51326de775bd5d08644) | ranxianglei |
| 2026-12-27 | [Merge pull request #9562 from ranxianglei/2026-12-27_9559-scattered-r…](https://github.com/ranxianglei/billion-context/commit/8fddef101eca96e746dac4bbc85503a28e9f3172) | ranxianglei |
| 2026-12-27 | [Merge pull request #9571 from ranxianglei/2026-12-27_9533-res-rows-in…](https://github.com/ranxianglei/billion-context/commit/6aa4154d09a39ece7b9cae401f75a1abe16dbce1) | ranxianglei |
| 2026-12-27 | [docs(egress): correct #8841/#9533 comments per review](https://github.com/ranxianglei/billion-context/commit/301a38ca1fae593b92b259247f78ab949e20acb7) | ranxianglei |
| 2026-12-27 | [refactor(lane): #4804 锚定签名改为中立 LaneArgs 事实 + egress 门禁 (#9559)](https://github.com/ranxianglei/billion-context/commit/b6afd681d73f219614ae0746ef654b7065eca2dd) | ranxianglei |
| 2026-12-27 | [ci: 空提交重触发正文守卫(close-object-guard / model-report-guard 所需声明已补进 PR 正文)](https://github.com/ranxianglei/billion-context/commit/0850ff4fee0806b572cbc012e4e2981a66f66c1a) | ranxianglei |
| 2026-12-27 | [test(4079): pin the fuse duplication profile log line — the test name…](https://github.com/ranxianglei/billion-context/commit/c2c698099de868fdbeaef41d15333a9b29077024) | ranxianglei |
| 2026-12-27 | [fix(responses): 恢复 #4804 WS 增量续传的锚定前缀渲染;归因 3 个零散红并按各自裁定 pin (#9559)](https://github.com/ranxianglei/billion-context/commit/25c1599787d33a7148f166aa02712e8bbda1fb30) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
