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
| ⭐ **Stars** | 137.2k |
| 🍴 **Forks** | 26.5k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12973](https://github.com/ggml-org/llama.cpp/releases/tag/b12973) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 527.2 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12973](https://github.com/ggml-org/llama.cpp/releases/tag/b12973) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> hexagon: move conv2d_dw kernels to a separate file (#32982)
> * hexagon: move conv2d-dw kernels to conv2d-dw-ops.c
> * hexagon: split conv2d-dw headers as well
> * hexagon: add support for f16/f32 mixed types in conv2d
> ---------
> …

### [b12972](https://github.com/ggml-org/llama.cpp/releases/tag/b12972) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> vulkan: add subgroup shader for pool1d (#33221)
> * vulkan: add subgroup shader for pool1d
> Assisted-by: Google AI Search
> </details>
> **Website:**
> …

### [b12971](https://github.com/ggml-org/llama.cpp/releases/tag/b12971) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> rpc : fix stale alloc_size cache entry reused for larger src tensor (#33611)
> The RPC client's alloc-size cache key for
> ggml_backend_rpc_buffer_type_get_alloc_size() omits the src tensors.
> For ops in ggml_op_alloc_size_may_expand() the server-side allocation
> size can depend on a src, e.g. TOP_K on Metal with nelements(src0) or
> …

### [b12969](https://github.com/ggml-org/llama.cpp/releases/tag/b12969) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> model: qwen4 (#33626)
> Co-authored-by: Sigbjørn Skjæret <sigbjorn.skjaeret@huggingface.co>
> Co-authored-by: Pedro Cuenca <pedro@huggingface.co>
> Co-authored-by: Pascal <admin@serveurperso.com>
> </details>
> …

### [b12966](https://github.com/ggml-org/llama.cpp/releases/tag/b12966) _(pre-release)_
<sub>2026-12-03 · today</sub>

> <details open>
> hexagon: conv2d_dw 5x5 performance improvement (#32979)
> * hexagon: conv2d-dw 5x5 kernel dbl buf DMA
> Co-authored-by: Todor Boinovski <todorb@qti.qualcomm.com>
> * hexagon: update conv2d to support f16/f32 mixed types, proper f16 lowering, use generic dma_pipeline
> ---------
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [hexagon: CONV_2D/3D Cin chunking and cost-based tile solver (#32989)](https://github.com/ggml-org/llama.cpp/commit/72a780e6a6b5e64aee96379f67765760003d7948) | marktodorovich |
| 2026-12-03 | [hexagon: move conv2d_dw kernels to a separate file (#32982)](https://github.com/ggml-org/llama.cpp/commit/59b716523f1ba73be12a9f0f51eb4c072b7fa523) | marktodorovich |
| 2026-12-03 | [vulkan: add subgroup shader for pool1d (#33221)](https://github.com/ggml-org/llama.cpp/commit/8c9895f1b54f712dcb8b06c4b0d80415952fa8a2) | Rootodus |
| 2026-12-03 | [rpc : fix stale alloc_size cache entry reused for larger src tensor (…](https://github.com/ggml-org/llama.cpp/commit/b9fcf77a499205b15bed35b7b2f3495571bca8cf) | rgerganov |
| 2026-12-03 | [ui: one slideshow for every image of the conversation, in its order (…](https://github.com/ggml-org/llama.cpp/commit/2d4f84836c8c1d1722496b9eb3d5d99dd1ed1ba5) | allozaur |
| 2026-12-03 | [model: qwen4 (#33626)](https://github.com/ggml-org/llama.cpp/commit/74e7f44650e264c311e777cd894e24f9847dc050) | ngxson |
| 2026-12-03 | [gguf-py : allow F64 and integer tensors in gguf_convert_endian (#33575)](https://github.com/ggml-org/llama.cpp/commit/45b8962622cd60fd84454822e4ceb8744eb6a875) | Ahmed-M25 |
| 2026-12-03 | [ui: rejoin a dropped reply once the page is back, retrying a few time…](https://github.com/ggml-org/llama.cpp/commit/75d911fff3e880fda4d5eadb3bba22bcebbb7293) | allozaur |
| 2026-12-03 | [hexagon: conv2d_dw 5x5 performance improvement (#32979)](https://github.com/ggml-org/llama.cpp/commit/9a811bab3c4242226acfcdff4b75e64d590a1e0f) | marktodorovich |
| 2026-12-03 | [ui: drop the type-aware lint of plain .ts files (#33619)](https://github.com/ggml-org/llama.cpp/commit/f727eab9afb29fbf6a8a0f1aed30c369a1949bbc) | ServeurpersoCom |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
