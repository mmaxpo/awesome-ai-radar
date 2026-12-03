# ggml-org/llama.cpp

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ggml-org/llama.cpp)

> LLM inference in C/C++

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | The core C/C++ engine for running LLMs locally |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 137.1k |
| 🍴 **Forks** | 26.4k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12939](https://github.com/ggml-org/llama.cpp/releases/tag/b12939) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 513.6 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12939](https://github.com/ggml-org/llama.cpp/releases/tag/b12939) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> test: fix mistral-large4 rope test randomly fails (#33519)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b12938](https://github.com/ggml-org/llama.cpp/releases/tag/b12938) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> model: support Amazon-FMR/Ergo (#33485)
> * model: support Amazon-FMR/Ergo
> * Proper tensor mapping
> * fix ci
> * Update conversion/ergo.py
> …

### [b12937](https://github.com/ggml-org/llama.cpp/releases/tag/b12937) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> mtmd : emit the first Drama 3 streaming audio frame immediately (#33512)
> * mtmd : emit the first Drama 3 streaming audio frame immediately
> * mtmd : rename mtmd-helper-fish-dac.h to mtmd-helper-impl.h
> </details>
> **Website:**
> …

### [b12936](https://github.com/ggml-org/llama.cpp/releases/tag/b12936) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> webgpu: skip the expert slots with id -1 in mul_mat_scale (fix CI) (#33515)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b12935](https://github.com/ggml-org/llama.cpp/releases/tag/b12935) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> common : add Olala chat parser (#33514)
> * common : add Olala chat parser
> Parse the analysis/final/tools channels instead of returning the raw
> turn as content, with XML tool calls carrying JSON arguments.
> * common : address review from aldehir
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [ggml : add internal ops (#33000)](https://github.com/ggml-org/llama.cpp/commit/8c447d583f5705723106cd989ea4c2e1019214f4) | am17an |
| 2026-12-02 | [jinja: use bitmask for input marking (#33553)](https://github.com/ggml-org/llama.cpp/commit/ee4671584cbb7da8a281e7ee846c61083fb63f58) | ngxson |
| 2026-12-02 | [openvino: update to OV 2026.5, CI fixes, add model support, add mtmd …](https://github.com/ggml-org/llama.cpp/commit/18264f8ee545896fbca793f5ddeb48b4e53d5d4b) | ravi9 |
| 2026-12-02 | [ui: navigate through typed routes, and let the dev proxy reach llama-…](https://github.com/ggml-org/llama.cpp/commit/08cd108a147f67bef9c04018d02ba8fd3047a263) | allozaur |
| 2026-12-02 | [vulkan: add support for kv rows to Flash Attention (#33172)](https://github.com/ggml-org/llama.cpp/commit/c17655bcec2c6449a66f945aa88243a1e8cee0d3) | 0cc4m |
| 2026-12-02 | [ggml-cpu(arm): SVE Implementation of gemv q6 k 8x8 q8 k (#29256)](https://github.com/ggml-org/llama.cpp/commit/b32429dd57f6eebad369930fc665cc8f43c5dbff) | abhijain1204fujitsu |
| 2026-12-02 | [ci : add RPC tests to models-check workflow (#33452)](https://github.com/ggml-org/llama.cpp/commit/9ec9e1a60ba0d0a1f06d51e71c14abb46adf2470) | rgerganov |
| 2026-12-02 | [ui: keep a single history entry in the installed app, so the edge swi…](https://github.com/ggml-org/llama.cpp/commit/55070e612cd90901de4be909e4020b8e3f634f17) | allozaur |
| 2026-12-02 | [CUDA: allow the short conv fusion when past is the state cell (#33504)](https://github.com/ggml-org/llama.cpp/commit/111f429748689473e3c7250278cb1e45e2b44892) | am17an |
| 2026-12-02 | [convert : recognize DeepSeek-V4 FP8 block scales in the scale check (…](https://github.com/ggml-org/llama.cpp/commit/1f9533150db46df37370e645e79282e570cb3c9e) | XiaoyuanWang111 |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
