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
| ⭐ **Stars** | 136.7k |
| 🍴 **Forks** | 26.3k |
| 🐞 **Open issues + PRs** | [2.7k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12864](https://github.com/ggml-org/llama.cpp/releases/tag/b12864) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 511.8 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12864](https://github.com/ggml-org/llama.cpp/releases/tag/b12864) _(pre-release)_
<sub>2026-11-30 · today</sub>

> <details open>
> common : fix Qwen3-ASR transcription context placement (#33075) (#33135)
> Route the transcription prompt into the system turn so the user turn stays audio only. Add regression coverage for the message layout and language handling.
> Assisted-by: OpenCode Hy4 flash Free
> </details>
> **Website:**
> …

### [b12859](https://github.com/ggml-org/llama.cpp/releases/tag/b12859) _(pre-release)_
<sub>2026-11-30 · today</sub>

> <details open>
> ggml : clean up FA bias API (#33178)
> * ggml : validate indexed bias at op construction only
> The indexed-bias check already runs in ggml_flash_attn_ext_add_indexed_bias(), so the backend checks were redundant. Make the validator static in ggml.c, drop the ggml-impl.h declaration, and remove the CPU supports_op case, the CPU compute assert, and the CUDA kernel-selection check.
> Assisted-by: dsh:llama.cpp/ggml-org/DeepSeek-V4.1-Flash-1017-GGUF (Mac Studio, M5 Ultra, 256GB)
> * ggml : rename FA indexed bias to bias_indexed
> …

### [b12858](https://github.com/ggml-org/llama.cpp/releases/tag/b12858) _(pre-release)_
<sub>2026-11-30 · today</sub>

> <details open>
> sycl: convert f32 to f8_e4m3 without frexpf in device code (#33035)
> Co-authored-by: cwriter <cwriter@localhost>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b12857](https://github.com/ggml-org/llama.cpp/releases/tag/b12857) _(pre-release)_
<sub>2026-11-30 · today</sub>

> <details open>
> vulkan: fold verify tokens and GQA heads into one flash-attention row tile (#30190)
> * vulkan: fold verify tokens and GQA heads into one flash-attention row tile
> * vulkan: enable shape-gated query-token folding
> * vulkan: port folding to CM2 fa shader
> * Update scaling of accumulator in flash_attn.comp
> …

### [b12856](https://github.com/ggml-org/llama.cpp/releases/tag/b12856) _(pre-release)_
<sub>2026-11-30 · today</sub>

> <details open>
> metal : avoid a second pipeline cache lookup (#32977)
> Assisted-by: Claude Opus 5.5
> Assisted-by: Codex
> </details>
> **Website:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [ggml : add HRX backend (experimental, TinyStories-15M) (#32700)](https://github.com/ggml-org/llama.cpp/commit/616c931e4b6ea7dc8d3f59e2e056d056ffcbd8af) | Geramy |
| 2026-11-30 | [ui: close the active conversation tab with Cmd+W (#33152)](https://github.com/ggml-org/llama.cpp/commit/e1b9f46453a9145b8b932761af7451b52e0d0a08) | allozaur |
| 2026-11-30 | [ui: scale inline svg previews to fit the message (#33182)](https://github.com/ggml-org/llama.cpp/commit/559afe384fa4e2f55005a263699441faf6256b3b) | allozaur |
| 2026-11-30 | [ui: close a code block as its opening fence is typed (#33364)](https://github.com/ggml-org/llama.cpp/commit/2d48484127dcd5f2b3a48694cb84a123d37982fa) | allozaur |
| 2026-11-30 | [gguf: reject keys and tensor names containing NUL bytes (#33355)](https://github.com/ggml-org/llama.cpp/commit/22d68b8ac3be9f81121b52268de6a8d094dacc07) | ServeurpersoCom |
| 2026-11-30 | [server: run tool commands as a job ended with everything it started (…](https://github.com/ggml-org/llama.cpp/commit/77783978926c321b9c77243dc0bf134cdb7c5f02) | ServeurpersoCom |
| 2026-11-30 | [vulkan: handle ADD_ID with more tokens than maxComputeWorkGroupCount[…](https://github.com/ggml-org/llama.cpp/commit/8d0323c8562a01918574af3e78bc79432ba7b45c) | jeffbolznv |
| 2026-11-30 | [hexagon: add support for online FWHT-32 and  Quant Scales (#33347)](https://github.com/ggml-org/llama.cpp/commit/c2d2fc6a1066f773b57ff63d4aaec32132240186) | max-krasnyansky |
| 2026-11-30 | [sycl : fix batched f16 mul_mat with broadcast batches and strided src…](https://github.com/ggml-org/llama.cpp/commit/9bb00f98c4846f1a2841a61b2096c215889129fa) | clemenswasser |
| 2026-11-30 | [vulkan: improve CONV_2D/3D performance (#32629)](https://github.com/ggml-org/llama.cpp/commit/3e23348afe000eb584a1536f2ee07edb01b01a26) | jeffbolznv |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
