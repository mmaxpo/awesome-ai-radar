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
| ⭐ **Stars** | 137.4k |
| 🍴 **Forks** | 26.6k |
| 🐞 **Open issues + PRs** | [2.8k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13007](https://github.com/ggml-org/llama.cpp/releases/tag/b13007) — 2026-12-05 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 529.0 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13007](https://github.com/ggml-org/llama.cpp/releases/tag/b13007) _(pre-release)_
<sub>2026-12-05 · today</sub>

> <details open>
> CUDA: few-row MMQ for F8_E4M3 weights (#33584)
> * CUDA: few-row MMQ for F8_E4M3
> * CUDA: few-row MMQ for F8_E4M3 on Ada and Ampere
> * CUDA: few-row gate checks dim-0 strides and F8 src1 precision
> </details>
> …

### [b13006](https://github.com/ggml-org/llama.cpp/releases/tag/b13006) _(pre-release)_
<sub>2026-12-05 · today</sub>

> <details open>
> vulkan: clamp rms_norm_mul_rope read to avoid OOB (#33705)
> * vulkan: clamp rms_norm_mul_rope read to avoid OOB
> * add comments to mark as workaround
> </details>
> **Website:**
> …

### [b13005](https://github.com/ggml-org/llama.cpp/releases/tag/b13005) _(pre-release)_
<sub>2026-12-05 · today</sub>

> <details open>
> qwen4exp : normalize the MTP hidden input over the full hc*n_embd width (#33778)
> The MTP pre-FC hidden norm (nextn.hnorm) was applied per hc stream, with
> the gammas reshaped to [n_embd, hc]. The vLLM and SGLang Qwen4 MTP apply one
> RMSNorm over the whole hc*n_embd residual and only split it into streams
> afterwards. The GGUF already stores the weight as [hc*n_embd], so no
> …

### [b13004](https://github.com/ggml-org/llama.cpp/releases/tag/b13004) _(pre-release)_
<sub>2026-12-05 · today</sub>

> <details open>
> qwen4exp : MTP eh_proj as one matmul over all streams and tokens (#33702)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13002](https://github.com/ggml-org/llama.cpp/releases/tag/b13002) _(pre-release)_
<sub>2026-12-04 · today</sub>

> <details open>
> hexagon: add support for DSV4_HC_COMB (#33565)
> * hexagon: add DSV4_HC_COMB op
> * hexagon: speed up DSV4_HC_PRE gated sigmoid and fix COMB mdev split
> * hexagon: fix DSV4_HC_COMB DMA-only data path and zero in-loop spills
> * hexagon: convert new DSV4 ops to use dma_pipeline
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [mtmd: enforce no_realloc (#33377)](https://github.com/ggml-org/llama.cpp/commit/489b7443e8611f256bef3bdd0d3344ec4510060d) | ngxson |
| 2026-12-05 | [llama : place Gemma 4 assistant attention heads with the shared targe…](https://github.com/ggml-org/llama.cpp/commit/4066b9d406ec1dd4f82809cd735f515adca607ce) | am17an |
| 2026-12-05 | [rpc : add rdma_cm setup path for IB and iWARP (#28494)](https://github.com/ggml-org/llama.cpp/commit/8ebee8b13e59826b2285b7bafb5c7c6f91a1d38c) | rgerganov |
| 2026-12-05 | [models: early token crop before gate/o_proj in last layer for 5 gated…](https://github.com/ggml-org/llama.cpp/commit/3bf411934ca8e79759b8dd676dfdf0cf6aad3f73) | stornic56 |
| 2026-12-05 | [feat(qwen35): support d2t draft-vocabulary trim for MTP speculative d…](https://github.com/ggml-org/llama.cpp/commit/04b24aa534b51bb268162bf5e80bc9c81a3a5dbe) | Shreesh-Sree |
| 2026-12-05 | [ggml-cpu: split f8_e4m3 into generic and arch-specific impl (#33714)](https://github.com/ggml-org/llama.cpp/commit/76c413c70ea3d0db568f580de0c218c9f54b31ee) | taronaeo |
| 2026-12-05 | [CUDA: few-row MMQ for F8_E4M3 weights (#33584)](https://github.com/ggml-org/llama.cpp/commit/8f50b1db9a53059029f35bb6ae0084c01cee7b0b) | anujj |
| 2026-12-05 | [vulkan: clamp rms_norm_mul_rope read to avoid OOB (#33705)](https://github.com/ggml-org/llama.cpp/commit/0379ee269bce6accf30c7f09a2eb81d1ecf21ddf) | 0cc4m |
| 2026-12-05 | [qwen4exp : normalize the MTP hidden input over the full hc*n_embd wid…](https://github.com/ggml-org/llama.cpp/commit/0a069810e605f3d5486bfea489164dba46647614) | am17an |
| 2026-12-05 | [qwen4exp : MTP eh_proj as one matmul over all streams and tokens (#33…](https://github.com/ggml-org/llama.cpp/commit/a105b192467c08611c1a00aec4f322bb947275ee) | am17an |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
