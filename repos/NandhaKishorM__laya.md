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
| ⭐ **Stars** | 36.4k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [134](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 51% · Java 10% · Rust 9% · C# 8% · Go 8% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-18 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.4 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 9d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 11d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 16d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 16d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 18d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [test(ts): read the bucket warning from the re-recorded probes](https://github.com/NandhaKishorM/laya/commit/8b752e8c84b4a53e35fb8e6b41887921c36572ad) | NandhaKishorM |
| 2026-12-18 | [test: run the trace check only where torch.jit.trace exists](https://github.com/NandhaKishorM/laya/commit/1ff9d881d5f97e32b74d1f8c73133d1b3d661a58) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1697 from PerryLink/fix/structured-unreadable-pay…](https://github.com/NandhaKishorM/laya/commit/ef2f35253bb09534ad4fc54960bd21f244b08f35) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1695 from dante01yoon/claude/ts-choice-label-text](https://github.com/NandhaKishorM/laya/commit/b155d584942d0e2f0ad2e8ed8825ea8f14c7bff4) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1693 from xinpingzh/fix/vega-drop-stale-export-ca…](https://github.com/NandhaKishorM/laya/commit/24021ac7b1ac77be94d2e1fa7675902e105538b9) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1692 from xinpingzh/fix/vega-snapshot-serving-policy](https://github.com/NandhaKishorM/laya/commit/92ca12fdfa8ab63bf43ce101b6381479e1b02b30) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1691 from PerryLink/fix/go-temperature-bucket-war…](https://github.com/NandhaKishorM/laya/commit/5e6c9dfa42471cc6bb6a5302c4ebcd21d0419c0e) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1690 from kevin-gatimu/fix/dotnet-routing-goldens…](https://github.com/NandhaKishorM/laya/commit/1ff4fe9d006f105f903b62dc3bed2ad3229bf06e) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1689 from GoldArowana/fix/ts-temperature-warnings…](https://github.com/NandhaKishorM/laya/commit/057df64e0a44c9fb96bb07f7e9edd3a54e9cb385) | NandhaKishorM |
| 2026-12-18 | [Merge pull request #1688 from arcusbuilds/perf/head-packed-qkv](https://github.com/NandhaKishorM/laya/commit/ea30682d45838248f1f7a0912cb1b538a95f6ba3) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
