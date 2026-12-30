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
| ⭐ **Stars** | 141.3k |
| 🍴 **Forks** | 28.1k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 7% · TypeScript 6% · Cuda 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13815](https://github.com/ggml-org/llama.cpp/releases/tag/b13815) — 2026-12-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 556.0 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13815](https://github.com/ggml-org/llama.cpp/releases/tag/b13815) _(pre-release)_
<sub>2026-12-30 · today</sub>

> <details open>
> vulkan : use 2 rows for multi-column K-quant MMVQ on Intel Xe2 Mesa (#35836)
> * vulkan : use 2 rows for multi-column K-quant MMVQ on Intel Xe2 Mesa
> Assisted-by: Gemini
> * vulkan : use 2 rows for Q6_K MMVQ on Xe2 Mesa only from 4 columns
> Assisted-by: Claude Opus 5.6
> …

### [b13813](https://github.com/ggml-org/llama.cpp/releases/tag/b13813) _(pre-release)_
<sub>2026-12-30 · today</sub>

> <details open>
> dflash : slice output rows in draft graphs to fix reserve buffer bloat (#33537)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13812](https://github.com/ggml-org/llama.cpp/releases/tag/b13812) _(pre-release)_
<sub>2026-12-30 · today</sub>

> <details open>
> openvino: fixes, perf improvements, speculative decoding fixes, CPU offload, NPU vision input (#36281)
> * ggml-openvino : skip the compile lock on NPU cache hits
> With GGML_OPENVINO_RELEASE_WEIGHTS enabled, ov_graph_compute_static()
> used to take the shared compilation mutex after every inference to
> release the host weights. Even a cached decode that had already finished
> …

### [b13810](https://github.com/ggml-org/llama.cpp/releases/tag/b13810) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> mtmd : use direct depthwise conv in mobilenetv5 (#36115)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13809](https://github.com/ggml-org/llama.cpp/releases/tag/b13809) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> server : use the /completion media marker in /apply-template prompts (#36133)
> Assisted-by: Codex
> </details>
> **Website:**
> - <https://llama.app>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [ci : build the OpenCL backend without the Adreno kernels (#36254)](https://github.com/ggml-org/llama.cpp/commit/2f90a7aabacd3f91af8b36eac0fc86806883a325) | wanghqc |
| 2026-12-30 | [quantize : advance layer counters for manual tensor-type overrides (#…](https://github.com/ggml-org/llama.cpp/commit/1e03720e2f07cf55b5f6bbd9e0d3d1f41dabbdb1) | Grar00t |
| 2026-12-30 | [vulkan : fix quantize_q8_1 for subgroup sizes below 8 (#35980)](https://github.com/ggml-org/llama.cpp/commit/c3c7c8e760634b7599e2ddbe7ed07e7f65f40607) | LemonMarzipan |
| 2026-12-30 | [metal : fix tensor metallib build with `GGML_METAL_MACOSX_VERSION_MIN…](https://github.com/ggml-org/llama.cpp/commit/f72d445ad04e8637cc9c0b1a91f8ddf5bd154cdf) | nexustar |
| 2026-12-30 | [sycl: include block_q4_0 in fg_reorder_layout (#35569)](https://github.com/ggml-org/llama.cpp/commit/02ee8be7c863466cc11865b0177b7738d285aaf6) | seekingtw |
| 2026-12-30 | [HIP: classify gfx1011 as RDNA1 (#36072)](https://github.com/ggml-org/llama.cpp/commit/2fead039fe2fd66454700420662ccb7132ef6f09) | JohannesGaessler |
| 2026-12-30 | [vulkan : use 2 rows for multi-column K-quant MMVQ on Intel Xe2 Mesa (…](https://github.com/ggml-org/llama.cpp/commit/68ce80193ffd7c679953756ccc2c1d6486b7ad9d) | errikozz |
| 2026-12-30 | [requirements : require protobuf 7.36.1 for sentencepiece 0.2.3 (#36224)](https://github.com/ggml-org/llama.cpp/commit/6f307ed553de21f8b0164268d3d32fafea76cef9) | kangtegong |
| 2026-12-30 | [dflash : slice output rows in draft graphs to fix reserve buffer bloa…](https://github.com/ggml-org/llama.cpp/commit/f7415fd02db02b0b1e0285cebf85ea1eddb6130c) | LLLeix |
| 2026-12-30 | [openvino: fixes, perf improvements, speculative decoding fixes, CPU o…](https://github.com/ggml-org/llama.cpp/commit/e5a20b0c0a5a891c64dcd2b03514d39d8821fbe6) | yzhou51 |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
