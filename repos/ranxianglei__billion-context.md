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
| ⭐ **Stars** | 9.1k |
| 🍴 **Forks** | 746 |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 102.5 MB |

## 📦 Recent releases

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 6d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 7d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 18d ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 20d ago</sub>

> **What's Changed**
> * [PR] gate: fix upstream recorder leak causing real model gate deadlock (pipe inheritance) | gate: 修上游 recorder 泄漏导致真模型门禁卡死（管道继承） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6671
> * [PR] chore(branch): land 40 single-purpose fixes as one history-preserving batch (wave 5) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6677
> * [PR] fix: map search evidence offsets back to original Unicode text by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6494
> * [PR] fix: interpret cache-diff byte offsets in original text coordinates by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6496
> * [PR] fix: preserve null response bodies in the inline HTTP engine by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6502
> …

### [v0.1.214](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.214)
<sub>2026-11-14 · 21d ago</sub>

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
| 2026-12-05 | [Merge pull request #8209 from lalitjeevanrao/2026-12-03_8206-orphaned…](https://github.com/ranxianglei/billion-context/commit/2e2b30a846c85b67d3f2e00dac299b17f141ad51) | ranxianglei |
| 2026-12-05 | [Merge pull request #8112 from Galiverking/2026-12-01_dsh-deepseek-ant…](https://github.com/ranxianglei/billion-context/commit/f32e0aabcba23691944037b636299248bee353c5) | ranxianglei |
| 2026-12-05 | [Merge pull request #8309 from ranxianglei/2026-12-05_8239-freeze-asyn…](https://github.com/ranxianglei/billion-context/commit/002f281e31dba9bf7483bcf011ae45ea82965ac2) | ranxianglei |
| 2026-12-05 | [fix: freeze the async persistence view before SQL awaits (#8239)](https://github.com/ranxianglei/billion-context/commit/ee8e37573424a9fc4bc208701e2a348eae600dc5) | opencode-agent |
| 2026-12-05 | [Merge pull request #8284 from ranxianglei/2026-12-05_client-session-i…](https://github.com/ranxianglei/billion-context/commit/4025742cbfca65bfb716ca0480501bba2c658e69) | ranxianglei |
| 2026-12-05 | [Merge pull request #8148 from tcflying/2026-12-02_opencode-8146-inves…](https://github.com/ranxianglei/billion-context/commit/3180b32dac2967d1339ee08b298aed5388b4348f) | ranxianglei |
| 2026-12-05 | [Merge pull request #8102 from ranxianglei/2026-12-02_h6-egdebug-body-…](https://github.com/ranxianglei/billion-context/commit/c54e878b327dc83faee803eae5b0bb638f3bb313) | ranxianglei |
| 2026-12-05 | [Merge pull request #8250 from ranxianglei/2026-12-04_8215-autovac-zero](https://github.com/ranxianglei/billion-context/commit/011d81bb972bebccc97eadfbe4dee9dcc22d4713) | ranxianglei |
| 2026-12-05 | [Merge pull request #8220 from ranxianglei/2026-12-04_7979-repair-wal-…](https://github.com/ranxianglei/billion-context/commit/775c8630a1fae1c42a807611efbc1397ca081ab3) | ranxianglei |
| 2026-12-05 | [Merge pull request #8008 from ranxianglei/2026-11-30_attach-external-…](https://github.com/ranxianglei/billion-context/commit/80844af3f9371855a127c9e2ca939540f4482c49) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
