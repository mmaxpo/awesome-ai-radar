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
| ⭐ **Stars** | 9.0k |
| 🍴 **Forks** | 734 |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 100.0 MB |

## 📦 Recent releases

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 3d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 4d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 15d ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 17d ago</sub>

> **What's Changed**
> * [PR] gate: fix upstream recorder leak causing real model gate deadlock (pipe inheritance) | gate: 修上游 recorder 泄漏导致真模型门禁卡死（管道继承） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6671
> * [PR] chore(branch): land 40 single-purpose fixes as one history-preserving batch (wave 5) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6677
> * [PR] fix: map search evidence offsets back to original Unicode text by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6494
> * [PR] fix: interpret cache-diff byte offsets in original text coordinates by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6496
> * [PR] fix: preserve null response bodies in the inline HTTP engine by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6502
> …

### [v0.1.214](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.214)
<sub>2026-11-14 · 18d ago</sub>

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
| 2026-12-03 | [Merge pull request #8155 from ranxianglei/2026-12-02_hot-band-tier-ta…](https://github.com/ranxianglei/billion-context/commit/5d7dbbd3c5fee9cc755091cbe9e539e42724e764) | ranxianglei |
| 2026-12-03 | [kernel: #8153 bump acp-kernel to 0.0.220 (master moved to 0.0.219 via…](https://github.com/ranxianglei/billion-context/commit/eb98b006ad11a7b66ee3431a177fab71ef63a91e) | ranxianglei |
| 2026-12-03 | [test: #8153 pin the egress-ON interaction — the line-form stub hits t…](https://github.com/ranxianglei/billion-context/commit/80439f59ad027fab0da7c84cb9780f72066d1a06) | ranxianglei |
| 2026-12-03 | [kernel: #8153 never stub the args of a signed compress call (#8122 in…](https://github.com/ranxianglei/billion-context/commit/5acf8555d93d0b42aecf581b0ce6c94c404dbb13) | ranxianglei |
| 2026-12-03 | [kernel: #8153 escalation band reuses the existing tier-2 emergency wo…](https://github.com/ranxianglei/billion-context/commit/4d8e875fe182c7d15b980855b08b20d9c38144d1) | ranxianglei |
| 2026-12-03 | [test: #8153 fix the live-block pointer assertion to read the parsed s…](https://github.com/ranxianglei/billion-context/commit/507ae8ab87263a97753ae0da68dd0f9a69fab4e9) | ci-check |
| 2026-12-03 | [test: #8153 re-pin the issue2155 and #2366 B tests to the band basis](https://github.com/ranxianglei/billion-context/commit/463e43ae5da386a8c28e9f9ac285fa19d8675e3b) | ci-check |
| 2026-12-03 | [kernel: #8153 review round — validateConfig guard for bandBaseLimit, …](https://github.com/ranxianglei/billion-context/commit/617189f318420431f267cec49fe7ee3e7e6db73c) | ranxianglei |
| 2026-12-03 | [kernel: #8153 honor the #8082 claim-uniqueness invariant in the stale…](https://github.com/ranxianglei/billion-context/commit/60a8fa6149bbec951569c5be3a25f4602c2cd942) | ranxianglei |
| 2026-12-03 | [fix: #8153 stop the output-headroom reservation from pulling the nudg…](https://github.com/ranxianglei/billion-context/commit/29d551c1b677aeba6ff11f71a39d45e092485496) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
