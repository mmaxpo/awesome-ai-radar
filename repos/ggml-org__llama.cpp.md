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
| ⭐ **Stars** | 141.6k |
| 🍴 **Forks** | 28.3k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 56% · C 17% · Python 7% · TypeScript 6% · Cuda 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13898](https://github.com/ggml-org/llama.cpp/releases/tag/b13898) — 2027-01-02 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 558.6 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13898](https://github.com/ggml-org/llama.cpp/releases/tag/b13898) _(pre-release)_
<sub>2027-01-02 · today</sub>

> <details open>
> cuda : support non-contiguous I64 in ggml_cuda_cpy (#35454)
> * cuda : support non-contiguous I64 in ggml_cuda_cpy
> * vulkan : add 64-bit copy shaders (cpy_64 / contig_cpy_64)
> ---------
> Co-authored-by: fokinfs <fokinfs@student.bmstu.ru>
> …

### [b13895](https://github.com/ggml-org/llama.cpp/releases/tag/b13895) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> chat : pass add_generation_prompt to Jinja when false (#36520)
> * chat : pass add_generation_prompt to Jinja when false
> Assisted-by: OpenAI Codex
> * tests : remove
> ---------
> …

### [b13894](https://github.com/ggml-org/llama.cpp/releases/tag/b13894) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> CUDA: use aligned 32-bit loads for MXFP4 in MMVQ and MMQ (#36172)
> * CUDA: use aligned 32-bit loads for MXFP4 in MMVQ and MMQ
> Assisted-by: Gemini 4 Neon
> * cuda : keep AMD MXFP4 MMVQ configs at vdr=2
> Per review:
> …

### [b13893](https://github.com/ggml-org/llama.cpp/releases/tag/b13893) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> jinja : unify string default filter with default_value (#36493)
> Replace the duplicate string default handler with default_value so keyword
> arguments and undefined fallbacks work on strings too, and validate kwargs.
> Assisted-by: Gemini Hydrogen
> </details>
> …

### [b13888](https://github.com/ggml-org/llama.cpp/releases/tag/b13888) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> jinja : count characters instead of bytes in string length, index, slice and loops (#36396)
> * jinja : count characters instead of bytes in string length, index, slice and loops
> Assisted-by: Claude Opus 5.6
> * jinja : simplify UTF-8 character helpers
> Assisted-by: Claude Opus 5.6
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [tests : use the OUT_PROD error limit in test_out_prod_epilogue (#36569)](https://github.com/ggml-org/llama.cpp/commit/38004c66c115636ed1c281e4f0d941f1da4bd963) | am17an |
| 2027-01-02 | [gguf-py : reset tensor alignment when removing general.alignment (#36…](https://github.com/ggml-org/llama.cpp/commit/d8a345574c7de8e13d805ac59fad05e4cb70b2e6) | RanoGames |
| 2027-01-02 | [gguf-py : handle bracketed chat templates in gguf-new-metadata (#36522)](https://github.com/ggml-org/llama.cpp/commit/de5790a8d52c3d12ec20127ac2181967ebb578bc) | RanoGames |
| 2027-01-02 | [convert : fix CogVLM conversion (#36549)](https://github.com/ggml-org/llama.cpp/commit/ffa652ee935063f5d6d49d90062c9ce9b0474667) | NicolasDuran |
| 2027-01-02 | [ggml-alloc : don't reuse a broadcast src in place (#35455)](https://github.com/ggml-org/llama.cpp/commit/87ef6595c49b65301640336671e7324e366ea6ef) | jeffbolznv |
| 2027-01-02 | [vulkan: rewrite graph_optimize with fusion groups and a wave schedule…](https://github.com/ggml-org/llama.cpp/commit/3173ef6f8fe7f11dd5ec32b29fc9fa77fd645453) | jeffbolznv |
| 2027-01-02 | [vulkan: SSM_SCAN and GDN as anchor nodes (#36244)](https://github.com/ggml-org/llama.cpp/commit/d764f8791d62c187ddf01b694983c92a4c8524ef) | jeffbolznv |
| 2027-01-02 | [vulkan: read whole rows as vec4s in the small-K matmul (#36229)](https://github.com/ggml-org/llama.cpp/commit/63471a77a56de326244279d12ada0619c8bc78d3) | jeffbolznv |
| 2027-01-02 | [vulkan: use a constant head ratio for attention tiles with several to…](https://github.com/ggml-org/llama.cpp/commit/e2943ca4a1e2013329639bd1d51c0c80f803d0ad) | jeffbolznv |
| 2027-01-02 | [cuda : add fused single-block radix TOP_K kernel (#36394)](https://github.com/ggml-org/llama.cpp/commit/b65beb749ecc59eb38139a82c4c473dda7c01584) | LLLeix |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
