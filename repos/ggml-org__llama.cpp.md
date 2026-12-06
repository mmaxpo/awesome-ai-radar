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
| ⭐ **Stars** | 137.9k |
| 🍴 **Forks** | 26.7k |
| 🐞 **Open issues + PRs** | [2.9k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13030](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) — 2026-12-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 529.7 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13030](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) _(pre-release)_
<sub>2026-12-06 · today</sub>

> <details open>
> metal : add native F8_E4M3 support (#33533)
> * metal : add native F8_E4M3 support
> Add F8_E4M3 dequantization and kernels for MUL_MAT, MUL_MAT_ID,
> GET_ROWS, CPY, ADD and FLASH_ATTN_EXT. F8 MUL_MAT with unaligned k
> falls back to the mat-vec path. FLASH_ATTN_EXT covers the F16 FA
> …

### [b13029](https://github.com/ggml-org/llama.cpp/releases/tag/b13029) _(pre-release)_
<sub>2026-12-06 · today</sub>

> <details open>
> vulkan: Disable BDA for MoltenVK (#33865)
> * vulkan: Disable BDA for MoltenVK
> * Update ggml/src/ggml-vulkan/ggml-vulkan.cpp
> Co-authored-by: Ruben Ortlam <picard12@live.de>
> ---------
> …

### [b13028](https://github.com/ggml-org/llama.cpp/releases/tag/b13028) _(pre-release)_
<sub>2026-12-06 · today</sub>

> <details open>
> metal : fix FA kv_rows extra buffer sizing for quantized KV (#33887)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13026](https://github.com/ggml-org/llama.cpp/releases/tag/b13026) _(pre-release)_
<sub>2026-12-06 · today</sub>

> <details open>
> vulkan : support strided F32 inputs for OUT_PROD (#33538)
> * vulkan : support strided F32 inputs for OUT_PROD
> * vulkan : simplify OUT_PROD support check
> * sycl : require contiguous src0 for OUT_PROD
> Assisted-by: OpenAI Codex
> …

### [b13024](https://github.com/ggml-org/llama.cpp/releases/tag/b13024) _(pre-release)_
<sub>2026-12-06 · today</sub>

> <details open>
> moe-cache : pipelined direct I/O reads of the uploaded experts (#33698)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Docker: use absolute paths for tools.sh (#33563)](https://github.com/ggml-org/llama.cpp/commit/527b67126edabbaec810786ef4ffa98046f6e7b0) | JohannesGaessler |
| 2026-12-06 | [metal : add native F8_E4M3 support (#33533)](https://github.com/ggml-org/llama.cpp/commit/a0292428f74eb01d5b2c8a79ef032afdbd43a4e0) | ggerganov |
| 2026-12-06 | [vulkan: Disable BDA for MoltenVK (#33865)](https://github.com/ggml-org/llama.cpp/commit/abc7f6f2dc17821bcd755f9ce19daf3ebb56c7e1) | jeffbolznv |
| 2026-12-06 | [metal : fix FA kv_rows extra buffer sizing for quantized KV (#33887)](https://github.com/ggml-org/llama.cpp/commit/c8abb2d842ab729f9a5fb819f6348fd0d62518ef) | dpolistwm |
| 2026-12-06 | [ui: keep the chat form responsive while typing in long conversations …](https://github.com/ggml-org/llama.cpp/commit/50f7bd667452bad95a6005cac6c3a0d4fefb1bd7) | allozaur |
| 2026-12-06 | [vulkan : support strided F32 inputs for OUT_PROD (#33538)](https://github.com/ggml-org/llama.cpp/commit/4f96610ea3b7f35e27e16664dd5f3ece21cde843) | zdu881 |
| 2026-12-06 | [ui: keep a new chat's first message on screen; expand the chat form o…](https://github.com/ggml-org/llama.cpp/commit/d80eed8d8ea0d67238ffe0900bc61e8c7e89e804) | allozaur |
| 2026-12-06 | [moe-cache : pipelined direct I/O reads of the uploaded experts (#33698)](https://github.com/ggml-org/llama.cpp/commit/2ed8d0971bdc7b488dd58d21fd6ce1a0dc2b5737) | am17an |
| 2026-12-05 | [hexagon: optimized Gated Delta Net and improved fusion (#33831)](https://github.com/ggml-org/llama.cpp/commit/7258196bf3df9cd7d78e8a00111f5412cf8c55da) | max-krasnyansky |
| 2026-12-05 | [ui: use Exa's current brand symbol for its suggested MCP server (#33795)](https://github.com/ggml-org/llama.cpp/commit/986cb96a8dd01c2242f200d049fe7fd4445fd723) | allozaur |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
