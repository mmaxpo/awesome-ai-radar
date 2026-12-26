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
| 🍴 **Forks** | 782 |
| 🐞 **Open issues + PRs** | [2.4k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 116.4 MB |

## 📦 Recent releases

### [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219)
<sub>2026-12-06 · 20d ago</sub>

> **What's Changed**
> * [PR] kernel: Remove crush tool result rewriter (owner directive) — mark config keys as INERT, synchronously remove invariant- | kernel: 移除 crush 工具结果重写器（owner 指令）— 配置键 INERT 化，invariant-judge 豁免同步删除 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7966
> * [PR] ci: every PR must include a close/fix object, otherwise CI will always fail (two exemptions: release branches and the no | ci: 每个 PR 必须带 close/fix 对象否则 CI 一律失败（release 分支与 no-close-object 标志两个豁免） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7973
> * [PR] eg_debug: wire evidence table — one row per request (IN/OUT headers + upstream status/headers + id channels) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7976
> * [PR] Remove the auto image-shed — oversized frames draw the upstream's own verdict (#7693) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7916
> * [PR] fix(relay): record eg_debug responses with verbose logging off by @wkkstr in https://github.com/ranxianglei/billion-context/pull/7987
> …

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 26d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 28d ago</sub>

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
| 2026-12-26 | [Merge pull request #9461 from ranxianglei/2026-12-26_lane-run-protect-ci](https://github.com/ranxianglei/billion-context/commit/601b1cf958caacb5a1e6426413e83bed02b23dff) | ranxianglei |
| 2026-12-26 | [Merge pull request #9449 from ranxianglei/fix/9440-fold-cache-reds](https://github.com/ranxianglei/billion-context/commit/9ba5cb9e83e1ca0ad19e7a507f1d6db6021fb8c6) | ranxianglei |
| 2026-12-26 | [chore(kernel): bump 0.0.245 -> 0.0.246 for the #2929 id dead-binding …](https://github.com/ranxianglei/billion-context/commit/accfa79c4c0ce88f98d241e6dc3b0d66947defd4) | ranxianglei |
| 2026-12-26 | [test: pin #2929 id dead-binding + review nits (#9440)](https://github.com/ranxianglei/billion-context/commit/d10b25a2de01a8a25e2dc0148a0f851075264eae) | ranxianglei |
| 2026-12-26 | [review fixes: harden lane-spine-guard, rename relay field to tailDelta](https://github.com/ranxianglei/billion-context/commit/d57ca37996bec549cc36fd718593c9d8d3f2d346) | ranxianglei |
| 2026-12-26 | [fix: repair fold/cache test suite (#9440) — root-fix #2929 id dead-bi…](https://github.com/ranxianglei/billion-context/commit/7a11ba0c30aedabfea4792439e5608b9fd30dbfd) | ranxianglei |
| 2026-12-26 | [Merge pull request #9458 from ranxianglei/fix/eg-claim-rebase-retire](https://github.com/ranxianglei/billion-context/commit/ae267a84fa332a20480c7dd0d9fd3d6d781ab694) | ranxianglei |
| 2026-12-26 | [CI: lane-spine-guard — enforce spine protocol/client neutrality (red …](https://github.com/ranxianglei/billion-context/commit/e6b6b4e3b2b1063cf5d10b70e744ed099a3d617c) | ranxianglei |
| 2026-12-26 | [lane spine: move protocol/client judgments into the adapter plugin layer](https://github.com/ranxianglei/billion-context/commit/cc4d3ef4f808c6c81ac6cbd88f77dba7993fac1d) | ranxianglei |
| 2026-12-26 | [Merge pull request #9450 from ranxianglei/2026-12-26_9437-preflight-f…](https://github.com/ranxianglei/billion-context/commit/c926c9bdca9108cafed0d89ea0f4777eaaa88b61) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
