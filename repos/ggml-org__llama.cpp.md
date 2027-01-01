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
| ⭐ **Stars** | 141.5k |
| 🍴 **Forks** | 28.3k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 56% · C 17% · Python 7% · TypeScript 6% · Cuda 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13880](https://github.com/ggml-org/llama.cpp/releases/tag/b13880) — 2027-01-01 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 557.6 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13880](https://github.com/ggml-org/llama.cpp/releases/tag/b13880) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> opencl: bug fix for Adreno A6x, write the q4_0 noshuffle GEMM output through the parent buffer (#36357)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13879](https://github.com/ggml-org/llama.cpp/releases/tag/b13879) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> llama : graph arenas per topology, with schedulers that share the compute buffers (#31156)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13877](https://github.com/ggml-org/llama.cpp/releases/tag/b13877) _(pre-release)_
<sub>2027-01-01 · today</sub>

> <details open>
> opencl : speed up flash attention decode for GQA 2 at head size 128 (#36408)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13876](https://github.com/ggml-org/llama.cpp/releases/tag/b13876) _(pre-release)_
<sub>2026-12-31 · today</sub>

> <details open>
> sycl: stop the DPAS FA kernel at the end of each grouped K/V row list (#36074)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13875](https://github.com/ggml-org/llama.cpp/releases/tag/b13875) _(pre-release)_
<sub>2026-12-31 · today</sub>

> <details open>
> jinja : support the le test and comparison aliases in filters (#36435)
> Assisted-by: OpenAI Codex
> </details>
> **Website:**
> - <https://llama.app>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [mtmd : limit audio duration in helper decode (#36168)](https://github.com/ggml-org/llama.cpp/commit/7f5d6806daf908a21f9ce87afc5ef23eb6e5086e) | Quchaosheng |
| 2027-01-01 | [vulkan: remove hand fusion logic for rms_norm (#35720)](https://github.com/ggml-org/llama.cpp/commit/96af9c8e94ce317101f2f38f013babd1759cc28a) | jeffbolznv |
| 2027-01-01 | [vulkan : use more matmul split-k on Intel (#36411)](https://github.com/ggml-org/llama.cpp/commit/6515fc4bd96fbd8631027319b1a6be75eb0bf7d9) | 0cc4m |
| 2027-01-01 | [CUDA: multiply the Q8_1 tile scales in FP32 without MMA (#36369)](https://github.com/ggml-org/llama.cpp/commit/f12b646319d9a6e8be809279c3611802f66bb8d5) | am17an |
| 2027-01-01 | [webgpu : avoid f16 overflow in Flash Attention by scaling Q before th…](https://github.com/ggml-org/llama.cpp/commit/f36c8ea8aaa17776eee592b20c1fd52eb324c262) | LeON-Nie-code |
| 2027-01-01 | [opencl: bug fix for Adreno A6x, write the q4_0 noshuffle GEMM output …](https://github.com/ggml-org/llama.cpp/commit/2836c22f36f803f83b7bf6804f52f3d8ace96562) | wanghqc |
| 2027-01-01 | [llama : graph arenas per topology, with schedulers that share the com…](https://github.com/ggml-org/llama.cpp/commit/9965d267ddb48a24f3031691528c0a02b622bd99) | am17an |
| 2027-01-01 | [opencl : use UTF-8 when embedding kernels on non-UTF-8 hosts (#36367)](https://github.com/ggml-org/llama.cpp/commit/87e4d57f669813d59171ad93691d0dba8f420a7a) | Tiny-Pickle-Rick |
| 2027-01-01 | [opencl : speed up flash attention decode for GQA 2 at head size 128 (…](https://github.com/ggml-org/llama.cpp/commit/2dfe4b4aae1dbb0a23d72d780fe470e8ea7968ee) | blackicon-eth |
| 2026-12-31 | [sycl: stop the DPAS FA kernel at the end of each grouped K/V row list…](https://github.com/ggml-org/llama.cpp/commit/6ea86e84164929ef675bc0dbbfaef131f9117427) | oalterg |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
