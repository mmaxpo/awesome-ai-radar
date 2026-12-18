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
| ⭐ **Stars** | 139.7k |
| 🍴 **Forks** | 27.4k |
| 🐞 **Open issues + PRs** | [3.2k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13435](https://github.com/ggml-org/llama.cpp/releases/tag/b13435) — 2026-12-17 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 544.3 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13435](https://github.com/ggml-org/llama.cpp/releases/tag/b13435) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> common : add --moe-cache-fit to pick the MoE cache arguments (#34318)
> * common : add --moe-cache-fit to pick the MoE cache arguments
> - common_moe_cache_fit sets the arguments that are not given, before the params become model and context params and before --fit: the experts kept in the CPU, --moe-cache-mib, --moe-cache-cpu-share, --load-mode, --threads, --threads-batch and --ubatch-size
> - it reads the memory use from the no-alloc load that --fit uses, the free device memory with the margin of --fit-target, the available RAM, the number of CPUs and the device type, and logs the choices in one block with a command line that gives the same result
> - the handlers of -t, -tb, -ub, -lm and --moe-cache-cpu-share mark their argument as given; a tensor override and a cache size are seen as they are
> …

### [b13433](https://github.com/ggml-org/llama.cpp/releases/tag/b13433) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> models: add Aion Instruct support (#34205)
> * Aion Instruct model conversion.
> Assisted-by: MAI Code 2
> Copilot-Session: 38acba01-b4c6-4bbd-94a5-b00e76ebd44f
> * Aion Instruct model runtime.
> …

### [b13432](https://github.com/ggml-org/llama.cpp/releases/tag/b13432) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> cuda, ggml : fix compiler warnings (#34896)
> * cuda : fix unused variable warnings
> - fattn-mma-f16.cuh: KV_indirection is only used by the multi-stage
>   loading path, so declare it there instead of at function scope
> - mmvf.cu: mark the FP8 path tmpx_gate as maybe_unused, matching the
> …

### [b13418](https://github.com/ggml-org/llama.cpp/releases/tag/b13418) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> CUDA: avoid J=32 MMQ register spills on RDNA3 (#31751)
> * hip : avoid RDNA3 MMQ spills in the J=32 kernel
> * hip : use a constexpr unroll count for the J=32 MMQ loop
> </details>
> **Website:**
> …

### [b13417](https://github.com/ggml-org/llama.cpp/releases/tag/b13417) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> cuda : support noncontiguous inputs for argmax and cross entropy loss (#34591)
> * cuda : support noncontiguous inputs for argmax and cross entropy loss
> Assisted-by: Gemini 4 Hydrogen
> * support non-contiguous inputs for CPU backend
> * fix webgpu _supports_op
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [ui: demo videos carry the page's sound (#35087)](https://github.com/ggml-org/llama.cpp/commit/2af3213395dbb57d926a39caea6b22fbde484e5c) | allozaur |
| 2026-12-18 | [vocab : default clean_spaces to false for exaone-moe (#35060)](https://github.com/ggml-org/llama.cpp/commit/9f7ebbcb92adac5dda02cd4ed6d92e3d796f4567) | Godmook |
| 2026-12-18 | [vocab : add byte fallback path to ugm tokenizer (#34983)](https://github.com/ggml-org/llama.cpp/commit/518320e0f0eaa90701a88be585473e096d24e3b7) | hkiyomaru |
| 2026-12-18 | [ui: keep the share dialog to the Hugging Face sign-in (#35082)](https://github.com/ggml-org/llama.cpp/commit/414ec44fc9d2cb3577891a0d00d0991860e3f0bf) | allozaur |
| 2026-12-18 | [llama : separate the NextN hidden state width from n_embd_out (#34462)](https://github.com/ggml-org/llama.cpp/commit/77ea610b2b9e84cc5b97ba6196b7066d0861f192) | am17an |
| 2026-12-18 | [ggml-hrx: statically link runtime and Loom compiler from source (#34843)](https://github.com/ggml-org/llama.cpp/commit/611fd6b581083b87cd1d6eac6c2c5e4d06973513) | AaronStGeorge |
| 2026-12-18 | [ggml-hrx: NORM, ROPE, GET_ROWS, SOFTMAX (#34244)](https://github.com/ggml-org/llama.cpp/commit/dd0949cb2992678eb81736756b05abaf210813fd) | Geramy |
| 2026-12-18 | [sycl: Replace deprecated functions/forms with SYCL 2020 alternative (…](https://github.com/ggml-org/llama.cpp/commit/4474dd242ba8c8ff7fd4a0bcf3151d9defdfdda1) | mctylr-gh |
| 2026-12-18 | [sycl: leave the XMX mat-vec kernels out of AOT builds without Xe2 dpa…](https://github.com/ggml-org/llama.cpp/commit/752103e9522e2b61f4b71d76f96d0487a1cadb87) | alessandro-guido |
| 2026-12-18 | [vulkan: disable shader compiler IR consistency checks (#35014)](https://github.com/ggml-org/llama.cpp/commit/0222d559afa21279b619545651d846eb41fa760b) | jeffbolznv |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
