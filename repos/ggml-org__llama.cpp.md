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
| ⭐ **Stars** | 138.6k |
| 🍴 **Forks** | 27.0k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) — 2026-12-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 535.0 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) _(pre-release)_
<sub>2026-12-10 · today</sub>

> <details open>
> moe-cache : look up and fill the cache within the graph (#33963)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13145](https://github.com/ggml-org/llama.cpp/releases/tag/b13145) _(pre-release)_
<sub>2026-12-10 · today</sub>

> <details open>
> deepseek41: prompt processing optimization (#33578)
> * deepseek41: prompt processing optimization
> * deepseek41 : fix multi-ubatch SWA masking and rollback margin
> Assisted-by: Antigravity
> * deepseek41: added support for the DSpark model
> …

### [b13144](https://github.com/ggml-org/llama.cpp/releases/tag/b13144) _(pre-release)_
<sub>2026-12-10 · today</sub>

> <details open>
> ggml : BF16 for the DSV4 hc_pre and hc_post ops (CPU, CUDA) and CUDA REPEAT (#34062)
> * ggml : BF16 for the DSV4 hc_pre and hc_post ops (CPU, CUDA) and CUDA REPEAT
> * CUDA : drop the _f32 suffix of the templated dsv4 hc_pre and hc_post kernels
> </details>
> **Website:**
> …

### [b13141](https://github.com/ggml-org/llama.cpp/releases/tag/b13141) _(pre-release)_
<sub>2026-12-10 · today</sub>

> <details open>
> ggml : use a separate host weight copy for each split (#33256)
> * ggml : use a separate host weight copy for each split
> * ggml : address review findings for per-split host weight copies
> Assisted-by: Gemini 4 Neon
> * ggml : add co-author trailer
> …

### [b13132](https://github.com/ggml-org/llama.cpp/releases/tag/b13132) _(pre-release)_
<sub>2026-12-09 · today</sub>

> <details open>
> ggml-hrx : transpile kernels to .loomb at build time (#33754)
> * ggml-hrx : transpile kernels to .loomb at build time
> * ggml-hrx : transpile the target records to .loomb
> * ggml-hrx : escape the byte regex replacements and check for a missing kernel
> * ggml-hrx: index one bytecode file per Loom source
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [hexagon: vectorize scale loads in flat f32 dequantize helpers (#34257)](https://github.com/ggml-org/llama.cpp/commit/39e0748777b8a47d1cf513f5f094fe7fc27f62df) | yuunnn |
| 2026-12-10 | [hexagon: add IQ4_XS support (#34280)](https://github.com/ggml-org/llama.cpp/commit/03ab4fa02a8cedfb6f2ff5b26245df9319179502) | jhen0409 |
| 2026-12-10 | [model: add Dspark Spark2.5 support (#34316)](https://github.com/ggml-org/llama.cpp/commit/42db93ea2bf0b25015d3daa2013a007dd565610b) | ruixiang63 |
| 2026-12-10 | [server: add service mode, control endpoint via .sock (#31489)](https://github.com/ggml-org/llama.cpp/commit/ab8c2a34c0aa7731a7c7e79892cf18989d0c56ec) | ngxson |
| 2026-12-10 | [vulkan : fix scalar flash attention for narrow KV tiles (#33779)](https://github.com/ggml-org/llama.cpp/commit/9aeaa889c6f6b1bb8073a4788c76b139de9229eb) | fQwQf |
| 2026-12-10 | [ggml-zendnn : add Q4_0 quantization support (#32939)](https://github.com/ggml-org/llama.cpp/commit/757b728aa93d7d14052e14abc0d2badb9f4ff380) | z-sachin |
| 2026-12-10 | [dflash : load and apply optional attention biases (#34254)](https://github.com/ggml-org/llama.cpp/commit/ffed92e8520e85d9bd0190f96fa013eed506c878) | nodelike |
| 2026-12-10 | [ggml-zdnn: tile flash attention kv by nnpa_max_dim_idx_size (#34118)](https://github.com/ggml-org/llama.cpp/commit/7de1119facdc7d8184594929e9182774beaf16c4) | taronaeo |
| 2026-12-10 | [model : rename Kolibri to Bienenelfe (#34301)](https://github.com/ggml-org/llama.cpp/commit/a9760f8203f648e68aa1abcbcad3529857278070) | hirschsn |
| 2026-12-10 | [vulkan : support LIGHTNING_INDEXER on devices without fp16 (#33937)](https://github.com/ggml-org/llama.cpp/commit/88405c1afe4557e6e90e078650d94d61a3a568aa) | nabgit |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
