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
| ⭐ **Stars** | 139.9k |
| 🍴 **Forks** | 27.5k |
| 🐞 **Open issues + PRs** | [3.3k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13539](https://github.com/ggml-org/llama.cpp/releases/tag/b13539) — 2026-12-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 545.6 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13539](https://github.com/ggml-org/llama.cpp/releases/tag/b13539) _(pre-release)_
<sub>2026-12-20 · today</sub>

> <details open>
> opencl: speculative decoding verify path on X2 Elite and Adreno A8X (#35161)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13538](https://github.com/ggml-org/llama.cpp/releases/tag/b13538) _(pre-release)_
<sub>2026-12-20 · today</sub>

> <details open>
> llama : check draft devices for DFlash feature buffer access (#35226)
> Exclude backends added only for ctx_other from the row access check. Otherwise the scheduler can copy the full target feature buffer to the draft device before gathering the requested rows.
> Assisted-by: OpenAI Codex
> </details>
> **Website:**
> …

### [b13537](https://github.com/ggml-org/llama.cpp/releases/tag/b13537) _(pre-release)_
<sub>2026-12-20 · today</sub>

> <details open>
> sycl: add pragma to suppress compiler warning (#35186)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13536](https://github.com/ggml-org/llama.cpp/releases/tag/b13536) _(pre-release)_
<sub>2026-12-20 · today</sub>

> <details open>
> opencl: perf optimization for the decode GEMVs (q4_0 / q4_K split-K, tiled q4_K / q6_K heads, f16 GEMV for f32 weights) (#35166)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13535](https://github.com/ggml-org/llama.cpp/releases/tag/b13535) _(pre-release)_
<sub>2026-12-20 · today</sub>

> <details open>
> mtmd : transfer embeddings directly to llama_batch_ext (#35055)
> * llama : allow adding embedding rows from a tensor to llama_batch_ext
> * mtmd : transfer encoded embeddings directly to llama_batch_ext
> * mtmd : avoid graph reallocations with device embeddings and pass decoded ranges to callback
> * mtmd : reserve output buffer during warmup and reuse it across batches
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [opencl: flash attention using on-chip global mem for Adreno (#34784)](https://github.com/ggml-org/llama.cpp/commit/80d05b1e6341d6b2c40833417e9b9ce9ea82d3b7) | lhez |
| 2026-12-20 | [opencl: flash-attention optimization, using co-operative matrix engin…](https://github.com/ggml-org/llama.cpp/commit/681ace6c65a042fbd1e29c56ed53346ef83c06df) | wanghqc |
| 2026-12-20 | [opencl : fix unused ids_aligned warning when Adreno kernels are disab…](https://github.com/ggml-org/llama.cpp/commit/9dfd26fc8235334317eab89748a38abc1a171953) | lhez |
| 2026-12-20 | [opencl: fix the IM2COL BF16 issue and a few others in the current tes…](https://github.com/ggml-org/llama.cpp/commit/78a515242438a27c7ae230e1a631be93cbc0fb59) | wanghqc |
| 2026-12-20 | [metal: add TQ1_0 ternary matmul support (#35093)](https://github.com/ggml-org/llama.cpp/commit/8f504eec6c21bf13002fb32ffde8996deb14744f) | staccDOTsol |
| 2026-12-20 | [metal : copy transposed sources in tiles (#34426)](https://github.com/ggml-org/llama.cpp/commit/fae5626b739704da84f9f84f4a1fc9b287a0eccd) | shanqi |
| 2026-12-20 | [metal: require contiguous inputs for CONV_TRANSPOSE_1D in supports_op…](https://github.com/ggml-org/llama.cpp/commit/15a95b76b1280e5d94aeabf37763a9ec3da4afb6) | suraajsamanta |
| 2026-12-20 | [opencl: speculative decoding verify path on X2 Elite and Adreno A8X (…](https://github.com/ggml-org/llama.cpp/commit/cd2112da81ab533ee19315bb1dc94c128f368a44) | wanghqc |
| 2026-12-20 | [llama : check draft devices for DFlash feature buffer access (#35226)](https://github.com/ggml-org/llama.cpp/commit/eb5ae105050a31583e95c668c851550d3dea066e) | sankerXD |
| 2026-12-20 | [sycl: add pragma to suppress compiler warning (#35186)](https://github.com/ggml-org/llama.cpp/commit/3e09b6332076c062356d4fd3201247cb2d2b8d7d) | mctylr-gh |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
