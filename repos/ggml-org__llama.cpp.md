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
| ⭐ **Stars** | 140.8k |
| 🍴 **Forks** | 27.9k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13721](https://github.com/ggml-org/llama.cpp/releases/tag/b13721) — 2026-12-26 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 551.4 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13721](https://github.com/ggml-org/llama.cpp/releases/tag/b13721) _(pre-release)_
<sub>2026-12-26 · today</sub>

> <details open>
> sycl: enable XMX ESIMD kernels on Panther Lake and Wildcat Lake (#35073)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13718](https://github.com/ggml-org/llama.cpp/releases/tag/b13718) _(pre-release)_
<sub>2026-12-26 · today</sub>

> <details open>
> sycl: Add kv_rows support for GGML_OP_FLASH_ATTN_EXT on SYCL (#33487)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13717](https://github.com/ggml-org/llama.cpp/releases/tag/b13717) _(pre-release)_
<sub>2026-12-26 · today</sub>

> <details open>
> sycl: XMX enablement 4/4 - Dense enablement for on-line dequant (#32750)
> Co-authored-by: cwriter <cwriter@localhost>
> Co-authored-by: Titaniumtown <titaniumtown@proton.me>
> </details>
> **Website:**
> …

### [b13716](https://github.com/ggml-org/llama.cpp/releases/tag/b13716) _(pre-release)_
<sub>2026-12-26 · today</sub>

> <details open>
> sycl: pack short rows into one work-group for contiguous CONCAT along dimension 0 (#35253)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13714](https://github.com/ggml-org/llama.cpp/releases/tag/b13714) _(pre-release)_
<sub>2026-12-25 · today</sub>

> <details open>
> opencl: optimization of Qwen4 prefill and narrow-batch matmuls on Adreno GPUs (#35464)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [sycl: enable XMX ESIMD kernels on Panther Lake and Wildcat Lake (#35073)](https://github.com/ggml-org/llama.cpp/commit/9835ebd03ce75497e8c6ab04397d1ef4a5c47ebe) | Zaire404 |
| 2026-12-26 | [sycl: remove the buffer reset hook (#35122)](https://github.com/ggml-org/llama.cpp/commit/c0d851d55b9342d1901bf65512dc97f1d2494f7c) | NickM-27 |
| 2026-12-26 | [sycl: wrap the sequence index in the FA mask scan for shared masks (#…](https://github.com/ggml-org/llama.cpp/commit/525dba5653262812d0a607e9ef1d81a9c74a2fee) | saintorphan |
| 2026-12-26 | [sycl: Add kv_rows support for GGML_OP_FLASH_ATTN_EXT on SYCL (#33487)](https://github.com/ggml-org/llama.cpp/commit/5595b906da7fe0e9b60bdfa70ad657db6ca9e230) | NickM-27 |
| 2026-12-26 | [sycl: XMX enablement 4/4 - Dense enablement for on-line dequant (#32750)](https://github.com/ggml-org/llama.cpp/commit/e7f360d90a42e0fc26b1e0b539f67c044a0a7a71) | cwriter |
| 2026-12-26 | [sycl: pack short rows into one work-group for contiguous CONCAT along…](https://github.com/ggml-org/llama.cpp/commit/b65472f408350f8c84be13c597ea9ef07df9ea6e) | oalterg |
| 2026-12-25 | [opencl : add F32 POOL_1D support (#35878)](https://github.com/ggml-org/llama.cpp/commit/4e939933079d6188c2669a67558861374011fcf7) | huadeng408 |
| 2026-12-25 | [opencl: optimization of Qwen4 prefill and narrow-batch matmuls on Adr…](https://github.com/ggml-org/llama.cpp/commit/26d4e0308aaf6f47f3e44d93fd4086f0692ee86a) | wanghqc |
| 2026-12-25 | [vulkan: cast bfloat16_t to float in flash_attn_cm1.comp (#35710)](https://github.com/ggml-org/llama.cpp/commit/db5c03862e5d07b5e29f439287cf682f4a926af2) | MikeJinhua |
| 2026-12-25 | [opencl : use subgroups for 128-wide max pooling (#35794)](https://github.com/ggml-org/llama.cpp/commit/0376b39f91ade6d482b3a863771cb18114c6fa9e) | huadeng408 |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
