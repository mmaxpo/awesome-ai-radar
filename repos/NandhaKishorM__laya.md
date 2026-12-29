# NandhaKishorM/laya

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NandhaKishorM/laya)

> Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router that picks the right checkpoint per request.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Fast one-pass decision engine: yes/no, choice and score over any text, 100+ languages |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 36.6k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [124](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 48% · Rust 12% · Java 11% · C# 10% · TypeScript 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.7.1](https://github.com/NandhaKishorM/laya/releases/tag/v0.7.1) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 27.4 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.7.1](https://github.com/NandhaKishorM/laya/releases/tag/v0.7.1)
<sub>2026-12-29 · today</sub>

> **What's Changed**
> * fix(agno): forward task and lang_guess to remote decisions by @xqnode in https://github.com/NandhaKishorM/laya/pull/1685
> * feat(dotnet): language detection diagnostics and the batch sort report by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1634
> * feat(rust): language detection diagnostics and the batch sort report by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1635
> * feat(dotnet): prediction hooks on the engine by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1636
> * feat(rust): prediction hooks on the engine by @kevin-gatimu in https://github.com/NandhaKishorM/laya/pull/1637
> …

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 19d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 21d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 26d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 26d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [chore(release): laya 0.7.1](https://github.com/NandhaKishorM/laya/commit/ea0e4d3c9a319372534542f9f66cae4b3a1a23c9) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1782 from GoldArowana/fix/shortlist-cache-f32-b02…](https://github.com/NandhaKishorM/laya/commit/e7d4dfdef93b4db9d86e520c56e4da86a76b9f6f) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1781 from GoldArowana/fix/batch-confidence-types-…](https://github.com/NandhaKishorM/laya/commit/97523d73297c01633a7cb38951ee53bb34fbd8ce) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1780 from xinpingzh/fix/ts-router-load-lifecycle](https://github.com/NandhaKishorM/laya/commit/b43cc3e20a82bbaaf96dc5bdd68bf4501d2eb9f9) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1779 from PerryLink/fix/vega-expected-score-1757](https://github.com/NandhaKishorM/laya/commit/00093e4b090ba7f774fc2f13bf46de73b4c26f7b) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1778 from PerryLink/fix/java-router-predict-budgets](https://github.com/NandhaKishorM/laya/commit/ebdc3f661b61f3600225a9edffae20664fbc2e33) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1777 from xqnode/fix/ts-router-decide-batch-call-…](https://github.com/NandhaKishorM/laya/commit/528dfc423414ff502ce1266ce5e0004f36bcd6ec) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1774 from dante01yoon/claude/java-agent-config-py…](https://github.com/NandhaKishorM/laya/commit/318db694f7ff4d603bb7fff0f2851e563da11cef) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1772 from dante01yoon/claude/java-calibration-box…](https://github.com/NandhaKishorM/laya/commit/c6a62848c163029cbc370a8922ef7cdb3ee40af5) | NandhaKishorM |
| 2026-12-26 | [Merge pull request #1770 from dante01yoon/claude/java-confidence-gate…](https://github.com/NandhaKishorM/laya/commit/fe63333c27356777c782cb559583d4cf15c46930) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
