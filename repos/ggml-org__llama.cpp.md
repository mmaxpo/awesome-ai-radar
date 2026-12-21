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
| ⭐ **Stars** | 140.1k |
| 🍴 **Forks** | 27.5k |
| 🐞 **Open issues + PRs** | [3.3k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13568](https://github.com/ggml-org/llama.cpp/releases/tag/b13568) — 2026-12-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 545.9 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13568](https://github.com/ggml-org/llama.cpp/releases/tag/b13568) _(pre-release)_
<sub>2026-12-21 · today</sub>

> <details open>
> ggml : forward graph_optimize through meta backend (#35367)
> * ggml : forward graph_optimize through meta backend
> Forward graph_optimize from ggml_backend_meta to the underlying simple
> backend when all wrapped simple backends share the same implementation.
> Two supporting changes in ggml-backend-meta.cpp:
> …

### [b13566](https://github.com/ggml-org/llama.cpp/releases/tag/b13566) _(pre-release)_
<sub>2026-12-21 · today</sub>

> <details open>
> CUDA : fix internal ops crash on older drivers, unify runtime and version handling (#35378)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13565](https://github.com/ggml-org/llama.cpp/releases/tag/b13565) _(pre-release)_
<sub>2026-12-21 · today</sub>

> <details open>
> CUDA: add a mul_mat path for very small K (#35314)
> * CUDA: add a mul_mat path for very small K
> Assisted-by: Claude Opus 5.5
> * CUDA: small-K mul_mat review nits
> test-backend-ops ran n = 100003 for every weight type, K and M. These
> …

### [b13563](https://github.com/ggml-org/llama.cpp/releases/tag/b13563) _(pre-release)_
<sub>2026-12-21 · today</sub>

> <details open>
> Add MoE Cache Warmup (#35301)
> Adds a warmup to populate the MoE cache during model load.
> Enabled by default, disabled with `env LLAMA_MOE_CACHE_WARMUP=0`
> Prevents first requests from prompt processing with empty cache,
> improving E2E TTFT significantly with longer prompts.
> …

### [b13562](https://github.com/ggml-org/llama.cpp/releases/tag/b13562) _(pre-release)_
<sub>2026-12-21 · today</sub>

> <details open>
> opencl: spread the decode GEMV workgroups over the resident slots (#35326)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [convert : support both spellings of minicpm5moe arch (#35397)](https://github.com/ggml-org/llama.cpp/commit/7eac9b583139229f67dffd2c5d50f007d6ced695) | CISC |
| 2026-12-21 | [cuda : fix nvcc build with GCC AMX intrinsics (#34991)](https://github.com/ggml-org/llama.cpp/commit/00c5b836c6a6e4ba8ce16d5f3c3632da7a8fc560) | neurodroid |
| 2026-12-21 | [ggml : forward graph_optimize through meta backend (#35367)](https://github.com/ggml-org/llama.cpp/commit/ca717f3052fc52acb9c0849df901ced6dab34150) | am17an |
| 2026-12-21 | [moe-cache : start documenting various environment variables (#35385)](https://github.com/ggml-org/llama.cpp/commit/927f2a29acedd486d0fdd1c8802d012ae5078389) | sanmai |
| 2026-12-21 | [CUDA : fix internal ops crash on older drivers, unify runtime and ver…](https://github.com/ggml-org/llama.cpp/commit/23bf97ce2b99102323f88d582c06dcdbdf1eac7d) | sanmai |
| 2026-12-21 | [CUDA: add a mul_mat path for very small K (#35314)](https://github.com/ggml-org/llama.cpp/commit/223a76a1f31bb95728a96ea5278a11c5f469a9c3) | KI3P |
| 2026-12-21 | [server : allocate VRAM for mmproj with --moe-cache-fit and --fit off …](https://github.com/ggml-org/llama.cpp/commit/d106dbe71754139eb02cee17317ee915e8ffc0cd) | gsquarediv |
| 2026-12-21 | [Add MoE Cache Warmup (#35301)](https://github.com/ggml-org/llama.cpp/commit/cf11ccf42ac683a251039bb1353d98f52855d5b3) | Beinsezii |
| 2026-12-21 | [opencl: spread the decode GEMV workgroups over the resident slots (#3…](https://github.com/ggml-org/llama.cpp/commit/d0a75b311e636c2aee571ba7ef0b555a60370523) | wanghqc |
| 2026-12-21 | [opencl: add MUL_MAT_ID support for IQ experts, with an int8 dot prefi…](https://github.com/ggml-org/llama.cpp/commit/307e7ab8bbf98e55f388b3fda997ff3b2d69463d) | wanghqc |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
