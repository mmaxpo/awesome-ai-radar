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
| 🐞 **Open issues + PRs** | [125](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 49% · Rust 12% · Java 10% · C# 10% · Go 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 26.8 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 11d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 13d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 18d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 18d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 20d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [test(dotnet): compare the router's null-state refusal with Python's r…](https://github.com/NandhaKishorM/laya/commit/9b405a99f7b0de710d5bb27ff2621a7f86ef7db6) | NandhaKishorM |
| 2026-12-19 | [fix(rust, dotnet): reconcile the merged 0.6.0 ports](https://github.com/NandhaKishorM/laya/commit/65c6f13de65086bfa944421af969b5ebe7d8619b) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1731 from kevin-gatimu/feat/rust-router-register](https://github.com/NandhaKishorM/laya/commit/1105d4f6ca071afbcf2ab8137ebbd60374819ad4) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1730 from kevin-gatimu/feat/dotnet-router-register](https://github.com/NandhaKishorM/laya/commit/f58a0d9266776f1d4b97830c30b370de806dd948) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1729 from kevin-gatimu/feat/rust-option-stability…](https://github.com/NandhaKishorM/laya/commit/510f3092a6db2a845b555f7b7787ffa0327011be) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1728 from kevin-gatimu/feat/dotnet-option-stabili…](https://github.com/NandhaKishorM/laya/commit/74e1d0ebb9a5f11d290366a55b4f6661f4c2f33e) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1727 from NandhaKishorM/dependabot/github_actions…](https://github.com/NandhaKishorM/laya/commit/62f285d7a23337dedfebdbcc50cc9171389164f3) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1726 from NandhaKishorM/dependabot/github_actions…](https://github.com/NandhaKishorM/laya/commit/f26f84bc9a8c80c40b696cdfe96565e6028b8035) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1725 from NandhaKishorM/dependabot/github_actions…](https://github.com/NandhaKishorM/laya/commit/b95dc7078745223bbe5687b8d42b15f3cf23db59) | NandhaKishorM |
| 2026-12-19 | [Merge pull request #1724 from NandhaKishorM/dependabot/pip/ruff-0.17.7](https://github.com/NandhaKishorM/laya/commit/64d49ae594da4e4fb611e6839ba5b6155cb60039) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
