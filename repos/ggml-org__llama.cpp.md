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
| ⭐ **Stars** | 138.0k |
| 🍴 **Forks** | 26.8k |
| 🐞 **Open issues + PRs** | [2.9k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13046](https://github.com/ggml-org/llama.cpp/releases/tag/b13046) — 2026-12-07 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 532.8 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13046](https://github.com/ggml-org/llama.cpp/releases/tag/b13046) _(pre-release)_
<sub>2026-12-07 · today</sub>

> <details open>
> metal : add F8_E4M3 support for the lightning indexer (#33911)
> Instantiate kernel_lightning_indexer<block_f8_e4m3, 2, dequantize_f8_e4m3> by reusing the existing F8 dequantization helpers, and allow an F8_E4M3 K tensor in GGML_OP_LIGHTNING_INDEXER (dispatch assert + supports_op). Add test-backend-ops coverage for the F8 K path.
> Assisted-by: dsh:llama.cpp/ggml-org/Qwen3.8-Flash-Next-GGUF (RTX 5090 32GB, DDR5 128GB)
> </details>
> **Website:**
> …

### [b13045](https://github.com/ggml-org/llama.cpp/releases/tag/b13045) _(pre-release)_
<sub>2026-12-07 · today</sub>

> <details open>
> metal : remove unused FA_TYPES macros (#33895)
> Several fa_*.metal kernel files define FA_TYPES, FA_TYPES_BF and
> FA_TYPES_F32, but not every file uses all three variants. Remove the
> macros (and their #undef) that are never referenced:
> - fa_f16.metal, fa_vec_f16.metal, fa_vec_f8_e4m3.metal,
> …

### [b13044](https://github.com/ggml-org/llama.cpp/releases/tag/b13044) _(pre-release)_
<sub>2026-12-07 · today</sub>

> <details open>
> chat : fix empty string parameter in qwen3-coder parser (#33772)
> * chat : fix empty string parameter in qwen3-coder parser
> Assisted-by: Claude Opus 5.5
> * chat : end qwen3-coder string value at the first closing tag
> ---------
> …

### [b13043](https://github.com/ggml-org/llama.cpp/releases/tag/b13043) _(pre-release)_
<sub>2026-12-07 · today</sub>

> <details open>
> common : preserve properties when oneOf or anyOf share schema root (#33897) (#33927)
> Co-authored-by: Marko Kranjcic <marko.kranjcic@ericssonnikolatesla.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13042](https://github.com/ggml-org/llama.cpp/releases/tag/b13042) _(pre-release)_
<sub>2026-12-07 · today</sub>

> <details open>
> Pin host experts when MOE cache is enabled with -lm auto (#33612)
> * Pin host experts when MOE cache is enabled
> * Address review comments
> </details>
> **Website:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [metal : enable sparse FA path for F8_E4M3 KV cache (#33990)](https://github.com/ggml-org/llama.cpp/commit/c0bdc415ba4e845d6d26dc952148a2be50bd4201) | Nn1co |
| 2026-12-07 | [ggml-backend: in-place op must be scheduled on a backend that can wri…](https://github.com/ggml-org/llama.cpp/commit/4f4b5b261909eadb92758631c13506a7291b0c87) | jeffbolznv |
| 2026-12-07 | [webgpu : use Taylor series for webgpu ELU, XIELU, and EXPM1 (#33867)](https://github.com/ggml-org/llama.cpp/commit/a9d9b7e28652799f30aae1dafb540fb4231bf034) | trisslazaj |
| 2026-12-07 | [jinja : write floats as Python's str() in {{ x }} (#33820)](https://github.com/ggml-org/llama.cpp/commit/ad10e73c02be55c30a95a0ba1e71709fb47721ec) | THuynh-91 |
| 2026-12-07 | [sycl : support weight scales in MUL_MAT and MUL_MAT_ID (#33385)](https://github.com/ggml-org/llama.cpp/commit/309dc3403ad7ce504ef0dec3d3cae079d08e0616) | KeganHollern |
| 2026-12-07 | [server : clear the prompt of slots aborted by a failed decode (#33777)](https://github.com/ggml-org/llama.cpp/commit/b40e0def70e260e59b1e065c9877db04197a2b08) | am17an |
| 2026-12-07 | [vulkan : fix ROUND for values just below 0.5 and large odd integers (…](https://github.com/ggml-org/llama.cpp/commit/aace1f59402c58ada651eb08b736b2edaac597d0) | Jazeupoi |
| 2026-12-07 | [Don't fetch experts with direct I/O if already pinned (#33966)](https://github.com/ggml-org/llama.cpp/commit/9ffa84fc828649e7535f5ebb26ac24c32c7d6a78) | gaugarg-nv |
| 2026-12-07 | [model : fix grovemoe adjugate experts input and routing weights (#33071)](https://github.com/ggml-org/llama.cpp/commit/321f8bba09dd4a305606f23f4f4318e45c57ebde) | taking-lying-flat |
| 2026-12-07 | [jinja : fix value_compare ignoring op for other value pairs (#33884)](https://github.com/ggml-org/llama.cpp/commit/b3dceabe756c8720ebaf771e2c4dc3d0f80fb71e) | startGalway |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
