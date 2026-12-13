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
| ⭐ **Stars** | 139.1k |
| 🍴 **Forks** | 27.1k |
| 🐞 **Open issues + PRs** | [3.1k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 537.5 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) _(pre-release)_
<sub>2026-12-11 · 2d ago</sub>

> <details open>
> vulkan : support LIGHTNING_INDEXER on devices without fp16 (#33937)
> * vulkan : support LIGHTNING_INDEXER on devices without fp16
> Assisted-by: Claude Opus 5.5
> * vulkan : compute the exact lightning indexer shared memory size
> Assisted-by: Claude Opus 5.5
> …

### [b13170](https://github.com/ggml-org/llama.cpp/releases/tag/b13170) _(pre-release)_
<sub>2026-12-11 · 2d ago</sub>

> <details open>
> rpc : do not run custom ops on the server (#34302)
> The op params of a custom op are client pointers: a function and its
> userdata, or the id string of an internal op. The server called the
> backend supports_op on them, and the CPU backend read the id string of
> ggml_internal_top_k_rows (qwen4exp) at a client address: the
> …

### [b13159](https://github.com/ggml-org/llama.cpp/releases/tag/b13159) _(pre-release)_
<sub>2026-12-11 · 2d ago</sub>

> <details open>
> ggml-cpu : add RVV dot products for F16 and F8_E4M3 (#33440)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) _(pre-release)_
<sub>2026-12-10 · 3d ago</sub>

> <details open>
> moe-cache : look up and fill the cache within the graph (#33963)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13145](https://github.com/ggml-org/llama.cpp/releases/tag/b13145) _(pre-release)_
<sub>2026-12-10 · 3d ago</sub>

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
| 2026-12-13 | [convert: add MiniMind (jingyaogong/minimind-3) tokenizer to pre-token…](https://github.com/ggml-org/llama.cpp/commit/261cd49cda06bcecb74380acc9c6565a22fd0a79) | Christiannilo |
| 2026-12-13 | [CUDA: FA mask scan reads a mask shared by every sequence (#34597)](https://github.com/ggml-org/llama.cpp/commit/499cfcc9dbe3fe36309d4e27e983775fda00f70f) | ServeurpersoCom |
| 2026-12-13 | [ci: add hf-buckets ccache to hexagon-stub workflow (#34605)](https://github.com/ggml-org/llama.cpp/commit/adcc42b26b42b5d58f87dbfc5f495072e9c69a07) | max-krasnyansky |
| 2026-12-13 | [ci: bump ccache-action to v1.2.28 (#34599)](https://github.com/ggml-org/llama.cpp/commit/5dbb191752a217f1269217fbaa3cb71b811da5d8) | ServeurpersoCom |
| 2026-12-13 | [cuda : use constant V load length when head dim is unpadded (#33161)](https://github.com/ggml-org/llama.cpp/commit/4a32c88fe947583bd873da67a441138944e690a8) | sunnyadn |
| 2026-12-13 | [CUDA : specialize mm_ids_helper for n_expert_used == 1 (#34581)](https://github.com/ggml-org/llama.cpp/commit/1e9833634c24256df310081363d95835989b54fe) | wooseok-shin |
| 2026-12-13 | [vulkan: add bfloat16 support for conv_2d_dw (#34476)](https://github.com/ggml-org/llama.cpp/commit/e68935ee8bf472222daf5508688dc2f6d059138f) | dosermen |
| 2026-12-13 | [tests : add test-backend-allreduce for multi-device AllReduce (#34574)](https://github.com/ggml-org/llama.cpp/commit/5acd922cd4bfe0322bdfb310bdab9cb07e5db035) | IMbackK |
| 2026-12-13 | [mtmd : return error instead of abort on short audio and invalid prepr…](https://github.com/ggml-org/llama.cpp/commit/ead0e29bd6ddf3aa6504eef4d39bb3355e01fa97) | ngxson |
| 2026-12-13 | [ui : route chat service requests through serverUrl() (#34376)](https://github.com/ggml-org/llama.cpp/commit/06e5baa970fb29bde6baccad9439e6016b0af8e8) | jaylogue |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
