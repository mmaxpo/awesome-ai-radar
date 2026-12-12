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
| ⭐ **Stars** | 139.0k |
| 🍴 **Forks** | 27.1k |
| 🐞 **Open issues + PRs** | [3.1k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 537.4 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> <details open>
> vulkan : support LIGHTNING_INDEXER on devices without fp16 (#33937)
> * vulkan : support LIGHTNING_INDEXER on devices without fp16
> Assisted-by: Claude Opus 5.5
> * vulkan : compute the exact lightning indexer shared memory size
> Assisted-by: Claude Opus 5.5
> …

### [b13170](https://github.com/ggml-org/llama.cpp/releases/tag/b13170) _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> <details open>
> rpc : do not run custom ops on the server (#34302)
> The op params of a custom op are client pointers: a function and its
> userdata, or the id string of an internal op. The server called the
> backend supports_op on them, and the CPU backend read the id string of
> ggml_internal_top_k_rows (qwen4exp) at a client address: the
> …

### [b13159](https://github.com/ggml-org/llama.cpp/releases/tag/b13159) _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> <details open>
> ggml-cpu : add RVV dot products for F16 and F8_E4M3 (#33440)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) _(pre-release)_
<sub>2026-12-10 · 2d ago</sub>

> <details open>
> moe-cache : look up and fill the cache within the graph (#33963)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13145](https://github.com/ggml-org/llama.cpp/releases/tag/b13145) _(pre-release)_
<sub>2026-12-10 · 2d ago</sub>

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
| 2026-12-12 | [server: add --no-chat-input-special (#32033)](https://github.com/ggml-org/llama.cpp/commit/8ea3a8cca4b68d767486c86d16d291d6884ffcd3) | ngxson |
| 2026-12-12 | [hexagon : fuse L2Norm into staged SSM_CONV epilogue pipeline (#34506)](https://github.com/ggml-org/llama.cpp/commit/8612d6819788aa8a8e454b16a1f648e3e8b917fe) | max-krasnyansky |
| 2026-12-12 | [opencl: index the MoE activation reorder with 32 bits (#34505)](https://github.com/ggml-org/llama.cpp/commit/b7eeced21d8310ff20ff920138e25fd64bfa070d) | wanghqc |
| 2026-12-12 | [ui: offer the browser tools only with Enable MCP or the server's tool…](https://github.com/ggml-org/llama.cpp/commit/5fc99e8f57d3bfc63e31d7f50390c2704f64b093) | allozaur |
| 2026-12-12 | [qwen4exp : keep the hyper-connection norm on the layer's device (#34461)](https://github.com/ggml-org/llama.cpp/commit/60322a5ccada6cb80c3897ea6d7b9172fafb6e7c) | am17an |
| 2026-12-12 | [vulkan: disable FA q_in_regs on discrete RDNA3 above head size 64 (#3…](https://github.com/ggml-org/llama.cpp/commit/a96a04da020c5ca9bc881d9752d67d409436295a) | sbmthakur |
| 2026-12-12 | [HIP: raise the RDNA3 mmf cutoff from 8 to 14 columns (#34229)](https://github.com/ggml-org/llama.cpp/commit/e73bdeb3436c60a96ed02f8649078298ee5deea1) | pcc0x |
| 2026-12-12 | [ggml-cuda: preserve signed Q8 values on HIP targets with unsigned cha…](https://github.com/ggml-org/llama.cpp/commit/5b65817405ba90eb27bc3cea37b6ac96aa0f84a1) | zgat |
| 2026-12-12 | [hexagon: support for norm glu mm and another round of mm fusion refac…](https://github.com/ggml-org/llama.cpp/commit/65c49a2e29a4d87e03e2de4ad4a95141409a17e6) | max-krasnyansky |
| 2026-12-12 | [ggml-et: fix get alloc size (#34292)](https://github.com/ggml-org/llama.cpp/commit/0528f5a21c8410eeccc66fa0b998c06f1f02d169) | karabambus |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
