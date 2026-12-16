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
| 🐞 **Open issues + PRs** | [120](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 51% · Java 11% · Rust 9% · C# 8% · Go 8% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-14 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.1 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.6.0](https://github.com/NandhaKishorM/laya/releases/tag/v0.6.0)
<sub>2026-12-09 · 6d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.13...v0.6.0

### [v0.5.13](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.13)
<sub>2026-12-07 · 8d ago</sub>

> **What's Changed**
> * fix(verify): --record stamps the revision its hashes were measured at by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1607
> * fix(verify): --record refuses a moved sibling digest, not just moved weights by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1620
> * fix(java): label booleans true/false and plan only a two-boolean enum as a noul, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1621
> * fix(ts,java): unescape the JSON Pointer token in a local $ref, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1623
> * fix(ts,java): refuse an anyOf/oneOf whose members are not all object schemas, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1624
> …

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · 13d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · 13d ago</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 16d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [ci(go): staticcheck v0.8.2 for Go 1.27.5](https://github.com/NandhaKishorM/laya/commit/4f71f1ce525413573d9e3e83bbe7de76a05ae102) | NandhaKishorM |
| 2026-12-14 | [test(rust): expect the unreachable bucket warning #1674 added](https://github.com/NandhaKishorM/laya/commit/9360c25e0805a1d39b3b17ea99e7bfed2c39a41d) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1686 from xqnode/fix/ts-tokenizer-spread-overflow](https://github.com/NandhaKishorM/laya/commit/dda983c4b3e1016c933189db80d65964b1fd9077) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1685 from xqnode/fix/agno-remote-routing-hints](https://github.com/NandhaKishorM/laya/commit/eb875ab9b8f235e8d9b7c1ecfbc8c9a0e9647263) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1683 from GoldArowana/fix/ts-sparse-score-2436c47c](https://github.com/NandhaKishorM/laya/commit/55cf1109ad301ce1ab3f3473c56dc5c75821800f) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1682 from dante01yoon/claude/ts-lang-caseless-caps](https://github.com/NandhaKishorM/laya/commit/31de0c10840e3b4bedc7590a08682a99b86189d9) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1680 from dante01yoon/claude/ts-proto-key](https://github.com/NandhaKishorM/laya/commit/c7e73d09a8af1d43035224775a2a0c8f0cad129f) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1678 from dante01yoon/claude/ts-structured-empty-…](https://github.com/NandhaKishorM/laya/commit/b985a649a1adae15de267b6964727d83e94483b5) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1676 from mertkayacs/fix/go-1.27.5-stdlib-vuln](https://github.com/NandhaKishorM/laya/commit/04c9654564e487c0d76c78fcc72e9c1f3010e580) | NandhaKishorM |
| 2026-12-14 | [Merge pull request #1675 from GoldArowana/fix/router-contiguous-decim…](https://github.com/NandhaKishorM/laya/commit/6d9bc00b5a6604b81d1c4e6c0a762ed51b029109) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
