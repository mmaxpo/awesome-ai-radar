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
| ⭐ **Stars** | 139.8k |
| 🍴 **Forks** | 27.4k |
| 🐞 **Open issues + PRs** | [3.2k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13504](https://github.com/ggml-org/llama.cpp/releases/tag/b13504) — 2026-12-19 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 544.8 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13504](https://github.com/ggml-org/llama.cpp/releases/tag/b13504) _(pre-release)_
<sub>2026-12-19 · today</sub>

> <details open>
> opencl : fix group norm fusion and partial groups (#35169)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13502](https://github.com/ggml-org/llama.cpp/releases/tag/b13502) _(pre-release)_
<sub>2026-12-19 · today</sub>

> <details open>
> CUDA: few-row MMQ for MXFP4 (#34768)
> Assisted-by: Gemini 4 Neon
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13501](https://github.com/ggml-org/llama.cpp/releases/tag/b13501) _(pre-release)_
<sub>2026-12-19 · today</sub>

> <details open>
> vocab : initialize regex match outputs (#35193)
> Assisted-by: dsh:llama.cpp/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF (RTX 5090 32GB, DDR5 128GB)
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13494](https://github.com/ggml-org/llama.cpp/releases/tag/b13494) _(pre-release)_
<sub>2026-12-19 · today</sub>

> <details open>
> webgpu : enable tuning wg_size for MMVQ path (#33423)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13492](https://github.com/ggml-org/llama.cpp/releases/tag/b13492) _(pre-release)_
<sub>2026-12-19 · today</sub>

> <details open>
> sycl : add to support bf16 in GEMV and support permuted tensors of fp16 and bf16 (#34671)
> Co-authored-by: Neo <na@example.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [mtmd : use BF16 accumulation in the muse-glimmer graph (#35195)](https://github.com/ggml-org/llama.cpp/commit/d01252fb5e5a67f1536cf58ee79f45c1c01a7a66) | WitcherWanderer |
| 2026-12-19 | [vulkan: optimize scalar flash_attn for AMD RDNA (#34153)](https://github.com/ggml-org/llama.cpp/commit/50e24fd01401215f3d090d3dc639d6c242d7de1c) | AccursedGalaxy |
| 2026-12-19 | [vulkan: keep Q2_K mul_mat_vecq on the per-column path (#34335)](https://github.com/ggml-org/llama.cpp/commit/a67758a88d22396fb8b392224b348794d904892d) | fhanuman |
| 2026-12-19 | [vulkan: optimize small im2col rows (#34171)](https://github.com/ggml-org/llama.cpp/commit/298b8ae3f6d60ca214587b544f11c9f0a5f80ed2) | jeffbolznv |
| 2026-12-19 | [vulkan: check batch offset alignment in the cm2 matmul fast path (#34…](https://github.com/ggml-org/llama.cpp/commit/7ba3a0f95cefa0d3e28e56fd71943937cb6a5f58) | jeffbolznv |
| 2026-12-19 | [mtmd : fix Muse Glimmer video frame sampling to match Transformers (#…](https://github.com/ggml-org/llama.cpp/commit/998b40928dd4dc95ed0442e829eaf67bf20061c2) | Vect0rM |
| 2026-12-19 | [vulkan : add narrow-N tile configs (#34507)](https://github.com/ggml-org/llama.cpp/commit/1467ed50f12bb7954be059ef66e311f03605c43d) | vnassar |
| 2026-12-19 | [vulkan: separate the codegen branch labels with semicolons (#35034)](https://github.com/ggml-org/llama.cpp/commit/fe01f8efbe2c669e251573396e64d7afe449ceb2) | jeffbolznv |
| 2026-12-19 | [vulkan: grow FA scratch buffer in larger steps (#34871)](https://github.com/ggml-org/llama.cpp/commit/bdcde33a58b4fa584676627cf66a31c5de9a7249) | 0cc4m |
| 2026-12-19 | [tests: use the MUL_MAT low-precision tolerances for MUL_MAT_EPILOGUE …](https://github.com/ggml-org/llama.cpp/commit/918ce9594ed1b10777cc19cea9b0627758b2c53f) | jeffbolznv |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
