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
| ⭐ **Stars** | 140.2k |
| 🍴 **Forks** | 27.6k |
| 🐞 **Open issues + PRs** | [3.3k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13604](https://github.com/ggml-org/llama.cpp/releases/tag/b13604) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 546.7 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13604](https://github.com/ggml-org/llama.cpp/releases/tag/b13604) _(pre-release)_
<sub>2026-12-22 · today</sub>

> <details open>
> vulkan : enable multi_add fusion without RTE fp16 support (#34494)
> Assisted-by: Claude
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13603](https://github.com/ggml-org/llama.cpp/releases/tag/b13603) _(pre-release)_
<sub>2026-12-22 · today</sub>

> <details open>
> models: minimax-01: reject full_attention_interval=0 (divide-by-zero on GGUF load) (#35489)
> Assisted-by: Muse Code
> Co-authored-by: richwomanbtc <richwomanbtc@users.noreply.github.com>
> </details>
> **Website:**
> …

### [b13602](https://github.com/ggml-org/llama.cpp/releases/tag/b13602) _(pre-release)_
<sub>2026-12-22 · today</sub>

> <details open>
> llama : accept ACCEL devices for CPU layers in the fused op probe (#35519)
> Signed-off-by: Aaron Teo <aaron.teo1@ibm.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13599](https://github.com/ggml-org/llama.cpp/releases/tag/b13599) _(pre-release)_
<sub>2026-12-22 · today</sub>

> <details open>
> vulkan: enable the Xe flash attention prefill path on Alchemist dGPUs (#34423)
> * vulkan: enable the Xe flash attention prefill path on Alchemist dGPUs
> * clean up code and comments, add mask flag to xe fa key
> ---------
> Co-authored-by: Ruben Ortlam <rortlam@redhat.com>
> …

### [b13598](https://github.com/ggml-org/llama.cpp/releases/tag/b13598) _(pre-release)_
<sub>2026-12-22 · today</sub>

> <details open>
> metal : remove MetalKit framework from ggml-metal (#34287)
> This commit removes the MetalKit framework from the ggml-metal backend.
> The motivation for this is that nothing from MetalKit is used in the
> backend as far as I can tell.
> </details>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [opencl: look for the Adreno kernel library next to the backend first …](https://github.com/ggml-org/llama.cpp/commit/de66854b32405bd7a174e32a4b7f6782cc960ed9) | wanghqc |
| 2026-12-22 | [opencl: sparse flash attention for the n_kv_max hint (qwen4exp) (#35463)](https://github.com/ggml-org/llama.cpp/commit/a174399404ab4b8f12e85a8bd2e0a3588ca8dc21) | wanghqc |
| 2026-12-22 | [opencl: one program per kernel where the compiler cannot hold several…](https://github.com/ggml-org/llama.cpp/commit/152428f15f7832dbaf58f46707519f1e1f6533f9) | wanghqc |
| 2026-12-22 | [CUDA: allow non contiguous src0 in IM2COL (#35469)](https://github.com/ggml-org/llama.cpp/commit/892a853fd86852ea26e14c68d1202954b8b4b12d) | IMbackK |
| 2026-12-22 | [ggml : rotate the meta compute views of buffers only used as sources …](https://github.com/ggml-org/llama.cpp/commit/726e634cfb82f96a1c9ff11e77cdb1fd63550fa0) | am17an |
| 2026-12-22 | [models: nemotron-h: reject ssm group_count=0 (divide-by-zero on GGUF …](https://github.com/ggml-org/llama.cpp/commit/2335c5adfb85b206ee86e72d1f9a94ebae9241e7) | richwomanbtc |
| 2026-12-22 | [fit : measure DFlash draft contexts, keep the draft ubatch in --moe-c…](https://github.com/ggml-org/llama.cpp/commit/841b0c287c4d92a90a6b4dd26bb44b3ae759ff78) | am17an |
| 2026-12-22 | [cuda : BF16 for the gated delta net decode fusions (#34787)](https://github.com/ggml-org/llama.cpp/commit/127699c614315eb978a84fc39c63f7fea3c3cec6) | anujj |
| 2026-12-22 | [ggml-cpu : Add SVE i8mm path for ggml_vec_dot_q8_0_q8_0 (#33545)](https://github.com/ggml-org/llama.cpp/commit/a5074439f42d19183a44fc3ee4ede317eb61c599) | abhijain1204fujitsu |
| 2026-12-22 | [CUDA: use mma data layout for dp4a MMQ (#35431)](https://github.com/ggml-org/llama.cpp/commit/2cd6e67b0bc936324b0bc118ce43cfc77c344e70) | JohannesGaessler |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
