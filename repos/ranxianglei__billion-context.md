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
| 🍴 **Forks** | 740 |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/ranxianglei/billion-context/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-08-06 |
| 📦 **Latest release** | [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 99.3 MB |

## 📦 Recent releases

### [v0.1.218](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.218)
<sub>2026-11-29 · 4d ago</sub>

> **Changes since v0.1.217**
> - docs: regenerate configuration.ja.md after the desc_ja typo fix (docs-sync drift, 402bdcfc8)
> - docs: fix ja typo + ko wmfast 5% contradiction (PR#7968 review)
> - release v0.1.218
> - docs: fix pluginFullResendWatermark default in config-reference seed (drift guard)
> - rollout: default pluginFullResendWatermark back to 0 (owner ruling 2026-11-29, #7960)
> …

### [v0.1.217](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.217)
<sub>2026-11-28 · 5d ago</sub>

> **What's Changed**
> * [PR] fix(diagnostics): register the attribution topic the banner already reports to by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7054
> * [PR] docs(clients): dsh-go host | docs(clients): dsh-go 宿主 by @OMSociety in https://github.com/ranxianglei/billion-context/pull/6592
> * [PR] fix: pi nudge debug view — strict fidelity, drop the appended example line by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6996
> * [PR] batch: 20 verified fixes from Afloat16's open PRs (verbatim cherry-picks, authorship preserved) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7074
> * [PR] fix(pi): declare every pi dispatch as the session's main conversation turn by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/7077
> …

### [v0.1.216](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.216)
<sub>2026-11-17 · 16d ago</sub>

> **What's Changed**
> * [PR] gate: two fixes — evidence file is now readable after the run completes + one retry added for the small-window round in  | gate 两个修复:跑完后证据文件能读了 + R 车道小窗口轮次加一次重试 by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6808
> * [PR] Gate performance overhaul: P/R lanes parallelized, wall clock 45 min → ~18 min | gate 性能改造:P/R 车道并行,墙钟 45min→~18min by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6810
> * [PR] chore(branch): land 20 single-purpose fixes as one history-preserving batch (wave 10) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6765
> * [PR] fix: pass Claude Code's MCP config as --mcp-config=<file> so it cannot eat the prompt by @MohammadErfan-Jabbari in https://github.com/ranxianglei/billion-context/pull/6524
> * [PR] fix: retry context overflow with measured output headroom by @zouzh22 in https://github.com/ranxianglei/billion-context/pull/6529
> …

### [v0.1.215](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.215)
<sub>2026-11-15 · 18d ago</sub>

> **What's Changed**
> * [PR] gate: fix upstream recorder leak causing real model gate deadlock (pipe inheritance) | gate: 修上游 recorder 泄漏导致真模型门禁卡死（管道继承） by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6671
> * [PR] chore(branch): land 40 single-purpose fixes as one history-preserving batch (wave 5) by @ranxianglei in https://github.com/ranxianglei/billion-context/pull/6677
> * [PR] fix: map search evidence offsets back to original Unicode text by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6494
> * [PR] fix: interpret cache-diff byte offsets in original text coordinates by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6496
> * [PR] fix: preserve null response bodies in the inline HTTP engine by @Afloat16 in https://github.com/ranxianglei/billion-context/pull/6502
> …

### [v0.1.214](https://github.com/ranxianglei/billion-context/releases/tag/v0.1.214)
<sub>2026-11-14 · 19d ago</sub>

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
| 2026-12-04 | [Merge pull request #8236 from ranxianglei/2026-12-04_install-version-…](https://github.com/ranxianglei/billion-context/commit/caf8583e43a7ce436a1b9e7342a5b632f9f27afb) | ranxianglei |
| 2026-12-04 | [chore: unused-exports gate — installSrcDir/BuildInfo 转模块私有](https://github.com/ranxianglei/billion-context/commit/23fd757018b03b8e31101fabe910056917268db2) | ranxianglei |
| 2026-12-04 | [feat: bili install 支持仓库 URL + 安装出处/构建时间全链路显示](https://github.com/ranxianglei/billion-context/commit/b51265a2f8c2d753ccf474cae466f2869d2b4d70) | ranxianglei |
| 2026-12-04 | [Merge pull request #8212 from ranxianglei/2026-12-03_fix-salvage-dup-…](https://github.com/ranxianglei/billion-context/commit/ebc859cbddb1cd6c13423aca8bca2aacd2ea6399) | ranxianglei |
| 2026-12-04 | [Merge pull request #8109 from ssakuh/2026-12-01_steady-state-cost](https://github.com/ranxianglei/billion-context/commit/7f78dc238d6f9341afb0110583b78744f3644c78) | ranxianglei |
| 2026-12-04 | [Merge pull request #8226 from ranxianglei/2026-12-04_fold-reconcile-a…](https://github.com/ranxianglei/billion-context/commit/860d0fc899f051929873f81cdf0b3b33fe1f1e88) | ranxianglei |
| 2026-12-04 | [Merge pull request #8024 from ranxianglei/2026-11-30_issue8016-defaul…](https://github.com/ranxianglei/billion-context/commit/57626d882868d38b6bb2411aff3c7e61ad302a62) | ranxianglei |
| 2026-12-04 | [Merge pull request #8020 from resec/2026-11-30_kernel-autosplit-span](https://github.com/ranxianglei/billion-context/commit/8c328697ef66daae5d80c955b03b11473ec3820f) | ranxianglei |
| 2026-12-04 | [Merge pull request #8005 from huaixv/2026-11-30_preserve-codex-notifi…](https://github.com/ranxianglei/billion-context/commit/ec2b6cac1b147f67540d2ed79682aabbec4ed049) | ranxianglei |
| 2026-12-04 | [Merge pull request #8233 from ranxianglei/2026-12-03_8208-dgate-false…](https://github.com/ranxianglei/billion-context/commit/311f22810967da86eaa2ba2fe4cbe1fd3d10825c) | ranxianglei |

[See all commits ↗](https://github.com/ranxianglei/billion-context/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ranxianglei/billion-context.git
```
