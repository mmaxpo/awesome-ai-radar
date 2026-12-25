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
| ⭐ **Stars** | 9.7k |
| 🍴 **Forks** | 781 |
| 🐞 **Open issues + PRs** | [2.3k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 114.0 MB |

## 📦 Recent releases

### [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219)
<sub>2026-12-06 · 19d ago</sub>

> **What's Changed**
> * [PR] kernel: Remove crush tool result rewriter (owner directive) — mark config keys as INERT, synchronously remove invariant- | kernel: 移除 crush 工具结果重写器（owner 指令）— 配置键 INERT 化，invariant-judge 豁免同步删除 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7966
> * [PR] ci: every PR must include a close/fix object, otherwise CI will always fail (two exemptions: release branches and the no | ci: 每个 PR 必须带 close/fix 对象否则 CI 一律失败（release 分支与 no-close-object 标志两个豁免） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7973
> * [PR] eg_debug: wire evidence table — one row per request (IN/OUT headers + upstream status/headers + id channels) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7976
> * [PR] Remove the auto image-shed — oversized frames draw the upstream's own verdict (#7693) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7916
> * [PR] fix(relay): record eg_debug responses with verbose logging off by @wkkstr in https://github.com/ranxianglei/billion-context/pull/7987
> …

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 25d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 27d ago</sub>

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
| 2026-12-25 | [Merge pull request #9341 from ranxianglei/fix/9332-direct-state-restore](https://github.com/ranxianglei/billion-context/commit/c9a141b3c0e9bbdf369b98c987e9f559a4bb3bb7) | ranxianglei |
| 2026-12-25 | [Merge pull request #9351 from ranxianglei/fix/9335-midhistory-durable…](https://github.com/ranxianglei/billion-context/commit/b10e7080dee604af606f186c8355d6cdc15981fa) | ranxianglei |
| 2026-12-25 | [Merge pull request #9340 from ranxianglei/fix/9320-event-line-anchoring](https://github.com/ranxianglei/billion-context/commit/7f066d97a4585b3168b80025ef9481d5241c823d) | ranxianglei |
| 2026-12-25 | [Merge pull request #9337 from ranxianglei/2026-12-25_9336-nonstream-a…](https://github.com/ranxianglei/billion-context/commit/f9a8375af4e45ee19044a14594b9666592f5eab5) | ranxianglei |
| 2026-12-25 | [test(#7398): capture the teardown servers in consts so the close call…](https://github.com/ranxianglei/billion-context/commit/444b96591964b23715b6d75543c639f022cd4bb8) | ranxianglei |
| 2026-12-25 | [docs(#9332): finish the tsStamps re-derivation sweep — zh-CN twins, f…](https://github.com/ranxianglei/billion-context/commit/3976cb4bada7b6355a88a4d8d10575db00802764) | ranxianglei |
| 2026-12-25 | [docs(#9332): stop describing the deleted tsStamps derivation as curre…](https://github.com/ranxianglei/billion-context/commit/fffb96e6b0edba8fd6f48137b086aa3863bb2402) | ranxianglei |
| 2026-12-25 | [test(#9332): pin part-row stamp behavior; document the verifier noise…](https://github.com/ranxianglei/billion-context/commit/f5c06dcc82a87ce2db62f154088bc16357c6dc54) | ranxianglei |
| 2026-12-25 | [review 修正: #9335 — 补上复现测试的前提断言、XML 标签按仓库规则转义、订正注释并注明已知残余](https://github.com/ranxianglei/billion-context/commit/703c10d29011c828bf94d041d45d50d2efd2b1c8) | ranxianglei |
| 2026-12-25 | [fix(#9332): load restores runtime state directly — stop deriving tsSt…](https://github.com/ranxianglei/billion-context/commit/80dbae7dd0d7cfc54cb233156e2cc6d8656400fb) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
