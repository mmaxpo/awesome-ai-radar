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
| ⭐ **Stars** | 141.2k |
| 🍴 **Forks** | 28.1k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 7% · TypeScript 6% · Cuda 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13800](https://github.com/ggml-org/llama.cpp/releases/tag/b13800) — 2026-12-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 555.3 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13800](https://github.com/ggml-org/llama.cpp/releases/tag/b13800) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> ggml-cpu : free AMX buffer with ggml_aligned_free (#34909)
> Co-authored-by: Pascal <admin@serveurperso.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13799](https://github.com/ggml-org/llama.cpp/releases/tag/b13799) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> model : support MTP for K-EXAONE (#36005)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13797](https://github.com/ggml-org/llama.cpp/releases/tag/b13797) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> jinja : support items of any type in join (#36141)
> * jinja : support none and boolean items in join
> Assisted-by: Claude Code
> * jinja : support items of any type in join
> Assisted-by: Claude Code
> …

### [b13795](https://github.com/ggml-org/llama.cpp/releases/tag/b13795) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> model : bitnet : support Microsoft BitNet b1.58 2B4T (#36177)
> Assisted-by: Claude
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13793](https://github.com/ggml-org/llama.cpp/releases/tag/b13793) _(pre-release)_
<sub>2026-12-29 · today</sub>

> <details open>
> CUDA: 16-byte vector paths for the DSV4_HC_PRE and DSV4_HC_POST prompt kernels (#36036)
> The scalar kernels give each thread one element, with 64-bit index math
> per element. For BF16 streams that is a 2-byte load per thread.
> Add vector kernels in which each thread handles 16 bytes of a row: 8 BF16
> or 4 F32 values. They cover the identity comb of DSV4_HC_POST and the
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [spark : add Spark2.6 chat template and 4B type label (#35863)](https://github.com/ggml-org/llama.cpp/commit/2342220a621866a309498e003a894d5083ec8909) | dongjiang1989 |
| 2026-12-29 | [ggml-cpu : free AMX buffer with ggml_aligned_free (#34909)](https://github.com/ggml-org/llama.cpp/commit/3234c400b5191de9bab75da54f77ef7c700f6f34) | omollohzack |
| 2026-12-29 | [model : support MTP for K-EXAONE (#36005)](https://github.com/ggml-org/llama.cpp/commit/4855beff56b2e741b77ff71b808f42189af8df03) | Godmook |
| 2026-12-29 | [convert : remove duplicated code from the EXAONE converters (#36002)](https://github.com/ggml-org/llama.cpp/commit/ded322833f4b9dc27aa469deaaf67174914e224d) | Godmook |
| 2026-12-29 | [jinja : support items of any type in join (#36141)](https://github.com/ggml-org/llama.cpp/commit/52df7c2ec049388326a0c898f5505a6d41b52dd3) | selvaganesh19 |
| 2026-12-29 | [convert : handle the transformers 5 config of GPT-NeoX and Nemotron-H…](https://github.com/ggml-org/llama.cpp/commit/c21d3b2a98bdb7452ac21a34f180ea84c5fe712e) | kangtegong |
| 2026-12-29 | [model : bitnet : support Microsoft BitNet b1.58 2B4T (#36177)](https://github.com/ggml-org/llama.cpp/commit/b20d25c0039729d5377509de1e1cd3fb6fe7e910) | spacecat1987 |
| 2026-12-29 | [gguf-py : preserve custom alignment in every GGUF shard (#36147)](https://github.com/ggml-org/llama.cpp/commit/ce54623002ad98e7dca6620e43af2a5ca1086a73) | RanoGames |
| 2026-12-29 | [CUDA: 16-byte vector paths for the DSV4_HC_PRE and DSV4_HC_POST promp…](https://github.com/ggml-org/llama.cpp/commit/e7cf044795a45a80a7882f2399a462ab7135e521) | am17an |
| 2026-12-28 | [opencl : fix flash attention on Intel GPUs with a context of 2048 or …](https://github.com/ggml-org/llama.cpp/commit/4ce0974e706b419540b3b3e94d08210963761654) | blackicon-eth |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
