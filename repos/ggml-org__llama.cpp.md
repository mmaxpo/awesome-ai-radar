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
| ⭐ **Stars** | 140.9k |
| 🍴 **Forks** | 28.0k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 56% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13729](https://github.com/ggml-org/llama.cpp/releases/tag/b13729) — 2026-12-27 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 552.2 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13729](https://github.com/ggml-org/llama.cpp/releases/tag/b13729) _(pre-release)_
<sub>2026-12-27 · today</sub>

> <details open>
> vulkan: implement mmvq for iq2_xxs, iq2_xs, iq2_s, iq3_xxs, iq3_s and iq4_nl (#34121)
> * vulkan: implement mmvq for iq2_xxs, iq2_xs, iq2_s, iq3_xxs, iq3_s and iq4_nl
> Assisted-by: Claude Opus 5.5
> Assisted-by: OpenAI Codex (GPT-6)
> * vulkan: keep single-token IQ2 and IQ3 mat-vec on the dequant path on AMD
> …

### [b13728](https://github.com/ggml-org/llama.cpp/releases/tag/b13728) _(pre-release)_
<sub>2026-12-27 · today</sub>

> <details open>
> SYCL: copy same-device tensors with a plain memcpy (#35865)
> Co-authored-by: cwriter <cwriter@localhost>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13727](https://github.com/ggml-org/llama.cpp/releases/tag/b13727) _(pre-release)_
<sub>2026-12-27 · today</sub>

> <details open>
> sycl: decode IQ4_NL/IQ4_XS codes with bit logic instead of a table (#35201)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13726](https://github.com/ggml-org/llama.cpp/releases/tag/b13726) _(pre-release)_
<sub>2026-12-27 · today</sub>

> <details open>
> opencl : avoid direct clCreateBufferWithProperties call in Conv3D_GMEM (#35899)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13725](https://github.com/ggml-org/llama.cpp/releases/tag/b13725) _(pre-release)_
<sub>2026-12-27 · today</sub>

> <details open>
> common : fix --moe-cache-fit giving up early (#35961)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [CUDA: use strided batched GEMM for MUL_MAT broadcast across dim 3 (#3…](https://github.com/ggml-org/llama.cpp/commit/3c13a6e30951f860e91391cc898ed1407daa3c73) | ServeurpersoCom |
| 2026-12-27 | [sycl: overlap K/V staging with compute in the DPAS decode FA kernel (…](https://github.com/ggml-org/llama.cpp/commit/b9ecced53a90bd349b6769a10e58b0aaeb853ca3) | oalterg |
| 2026-12-27 | [vulkan: implement mmvq for iq2_xxs, iq2_xs, iq2_s, iq3_xxs, iq3_s and…](https://github.com/ggml-org/llama.cpp/commit/a7309679fed956cbe27856a5e013835b8c658db5) | Cinderella-Man |
| 2026-12-27 | [SYCL: copy same-device tensors with a plain memcpy (#35865)](https://github.com/ggml-org/llama.cpp/commit/3aac6b7107c80316abaf2920ec48f579485fca27) | cwriter |
| 2026-12-27 | [sycl: decode IQ4_NL/IQ4_XS codes with bit logic instead of a table (#…](https://github.com/ggml-org/llama.cpp/commit/cda1baf93966fbd8e9a773ff14061cc2c0ffbbff) | NeonDrift1 |
| 2026-12-27 | [opencl : avoid direct clCreateBufferWithProperties call in Conv3D_GME…](https://github.com/ggml-org/llama.cpp/commit/5ddea817bd72a4963cc769c8c81ca11a7e0a6b40) | kurquhar |
| 2026-12-26 | [common : fix --moe-cache-fit giving up early (#35961)](https://github.com/ggml-org/llama.cpp/commit/3bc92c8914db251f1eab3c01feddd2162ec3a71c) | sanmai |
| 2026-12-26 | [sycl: use DPAS for F16 KV decode on Xe2 at head size 128 (#35447)](https://github.com/ggml-org/llama.cpp/commit/69018f9521668d3f3d025e188628626a324084f9) | oalterg |
| 2026-12-26 | [vulkan: use one subgroup reduction per token in GATED_DELTA_NET (#35618)](https://github.com/ggml-org/llama.cpp/commit/a08d6ab729313aececdd998b2c803edce9600b87) | jeffbolznv |
| 2026-12-26 | [models(granite): skip residual scale = 1.0f (#35790)](https://github.com/ggml-org/llama.cpp/commit/358311e5fea241d3d7ab045218a7d758f88ca475) | taronaeo |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
