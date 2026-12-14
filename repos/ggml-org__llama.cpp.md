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
| ⭐ **Stars** | 139.2k |
| 🍴 **Forks** | 27.2k |
| 🐞 **Open issues + PRs** | [3.1k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13269](https://github.com/ggml-org/llama.cpp/releases/tag/b13269) — 2026-12-14 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 539.2 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13269](https://github.com/ggml-org/llama.cpp/releases/tag/b13269) _(pre-release)_
<sub>2026-12-14 · today</sub>

> <details open>
> CUDA: use the SIMT implicit GEMM conv2d on NVIDIA without MMA (#34625)
> The implicit GEMM path of CONV_2D ran only on devices with MMA, on
> MUSA and on AMD without WMMA. NVIDIA GPUs older than Turing (Maxwell,
> Pascal, Volta) fell back to the direct kernel, 5 to 30x slower on
> real shapes. Take the SIMT tiling there too, with the same reduction
> …

### [b13267](https://github.com/ggml-org/llama.cpp/releases/tag/b13267) _(pre-release)_
<sub>2026-12-14 · today</sub>

> <details open>
> CUDA: use q4_0 and q8_0 K/V in the tile kernel (#31234)
> * CUDA: use q4_0 and q8_0 K/V in the tile kernel
> Generate tile instances for q4_0 and q8_0 K/V combinations.
> Dequantize each K/V block in flash_attn_load_tile_dequant into shared
> memory, and leave the tile math unchanged.
> …

### [b13265](https://github.com/ggml-org/llama.cpp/releases/tag/b13265) _(pre-release)_
<sub>2026-12-14 · today</sub>

> <details open>
> vulkan: compile shaders on demand with shaderc (#33639)
> * vulkan: compile shaders on demand with Shaderc
> Embed GLSL sources and compile each shader variant on first use. Cache the SPIR-V across pipelines and devices. Build a pinned Shaderc from source and allow static ggml consumers to isolate it in a shared library.
> Assisted-by: Codex
> Assisted-by: Claude Opus 5.5
> …

### [b13264](https://github.com/ggml-org/llama.cpp/releases/tag/b13264) _(pre-release)_
<sub>2026-12-14 · today</sub>

> <details open>
> hexagon: HVX optimizations in FA and MM (#34650)
> * hexagon : use native INT8 vrmpy for Q8_0 K in HVX flash attention
> Assisted-by: Gemini
> * hexagon : add packed 1D weight DMA and valign kernels for HVX tiled matmul
> Assisted-by: Gemini
> …

### [b13263](https://github.com/ggml-org/llama.cpp/releases/tag/b13263) _(pre-release)_
<sub>2026-12-14 · today</sub>

> <details open>
> vulkan: disable integer dot product on Turnip Adreno 6xx (#33922)
> * vulkan: disable integer dot product on Turnip Adreno 6xx
> The mixed-signedness integer dot product gives wrong results on Turnip with
> Adreno 6xx, which breaks every q8_1 matmul path (MMQ / MMQ_SUDOT).
> Assisted-by: Claude Code
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [ggml-hrx : centralize kernel registration and generate kernel invento…](https://github.com/ggml-org/llama.cpp/commit/60882b9e5fb9d0ba8318c408a7da3f9c74b09095) | AaronStGeorge |
| 2026-12-14 | [CUDA: split up common.cuh header (#34725)](https://github.com/ggml-org/llama.cpp/commit/ca230f755e4a09b06718fbd7db8ce38324d6208a) | JohannesGaessler |
| 2026-12-14 | [ggml : fix circular pad wrap_around when padding exceeds size (#33624)](https://github.com/ggml-org/llama.cpp/commit/1c67757a4997c0942977c612328d8d9118549994) | zuhalsicim |
| 2026-12-14 | [use AVX-VNNI in the Q4_K 8x8 repack GEMM (#33343)](https://github.com/ggml-org/llama.cpp/commit/505128bff4ebd6af81fbc312b9fe8f02ede5e622) | RonaldS-8 |
| 2026-12-14 | [ggml-cpu: prefetch for better tg performance (#34580)](https://github.com/ggml-org/llama.cpp/commit/7cb41517dfd5e1a5b2622cbe66fab87444024923) | taronaeo |
| 2026-12-14 | [ggml-cpu: set GGML_AVX512_VBMI in the MSVC branch (#34492)](https://github.com/ggml-org/llama.cpp/commit/ea417547250a2b6ce1a9dbb31589df5979e70769) | tomilehto |
| 2026-12-14 | [ggml-cpu: don't treat missing tcm_sync_mem as an error (#34051)](https://github.com/ggml-org/llama.cpp/commit/1da694e98da484ae035b3f230dbcb59341e9fd89) | pingji2016 |
| 2026-12-14 | [ggml-zendnn : fix build (#34245)](https://github.com/ggml-org/llama.cpp/commit/031e913a703ab89a4c9f3af74b4cce0bd2d5f666) | ISSOtm |
| 2026-12-14 | [HIP: staged uploads for mmapped weights (#33482)](https://github.com/ggml-org/llama.cpp/commit/7c51d8cd0e2aef91b2adaf2ec8b478150b480f1a) | JohannesGaessler |
| 2026-12-14 | [ggml-hip : fix LLVM 21 segfault in gated-delta-net-mma (#34354)](https://github.com/ggml-org/llama.cpp/commit/2d35c7a3e190cc2fb34b3d9f76c1c6fefe18c7c5) | JohannesGaessler |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
