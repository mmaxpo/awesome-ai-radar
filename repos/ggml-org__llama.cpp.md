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
| ⭐ **Stars** | 138.8k |
| 🍴 **Forks** | 27.0k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 536.1 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) _(pre-release)_
<sub>2026-12-11 · today</sub>

> <details open>
> vulkan : support LIGHTNING_INDEXER on devices without fp16 (#33937)
> * vulkan : support LIGHTNING_INDEXER on devices without fp16
> Assisted-by: Claude Opus 5.5
> * vulkan : compute the exact lightning indexer shared memory size
> Assisted-by: Claude Opus 5.5
> …

### [b13170](https://github.com/ggml-org/llama.cpp/releases/tag/b13170) _(pre-release)_
<sub>2026-12-11 · today</sub>

> <details open>
> rpc : do not run custom ops on the server (#34302)
> The op params of a custom op are client pointers: a function and its
> userdata, or the id string of an internal op. The server called the
> backend supports_op on them, and the CPU backend read the id string of
> ggml_internal_top_k_rows (qwen4exp) at a client address: the
> …

### [b13159](https://github.com/ggml-org/llama.cpp/releases/tag/b13159) _(pre-release)_
<sub>2026-12-11 · today</sub>

> <details open>
> ggml-cpu : add RVV dot products for F16 and F8_E4M3 (#33440)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> <details open>
> moe-cache : look up and fill the cache within the graph (#33963)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13145](https://github.com/ggml-org/llama.cpp/releases/tag/b13145) _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> <details open>
> deepseek41: prompt processing optimization (#33578)
> * deepseek41: prompt processing optimization
> * deepseek41 : fix multi-ubatch SWA masking and rollback margin
> Assisted-by: Antigravity
> * deepseek41: added support for the DSpark model
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [ggml: grow the scheduler in place instead of recreating it (#34398)](https://github.com/ggml-org/llama.cpp/commit/2ce91a907516f72be176f3bd9eb39a578b033060) | ServeurpersoCom |
| 2026-12-11 | [opencl: perf regression fix for Adreno A7x, unflatten the cpy destina…](https://github.com/ggml-org/llama.cpp/commit/cbd1574123ad169b0cb8aaa6f0d477728418db36) | wanghqc |
| 2026-12-11 | [server : reject RANK pooling on /embeddings and /v1/embeddings (#30068)](https://github.com/ggml-org/llama.cpp/commit/cc063c92ce1f190ae0613dc6128f3bfe85f20e5f) | Shreesh-Sree |
| 2026-12-11 | [ggml-cpu : use __riscv_v to gate RVV code in vec.cpp and vec.h (#34094)](https://github.com/ggml-org/llama.cpp/commit/305f2a129372a0cdaccfb932b28c28e0b84d3376) | merlinwarner-huish |
| 2026-12-11 | [DSpark: avoid using `ggml_cont_1d` for anchors input to improve perf …](https://github.com/ggml-org/llama.cpp/commit/942a5ad1d14fc2790785e9d40c8765d8061c424a) | ruixiang63 |
| 2026-12-11 | [openvino: update to OpenVINO 2026.5.1, CI fixes, GPU and NPU improvem…](https://github.com/ggml-org/llama.cpp/commit/3118aeab4c604f6a9bb958e0230b377101ae1357) | yzhou51 |
| 2026-12-11 | [mtmd: prevent Chatterbox heap overwrite during tensor readback (#33812)](https://github.com/ggml-org/llama.cpp/commit/9a0a0c97b0614a1ac773eb3f7a5e36392bb3fea5) | maxammann |
| 2026-12-11 | [opencl: compute ELU with a Taylor series near zero to pass the small …](https://github.com/ggml-org/llama.cpp/commit/c47b51df1921e6ae554492f97b79733f7207250a) | wanghqc |
| 2026-12-11 | [jinja : support empty and trailing-comma tuple literals (#34382)](https://github.com/ggml-org/llama.cpp/commit/3797e3cf18144b1756c754aa7472776bf2221f2e) | zhouyi-xiaoxiao |
| 2026-12-11 | [model : keep lfm2 logits in embeddings mode (#34407)](https://github.com/ggml-org/llama.cpp/commit/64812a72bed8cc8b4c7430771c0d69cac7f813ad) | tdakhran |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
