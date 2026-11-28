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
| ⭐ **Stars** | 136.5k |
| 🍴 **Forks** | 26.2k |
| 🐞 **Open issues + PRs** | [2.7k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12833](https://github.com/ggml-org/llama.cpp/releases/tag/b12833) — 2026-11-28 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 509.4 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12833](https://github.com/ggml-org/llama.cpp/releases/tag/b12833) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> webgpu : add CONV_TRANSPOSE_1D support (#32719)
> * webgpu : add CONV_TRANSPOSE_1D support
> * webgpu : remove redundant CONV_TRANSPOSE_1D checks
> </details>
> **Website:**
> …

### [b12832](https://github.com/ggml-org/llama.cpp/releases/tag/b12832) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> ggml : add CONCAT backward pass (#32151)
> Each input's gradient is a view of the output gradient at its offset
> along dim, made contiguous.
> Mark a and b as params so grad mode checks the op, with grad_nmax raised
> to 40000 to keep the default shapes. The output is weighted by random
> …

### [b12831](https://github.com/ggml-org/llama.cpp/releases/tag/b12831) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> ggml-cpu: optimize s390x vector intrinsic (#32253)
> Signed-off-by: Aaron Teo <aaron.teo1@ibm.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b12830](https://github.com/ggml-org/llama.cpp/releases/tag/b12830) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> chat : Allow K2 Horizon tool call during thought (#32993)
> Allow tool calls that would otherwise appear inside reasoning/thinking blocks for K2 Horizon.
> K2 Horizon models can emit tool calls without closing the thinking block. Without this
> fix the parser would only stop on explicit end tag, and the tool call was lost without
> executing. With this PR we now end reasoning before the tool call starts.
> …

### [b12828](https://github.com/ggml-org/llama.cpp/releases/tag/b12828) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> model : expand Inkling 2 tau after embeddings (#33186)
> * model : inkling2 expand tau after the embeddings
> * model : build inkling2 embeddings before tau
> </details>
> **Website:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [server tests : add small-test, a 95M multimodal fixture covering tool…](https://github.com/ggml-org/llama.cpp/commit/16f090f92c0e2ac6dfddcaf93589a9b158c598c7) | ServeurpersoCom |
| 2026-11-28 | [agents: rework, add instruction for writing human-facing messages (#3…](https://github.com/ggml-org/llama.cpp/commit/3cadf644b73227331a55bd80b0959ca6a13fc775) | ngxson |
| 2026-11-28 | [HIP: few-row MMQ with WMMA for RDNA3.5 (#32224)](https://github.com/ggml-org/llama.cpp/commit/8d19519d4a956485a4bc8b513d724b735ca7546e) | am17an |
| 2026-11-28 | [TP: can assign data to single device (#32983)](https://github.com/ggml-org/llama.cpp/commit/dc8e7ebf5b42dc2bd82c8614a9e63d5541332f46) | JohannesGaessler |
| 2026-11-28 | [CUDA: fix dp4a MMQ compiler hint for CUDA 13 (#33064)](https://github.com/ggml-org/llama.cpp/commit/17580c6f2bda674f7490279725ad916f10ac45da) | mathesonlj16-eng |
| 2026-11-28 | [webgpu : add CONV_TRANSPOSE_1D support (#32719)](https://github.com/ggml-org/llama.cpp/commit/31b1752ed2019a89dc9957d7880f74db9c1384e5) | LeON-Nie-code |
| 2026-11-28 | [ggml : add CONCAT backward pass (#32151)](https://github.com/ggml-org/llama.cpp/commit/2477ee0b614105f2a5198a703ce7469fed477a20) | gianni-cor |
| 2026-11-28 | [ggml-cpu: optimize s390x vector intrinsic (#32253)](https://github.com/ggml-org/llama.cpp/commit/16973692154704aff30c0441d2a6946ba461cece) | taronaeo |
| 2026-11-28 | [chat : Allow K2 Horizon tool call during thought (#32993)](https://github.com/ggml-org/llama.cpp/commit/f16e79da8921a6ad8e6499a68b27d109c5716a0a) | jaredmeaux |
| 2026-11-28 | [tests : use the fused mul_mat tolerance for LOOP_CTRL (#33238)](https://github.com/ggml-org/llama.cpp/commit/0c2209c88b008915927a1c0f854d6ecf68ccb77b) | ServeurpersoCom |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
