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
| ⭐ **Stars** | 136.6k |
| 🍴 **Forks** | 26.2k |
| 🐞 **Open issues + PRs** | [2.7k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12845](https://github.com/ggml-org/llama.cpp/releases/tag/b12845) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 509.6 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12845](https://github.com/ggml-org/llama.cpp/releases/tag/b12845) _(pre-release)_
<sub>2026-11-29 · today</sub>

> <details open>
> webgpu: apply the weight scale of MUL_MAT and MUL_MAT_ID (#33266)
> * webgpu : apply the weight scale of MUL_MAT and MUL_MAT_ID
> Since #28898 a MUL_MAT or MUL_MAT_ID that carries a weight scale is
> rejected by supports_op, so scaled weights (NVFP4 experts, the Q8_0
> experts of Gemma 4) are placed in host memory and run on the CPU.
> …

### [b12844](https://github.com/ggml-org/llama.cpp/releases/tag/b12844) _(pre-release)_
<sub>2026-11-29 · today</sub>

> <details open>
> gemma4 : fix 12B model size label (#33275)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b12843](https://github.com/ggml-org/llama.cpp/releases/tag/b12843) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> Honor --chunks when using llama-perplexity with --kl-divergence (#32257)
> * Honour --chunks when using --kl-divergence
> * Fix formatting
> </details>
> **Website:**
> …

### [b12842](https://github.com/ggml-org/llama.cpp/releases/tag/b12842) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> unicode : speed up tokenization (#33164)
> * unicode : speed up tokenization
> * unicode : remove always-true asserts, pass byte_encode explicitly in test
> * unicode : remove always-true asserts, pass byte_encode explicitly in test
> </details>
> …

### [b12840](https://github.com/ggml-org/llama.cpp/releases/tag/b12840) _(pre-release)_
<sub>2026-11-28 · today</sub>

> <details open>
> metal : keep ADD chain fusion independent of batch size (#33217)
> The ADD chain fusion packs the addends only when they share a layout and a backend buffer. A bias add and a residual add share a layout only for single-token batches, and live in different buffers, so the packing and the following node reorder depend on the ubatch size. The scheduler reserves one graph and aborts on an unexpected reallocation when the node order changes, for example with nemotron_h.
> Require all addends in a chain to live in the same backend buffer in both the structural and the full checks.
> Tested with test-llama-context (nemotron_h-dense.gguf, GGML_SCHED_DEBUG_REALLOC=1), test-metal-graph-optimize, test-fusion against tests/fusion/MTL.csv, and llama-speculative on m5-1 at 4- and 16-row verification batches.
> Assisted-by: dsh:llama.cpp/ggml-org/DeepSeek-V4.1-Flash-1017-GGUF (Mac Studio, M5 Ultra, 256GB)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [webgpu: apply the weight scale of MUL_MAT and MUL_MAT_ID (#33266)](https://github.com/ggml-org/llama.cpp/commit/b80ec40d090c71399d9eb42eed17f4575ddef97c) | ServeurpersoCom |
| 2026-11-29 | [gemma4 : fix 12B model size label (#33275)](https://github.com/ggml-org/llama.cpp/commit/db1165480c214ae0634bb6ad8a6ddc3783f6022b) | nikwen |
| 2026-11-28 | [Honor --chunks when using llama-perplexity with --kl-divergence (#32257)](https://github.com/ggml-org/llama.cpp/commit/918fe468dbaae80bcdaf975c1b368023f2578ead) | EAddario |
| 2026-11-28 | [unicode : speed up tokenization (#33164)](https://github.com/ggml-org/llama.cpp/commit/a43d06ef90598b075210208f4f21a2a6f00e05d4) | IsNot-10 |
| 2026-11-28 | [vendor : update cpp-httplib-0.68.0 (#33259)](https://github.com/ggml-org/llama.cpp/commit/cbb7652cd34841b04e1f2cbce5d04d888f70b1d4) | cabelo |
| 2026-11-28 | [metal : keep ADD chain fusion independent of batch size (#33217)](https://github.com/ggml-org/llama.cpp/commit/115deee8ecfbbacb1ab8a6137b62aac1f2f0724d) | ggerganov |
| 2026-11-28 | [HIP: implement a ddp path for sum reduction operator (#32215)](https://github.com/ggml-org/llama.cpp/commit/ec3dac26499ca2d5958d4560b4d76386d361b169) | IMbackK |
| 2026-11-28 | [server tests : add small-test, a 95M multimodal fixture covering tool…](https://github.com/ggml-org/llama.cpp/commit/16f090f92c0e2ac6dfddcaf93589a9b158c598c7) | ServeurpersoCom |
| 2026-11-28 | [agents: rework, add instruction for writing human-facing messages (#3…](https://github.com/ggml-org/llama.cpp/commit/3cadf644b73227331a55bd80b0959ca6a13fc775) | ngxson |
| 2026-11-28 | [HIP: few-row MMQ with WMMA for RDNA3.5 (#32224)](https://github.com/ggml-org/llama.cpp/commit/8d19519d4a956485a4bc8b513d724b735ca7546e) | am17an |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
