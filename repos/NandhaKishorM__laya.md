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
| ⭐ **Stars** | 36.2k |
| 🍴 **Forks** | 3.2k |
| 🐞 **Open issues + PRs** | [119](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 52% · Java 11% · Go 8% · Rust 7% · C# 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-12-02 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 22.9 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.5.12](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.12)
<sub>2026-12-02 · yesterday</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.11...v0.5.12

### [v0.5.11](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.11)
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> * fix(agent): read the checkpoint config and calibration as utf-8-sig by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1612
> * fix(onnx): a misspelled option_layout reads as a bad config by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1614
> * fix(load): refuse the torch-only options alongside backend="onnx" by @AlKor13 in https://github.com/NandhaKishorM/laya/pull/1615
> * fix(vega): refuse classic-only options instead of dropping them by @rodrigol1976 in https://github.com/NandhaKishorM/laya/pull/1619
> * fix(ts): an empty probabilities object has no option-count bucket, as Python does by @leninworld in https://github.com/NandhaKishorM/laya/pull/1545
> …

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · 3d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

### [v0.5.9](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.9)
<sub>2026-11-30 · 3d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.8...v0.5.9

### [v0.5.8](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.8)
<sub>2026-11-30 · 3d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.7...v0.5.8

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [release: 0.5.12, one line on the lab behind laya](https://github.com/NandhaKishorM/laya/commit/a105ae3e720666d8b75907ce2e77576344829718) | NandhaKishorM |
| 2026-12-02 | [Remove the company website and commercial offers from the README and …](https://github.com/NandhaKishorM/laya/commit/36c02c423ed03d0f7dfd85e5d365bbb849360661) | NandhaKishorM |
| 2026-12-02 | [release: 0.5.11 (63 PRs: load() refuses dropped options, schema answe…](https://github.com/NandhaKishorM/laya/commit/6d2c61d733e7df67a80d6dfe8d949da220b4c3fd) | NandhaKishorM |
| 2026-12-02 | [tests: re-cite Agent._decode_answers, which this pass's load() fixes …](https://github.com/NandhaKishorM/laya/commit/87639a2c6c2bb14053719eab6a29fa2eefb795b5) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1619 from rodrigol1976/entrega/laya-lote1-2026-11-30](https://github.com/NandhaKishorM/laya/commit/8c966df4455a9f061bb52913db6aaa910813c88c) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1617 from AlKor13/fix/onnx-context-manager-and-repr](https://github.com/NandhaKishorM/laya/commit/73b40634cb746ad75f60d767dda959dc9317b244) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1616 from AlKor13/fix/load-onnx-path-needs-the-on…](https://github.com/NandhaKishorM/laya/commit/1d8e9406191eba421af2a375bed85a32ddac62e6) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1615 from AlKor13/fix/load-refuses-torch-only-opt…](https://github.com/NandhaKishorM/laya/commit/1878aaf1a26e2397492125fe82333aff8b12f076) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1614 from AlKor13/fix/onnx-option-layout-message](https://github.com/NandhaKishorM/laya/commit/73210622e44628da101eb8381c41213caa985070) | NandhaKishorM |
| 2026-12-02 | [Merge pull request #1613 from AlKor13/fix/router-vega-repo-for-explic…](https://github.com/NandhaKishorM/laya/commit/78a98b532a2b1c28e5f17522e3fea79738ecacaa) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
