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
| ⭐ **Stars** | 8.9k |
| 🍴 **Forks** | 724 |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 98.9 MB |

## 📦 Recent releases

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 2d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 3d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 14d ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 16d ago</sub>

> **What's Changed**
> * [PR] gate: fix upstream recorder leak causing real model gate deadlock (pipe inheritance) | gate: 修上游 recorder 泄漏导致真模型门禁卡死（管道继承） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6671
> * [PR] chore(branch): land 40 single-purpose fixes as one history-preserving batch (wave 5) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6677
> * [PR] fix: map search evidence offsets back to original Unicode text by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6494
> * [PR] fix: interpret cache-diff byte offsets in original text coordinates by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6496
> * [PR] fix: preserve null response bodies in the inline HTTP engine by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6502
> …

### [v0.1.214](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.214)
<sub>2026-11-14 · 17d ago</sub>

> **What's Changed**
> * [PR] docs: clarify that top-level modelContextLimit / ACP_MODEL_CONTEXT_LIMIT are a last-resort window fallback (#5908) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/5909
> * [PR] docs: How-it-works SVG diagrams (en/zh) replacing the ASCII box by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/5916
> * [PR] Review follow-ups: 429 throttle saturation/scope guardrails, media-refs carry-forward filter, oversize-refusal messages that say what to do, doc typo by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/5905
> * [PR] docs: Minor Documentation Fixes, Part 4 — 6 pure documentation/disclosure fixes bundled for review | docs: 文档小修合集第四辑 —— 6 件纯文档/披露类小修合并送审 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/5918
> * [PR] fix(dsh): dsh lane minor fixes batch #5 — activation & other tool registration + liveness log wording | fix(dsh): dsh 车道小修合集第五辑 —— 激活等工具注册 + 存活日志措辞 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/5921
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Merge pull request #7983 from ranxianglei/2026-11-30_plugin-envelope](https://github.com/ranxianglei/billion-context/commit/c4eab2ea20bfa5395841808a089b74c586174083) | ranxianglei |
| 2026-12-01 | [Merge pull request #8067 from ranxianglei/2026-12-01_legacy-pin-ns-jump](https://github.com/ranxianglei/billion-context/commit/8e24d0ba430ca46c3e9d419d505e7476cd088f72) | ranxianglei |
| 2026-12-01 | [test: gate lane E — check-semantics fixes that take the run to 24/24 …](https://github.com/ranxianglei/billion-context/commit/0beef562ea0b3d7f7bf8f3d1811b83ff10d2b8bc) | ranxianglei |
| 2026-12-01 | [fix: envelope v5 field regressions from the real-pi task run (P4)](https://github.com/ranxianglei/billion-context/commit/79a7395b425cc641b30435710d4cbb02be76ec28) | ranxianglei |
| 2026-12-01 | [feat: envelope v5 — wire-message entries, element ids, livelock escap…](https://github.com/ranxianglei/billion-context/commit/3565f0f2a2e0c0d1345ec429b8448778dc2fcd54) | ranxianglei |
| 2026-12-01 | [fix: close leaked SQLite handles in the 7884 gate test before rimraf …](https://github.com/ranxianglei/billion-context/commit/4e74b8bc4e2fc833a8c32f7ee61c2436e3a13979) | ci-check |
| 2026-12-01 | [fix: egress-usage table-set test misses the renamed egress_debug table](https://github.com/ranxianglei/billion-context/commit/56fd624b4ff6e12ea8b783f480d95421f123834f) | ci-check |
| 2026-12-01 | [fix: cap the envelope-client lastSent map (lost in the minimal-body m…](https://github.com/ranxianglei/billion-context/commit/0276fe73457474193079c081d52c8513da4915ce) | ci-check |
| 2026-12-01 | [fix: egress envelope gate — client stamps only when the server acts; …](https://github.com/ranxianglei/billion-context/commit/d9df7ba6ca1d5b6fccc6e175533eca601a399bc4) | ranxianglei |
| 2026-12-01 | [test: fix the two windows-22 shard-5 flakes (envelope e2e cleanup, tw…](https://github.com/ranxianglei/billion-context/commit/1009f6c4c61ddcd1690570c369f9f761e03f4d38) | ci-check |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
