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
| ⭐ **Stars** | 36.1k |
| 🍴 **Forks** | 3.2k |
| 🐞 **Open issues + PRs** | [174](https://github.com/NandhaKishorM/laya/issues) |
| 💻 **Languages** | Python 52% · Java 11% · Go 8% · Rust 7% · C# 7% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `calibration` `classification` `decision-model` `huggingface` `jev` `modernbert` `multilingual` `nlp` `python` `pytorch` `routing` `typed-decisions` `zero-shot` |
| 🕒 **Last activity** | 2026-11-30 (yesterday) |
| 📅 **Created** | 2026-09-18 |
| 📦 **Latest release** | [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 22.5 MB |
| 🌐 **Website** | https://huggingface.co/convaiinnovations/laya |

## 📦 Recent releases

### [v0.5.10](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.10)
<sub>2026-11-30 · yesterday</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.9...v0.5.10

### [v0.5.9](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.9)
<sub>2026-11-30 · yesterday</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.8...v0.5.9

### [v0.5.8](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.8)
<sub>2026-11-30 · yesterday</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.7...v0.5.8

### [v0.5.7](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.7)
<sub>2026-11-29 · 2d ago</sub>

> **Full Changelog**: https://github.com/NandhaKishorM/laya/compare/v0.5.6...v0.5.7

### [v0.5.6](https://github.com/NandhaKishorM/laya/releases/tag/v0.5.6)
<sub>2026-11-27 · 4d ago</sub>

> **What's Changed**
> * fix(ts): resolve local $defs refs so pydantic Enum fields become choices, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1531
> * fix(ts): refuse a ctx.skip() whose result count breaks the contract, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1532
> * fix(ts): Router.unload fires onEvict for the checkpoints it frees, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1533
> * fix(ts): accept a list of onPredictStart/onPredictEnd callables, as Python does by @dante01yoon in https://github.com/NandhaKishorM/laya/pull/1534
> * research: vega accuracy against evidence position at fixed document length by @Parswanadh in https://github.com/NandhaKishorM/laya/pull/1538
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [release: 0.5.10 (README: continuous learning at embedding.in, above t…](https://github.com/NandhaKishorM/laya/commit/e799f059b37deb8ea58a9f3232d0047cbb8915a8) | NandhaKishorM |
| 2026-11-30 | [release: 0.5.9 (README: vega, the decision engine that keeps learning…](https://github.com/NandhaKishorM/laya/commit/e5ca59decc4f04ddc7148bd46814b84931b7605f) | NandhaKishorM |
| 2026-11-30 | [release: 0.5.8 (nix version)](https://github.com/NandhaKishorM/laya/commit/3ae0152e3646563e2002839979bc4f739fc1e607) | NandhaKishorM |
| 2026-11-30 | [release: 0.5.8 (README: Embedding Space's team MCP server replaces th…](https://github.com/NandhaKishorM/laya/commit/d07ccd944460d86415ed243d5002ab8da9a005ae) | NandhaKishorM |
| 2026-11-29 | [docs: shorter 0.5.7 release note](https://github.com/NandhaKishorM/laya/commit/bc8b1011aee51567f0a1c66bee03f1c00e72eb52) | NandhaKishorM |
| 2026-11-29 | [release: 0.5.7, laya.Learner, laya.Escalator and laya.vllm_teacher ar…](https://github.com/NandhaKishorM/laya/commit/201c42524b8e9ff59ba5106d9608dc46163b7f2d) | NandhaKishorM |
| 2026-11-27 | [release: 0.5.6](https://github.com/NandhaKishorM/laya/commit/309f865eb2373ffaf1b9e375f30496841492d7b0) | NandhaKishorM |
| 2026-11-27 | [Merge pull request #1538 from Parswanadh: research: vega accuracy aga…](https://github.com/NandhaKishorM/laya/commit/e4d81b0c077fd55b72e5644936ccbead3b65c655) | NandhaKishorM |
| 2026-11-27 | [cpp: link libonnxruntime.1.dylib in the NuGet runtime on macOS](https://github.com/NandhaKishorM/laya/commit/5b9114c3f18d968b898ec669434a1f34992b5233) | NandhaKishorM |
| 2026-11-27 | [README: the "How it decides" animation back above the install command](https://github.com/NandhaKishorM/laya/commit/ea37beaaeee8f760d491a6ed45103bfeba66c244) | NandhaKishorM |

[See all commits ↗](https://github.com/NandhaKishorM/laya/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NandhaKishorM/laya.git
```
