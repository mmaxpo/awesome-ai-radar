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
| ⭐ **Stars** | 138.2k |
| 🍴 **Forks** | 26.8k |
| 🐞 **Open issues + PRs** | [2.9k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13077](https://github.com/ggml-org/llama.cpp/releases/tag/b13077) — 2026-12-08 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 533.4 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13077](https://github.com/ggml-org/llama.cpp/releases/tag/b13077) _(pre-release)_
<sub>2026-12-08 · today</sub>

> <details open>
> CUDA: sparse flash attention decode for a q8_0 K/V cache (#33682)
> * qwen4exp : attend to the selected cells as K/V rows at decode
> At decode QSA keeps ~2k cells, but the mask path still runs attention
> over the whole cache. With a quantized cache this is the dense vec
> kernel, so decode slows down with depth. List the selected cells as
> …

### [b13075](https://github.com/ggml-org/llama.cpp/releases/tag/b13075) _(pre-release)_
<sub>2026-12-08 · today</sub>

> <details open>
> metal : enable sparse FA path for F8_E4M3 KV cache (#33990)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13074](https://github.com/ggml-org/llama.cpp/releases/tag/b13074) _(pre-release)_
<sub>2026-12-08 · today</sub>

> <details open>
> ggml-backend: in-place op must be scheduled on a backend that can write the tensor (#33716)
> Assisted-by: Codex
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13072](https://github.com/ggml-org/llama.cpp/releases/tag/b13072) _(pre-release)_
<sub>2026-12-08 · today</sub>

> <details open>
> jinja : write floats as Python's str() in {{ x }} (#33820)
> Assisted-by: Claude Opus 5.5
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13071](https://github.com/ggml-org/llama.cpp/releases/tag/b13071) _(pre-release)_
<sub>2026-12-08 · today</sub>

> <details open>
> sycl : support weight scales in MUL_MAT and MUL_MAT_ID (#33385)
> Follow-up to #28898. Add device-side F32 post-scaling for MUL_MAT and MUL_MAT_ID when src0 carries a weight scale, relax supports_op for non-split F32 outputs, and skip GLU fusion when either gate or up has a weight scale.
> Assisted-by: Antigravity
> </details>
> **Website:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [model : fix fused QKV support in qwen4exp (#33853)](https://github.com/ggml-org/llama.cpp/commit/218c576c89c83293a58d2d6169a93c0ec39c8b1a) | Veilwalker |
| 2026-12-08 | [ui: the browser's tools in every chat, llama-server's with --agent (#…](https://github.com/ggml-org/llama.cpp/commit/f98f290aa3d1aaf4564da30ac4e1f76de96d1b89) | allozaur |
| 2026-12-08 | [llama: allow using moe cache with direct io (#34038)](https://github.com/ggml-org/llama.cpp/commit/e58e016242d9ce64ccd35574422a1fb07a62697e) | ngxson |
| 2026-12-08 | [gguf-py : allow copying empty arrays (#34095)](https://github.com/ggml-org/llama.cpp/commit/f41b377dfcb2431ee02566d9c1f4337ec80b1ad2) | kpdagrt22 |
| 2026-12-08 | [vulkan: dequantize once per row in mul_mat_vec; prefer dequant path o…](https://github.com/ggml-org/llama.cpp/commit/ee3a81919c06e80d264a0d5ce3b5df6e5f49d722) | matsta10 |
| 2026-12-08 | [ui: Llama Chat's own tools through the tools extension point (#34112)](https://github.com/ggml-org/llama.cpp/commit/cb82de9b0b8635adab262e67384a005944b3e76e) | allozaur |
| 2026-12-08 | [common: return freed state blobs to the system on Apple platforms (#3…](https://github.com/ggml-org/llama.cpp/commit/7750660a933495cf730681049e9e030855de319b) | ServeurpersoCom |
| 2026-12-08 | [vulkan: handle misaligned tensors in rope and rope fusion (#33234)](https://github.com/ggml-org/llama.cpp/commit/60caf033b86575d49e4f8455c4f793d60fab9217) | jeffbolznv |
| 2026-12-08 | [metal : reject NORM fusion when an intermediate is reused (#34108)](https://github.com/ggml-org/llama.cpp/commit/a420321aa41a6261d0efd48212b329343efac897) | ggerganov |
| 2026-12-08 | [CUDA: walk MMQ stream-k column tiles outermost (#32921)](https://github.com/ggml-org/llama.cpp/commit/7ec7912a93d09252f9ff24029c2a17e41201384a) | am17an |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
