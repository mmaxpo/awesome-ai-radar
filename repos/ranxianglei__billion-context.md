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
| ⭐ **Stars** | 9.6k |
| 🍴 **Forks** | 774 |
| 🐞 **Open issues + PRs** | [2.2k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 111.3 MB |

## 📦 Recent releases

### [v0.1.219](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.219)
<sub>2026-12-06 · 16d ago</sub>

> **What's Changed**
> * [PR] kernel: Remove crush tool result rewriter (owner directive) — mark config keys as INERT, synchronously remove invariant- | kernel: 移除 crush 工具结果重写器（owner 指令）— 配置键 INERT 化，invariant-judge 豁免同步删除 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7966
> * [PR] ci: every PR must include a close/fix object, otherwise CI will always fail (two exemptions: release branches and the no | ci: 每个 PR 必须带 close/fix 对象否则 CI 一律失败（release 分支与 no-close-object 标志两个豁免） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7973
> * [PR] eg_debug: wire evidence table — one row per request (IN/OUT headers + upstream status/headers + id channels) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7976
> * [PR] Remove the auto image-shed — oversized frames draw the upstream's own verdict (#7693) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7916
> * [PR] fix(relay): record eg_debug responses with verbose logging off by @wkkstr in https://github.com/ranxianglei/billion-context/pull/7987
> …

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 22d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 24d ago</sub>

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
| 2026-12-22 | [Merge pull request #9106 from ranxianglei/2026-12-22_9103-egress-skip…](https://github.com/ranxianglei/billion-context/commit/9f34c07c5ddfbf42343d6a36b4376e1644526485) | ranxianglei |
| 2026-12-22 | [fix(egress): log the #9103 preflight skip once per session per process](https://github.com/ranxianglei/billion-context/commit/8bc2a3a5f8afab8353d4f0bb1579d9833c232e42) | ranxianglei |
| 2026-12-22 | [fix(egress): skip the preflight fold gate on egress-ledger sessions (…](https://github.com/ranxianglei/billion-context/commit/aadf3ff0e1e7a9f5ea7dfb94b94d59faeda30d33) | ranxianglei |
| 2026-12-22 | [Merge pull request #9082 from ranxianglei/2026-12-22_egress-client-en…](https://github.com/ranxianglei/billion-context/commit/18db09518d130daad4b25e204b8c125209bb057d) | ranxianglei |
| 2026-12-22 | [ci: re-trigger (gate-stub-cells CB cell hit a transient 502 acp-proxy…](https://github.com/ranxianglei/billion-context/commit/6448efa6ad6499f4ef9f8c026aac57c5715d300f) | ranxianglei |
| 2026-12-22 | [ci: re-run guards after PR body declarations (no-close-object + model…](https://github.com/ranxianglei/billion-context/commit/7e5234c40791fae506c356b3c8bd9d0e75836d28) | ranxianglei |
| 2026-12-22 | [fix(egress): review round — per-request truncate permit, compaction-e…](https://github.com/ranxianglei/billion-context/commit/479daa2e5637bcf03c11905ac4d7411e78f23062) | ranxianglei |
| 2026-12-22 | [fix(pi): conversation identity rides wire mode — registration-failed …](https://github.com/ranxianglei/billion-context/commit/a49bbe554b4a3bd03c993f63c1d95fd688a8b7c9) | ranxianglei |
| 2026-12-22 | [fix(omp): the envelope cut is wire-agnostic; drop the test's @ts-noch…](https://github.com/ranxianglei/billion-context/commit/4a4343ae56fb0f73cd1b62f059184ce2081a1468) | ranxianglei |
| 2026-12-22 | [fix(egress): unify client envelope truncation — omp via the fetch-lay…](https://github.com/ranxianglei/billion-context/commit/75b46e3a1050af0985775dca314e556049ced72d) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
