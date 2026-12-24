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
| ⭐ **Stars** | 36.5k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [124](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 48% · Rust 11% · Java 11% · C# 10% · TypeScript 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-22 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 26.8 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 14d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 16d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 21d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 21d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 23d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [README: a simpler laya architecture animation](https://github.com/NandhaKishorM/laya/commit/94d7f2cbfff46b796ca8bd487179f02a952cd4dd) | NandhaKishorM |
| 2026-12-22 | [laya-cpp: lang_detect.json has 107 rows since #1747](https://github.com/NandhaKishorM/laya/commit/a4d46ef68406cf183af3c7824a3b2191bc5f9a66) | NandhaKishorM |
| 2026-12-22 | [laya-ts: skip the structured.json rows past 2^53 that #1741 added](https://github.com/NandhaKishorM/laya/commit/f6c626569943e77d8d7109134888640211789723) | NandhaKishorM |
| 2026-12-22 | [laya-java: option_stability.json as #1737 and #1739 recorded it under…](https://github.com/NandhaKishorM/laya/commit/6393eb3c1b67f80d7ad5e2090661639fa35b9738) | NandhaKishorM |
| 2026-12-22 | [README: animate how laya itself decides](https://github.com/NandhaKishorM/laya/commit/19521e9c7667c70fbd847af0773afaf152c98fe5) | NandhaKishorM |
| 2026-12-22 | [Ignore the SHA-256 digests gitleaks reads as keys in the revision-pro…](https://github.com/NandhaKishorM/laya/commit/017aaeccf50f8d7cc7fba3af1288655a36447bc3) | NandhaKishorM |
| 2026-12-22 | [Merge pull request #1755 from bujishx/validate-shortlist-shape](https://github.com/NandhaKishorM/laya/commit/c71bed874a4f2972b89e0bf48ac34d4733ae2b76) | NandhaKishorM |
| 2026-12-22 | [Merge pull request #1753 from kevin-gatimu/ci/parity-speedup](https://github.com/NandhaKishorM/laya/commit/1cfb90d145d334a192ec3bcc07ce47aedd3a606c) | NandhaKishorM |
| 2026-12-22 | [Merge pull request #1752 from arcusbuilds/perf/resident-16bit-weights](https://github.com/NandhaKishorM/laya/commit/fdb97a192df49f8368c3d98483785ac6b35f4e62) | NandhaKishorM |
| 2026-12-22 | [Merge pull request #1751 from kevin-gatimu/fix/ts-predict-batch-error…](https://github.com/NandhaKishorM/laya/commit/3899a0bc2832e21424f7c4936e142a2f48e79702) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
