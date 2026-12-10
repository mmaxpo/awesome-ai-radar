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
| ⭐ **Stars** | 36.3k |
| 🍴 **Forks** | 3.2k |
| 🐞 **Open issues + PRs** | [135](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 53% · Java 11% · Go 8% · Rust 7% · C# 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-09 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.2 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · yesterday</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 3d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 8d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 8d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 10d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [release: 0.6.0, the English encoder is the default again, and fitted …](https://github.com/NandhaKishorM/laya/commit/a3f64e75e727179cb1ea330ccc73d1ce7325c174) | NandhaKishorM |
| 2026-12-07 | [release: 0.5.13 (11 PRs: vega noul fit and stability hook, CLI refuse…](https://github.com/NandhaKishorM/laya/commit/f6b464f360431181f65564fb7018865f37d8e8d6) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1624 from dante01yoon/claude/anyof-boolean-branch](https://github.com/NandhaKishorM/laya/commit/544734f64e9aa192750ee76bf68cb8a8344631b1) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1633 from rodrigol1976/entrega/laya-lo25-2026-12-06](https://github.com/NandhaKishorM/laya/commit/3eac190ff2280132cbf9352107cd3e6b9408cc4b) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1632 from Sinfinal/fix/cli-reject-batch-with-media](https://github.com/NandhaKishorM/laya/commit/9c1f1d5421e73ed285db334c00b6c9bb2e75dceb) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1631 from Sinfinal/fix/ts-structured-omit-empty-a…](https://github.com/NandhaKishorM/laya/commit/e2fa79c07cf9424a373e84ea16d5f4e0a988f495) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1630 from NandhaKishorM/dependabot/github_actions…](https://github.com/NandhaKishorM/laya/commit/736fde324af1d088369912806cd813ec0236ee15) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1629 from NandhaKishorM/dependabot/npm_and_yarn/l…](https://github.com/NandhaKishorM/laya/commit/ed1d6487336b633b4fdb9bf043b4ec69e58138e7) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1628 from nurlanmnn-open-source/fix-stability-hoo…](https://github.com/NandhaKishorM/laya/commit/caf0b442772ff68995b2ee48786a93e05522a054) | NandhaKishorM |
| 2026-12-07 | [Merge pull request #1627 from nurlanmnn-open-source/fix-vega-fit-inli…](https://github.com/NandhaKishorM/laya/commit/7dbefba16d4fac8d2023cff30091c5ece48ce2dd) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
