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
| ⭐ **Stars** | 138.4k |
| 🍴 **Forks** | 26.9k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13104](https://github.com/ggml-org/llama.cpp/releases/tag/b13104) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 533.7 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13104](https://github.com/ggml-org/llama.cpp/releases/tag/b13104) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> vulkan: handle misaligned tensors in rope and rope fusion (#33234)
> * vulkan: handle misaligned tensors in rope and rope fusion
> rms_norm_mul_rope fusion requires mul operand to have contiguous rows.
> Enable rms_norm_mul_rope fusion for mrope/imrope. Helps qwen models a tiny bit.
> tg128 on an RTX 5090: Qwen3.6-35B-A3B +0.6%, Qwen3.5-35B-A3B +0.5% (10
> …

### [b13101](https://github.com/ggml-org/llama.cpp/releases/tag/b13101) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> server: thin out old context checkpoints by the min-step spacing (#34101)
> The min-step spacing was only applied once a slot held
> n_ctx_checkpoints checkpoints, so every user message kept one. On
> hybrid models a long agent conversation then holds 20 to 24 recurrent
> states, and only a few conversations fit in the prompt cache.
> …

### [b13099](https://github.com/ggml-org/llama.cpp/releases/tag/b13099) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> argmax : fix returning -1 on all-neg-inf rows (metal, cuda, webgpu) (#33974)
> * metal : fix argmax returning -1 on all-neg-inf rows
> Allow each thread with larg < 0 to record the first -INFINITY element it
> visits, so non-empty rows that contain only -INFINITY values return a
> valid index instead of -1. Tie-breaking on finite values is unchanged.
> …

### [b13098](https://github.com/ggml-org/llama.cpp/releases/tag/b13098) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> CUDA: accept fully read sources in fusion overlap checks (#34089)
> Since the allocator reuses view parents in place, the Q/K RMS_NORM
> writes over its reshaped input, so the fused RMS_NORM + MUL + ROPE
> output is the norm input itself and the overlap check turned the
> fusion down.
> …

### [b13097](https://github.com/ggml-org/llama.cpp/releases/tag/b13097) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> vulkan: add initial support for PowerVR GPUs (#32400)
> * Introducing experimental Vulkan backend support for PowerVR GPUs
> * Force 64 SGS for Imagination devices due to lack of support for 128 SGS in some f16 aligned flash attention shaders
> * Skip GGML_OP_CONCAT and asynchronous submissions until fully supported on PowerVR
> * Enabling CONCAT tests on PowerVR
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [opencl: keep the GPU driver's submission threads off the slow CPU cor…](https://github.com/ggml-org/llama.cpp/commit/5e01c729d7460409158a8b3c7e97c2056106d4de) | wanghqc |
| 2026-12-09 | [moe-cache : look up and fill the cache within the graph (#33963)](https://github.com/ggml-org/llama.cpp/commit/ade310008647ae40fd48287d0eab6563c061fc31) | am17an |
| 2026-12-09 | [deepseek41: prompt processing optimization (#33578)](https://github.com/ggml-org/llama.cpp/commit/efa8709c5421c9c9303aeab8e3a30efa5534c118) | Meet91721 |
| 2026-12-09 | [ggml : BF16 for the DSV4 hc_pre and hc_post ops (CPU, CUDA) and CUDA …](https://github.com/ggml-org/llama.cpp/commit/279ba5e94eafd82b0ef120dcfae8ba09af4ddc12) | anujj |
| 2026-12-09 | [agents: remove CLAUDE.md (#34198)](https://github.com/ggml-org/llama.cpp/commit/74ce20c34995646571a8825a7b290f6b3cfe8628) | erusev |
| 2026-12-09 | [ui: drop the agentic streaming perf harness (#34196)](https://github.com/ggml-org/llama.cpp/commit/3fe550bee8a6ac903f17e1c456442ca39f457cc5) | erusev |
| 2026-12-09 | [ggml : use a separate host weight copy for each split (#33256)](https://github.com/ggml-org/llama.cpp/commit/759d43c1ea14b12bcc18b1dc4405da3a8d46ed69) | Heman10x-NGU |
| 2026-12-09 | [ui: fix the import E2E test and the /cwd / test (#34195)](https://github.com/ggml-org/llama.cpp/commit/482857768a2be47cad783f5df6a247af8e33aa57) | erusev |
| 2026-12-09 | [ui: give every divider the dialogs' muted colour (#34192)](https://github.com/ggml-org/llama.cpp/commit/52db471ead445c65cf3a14117347a87e5794b982) | allozaur |
| 2026-12-09 | [CUDA: let the loop_ctrl fusion write into cur (#34098)](https://github.com/ggml-org/llama.cpp/commit/518c1ccd1012f320efd7fd7d700f4e3c1238509e) | praneshgo |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
