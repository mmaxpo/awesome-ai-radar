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
| ⭐ **Stars** | 141.0k |
| 🍴 **Forks** | 28.0k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 7% · TypeScript 6% · Cuda 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13754](https://github.com/ggml-org/llama.cpp/releases/tag/b13754) — 2026-12-28 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 553.3 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13754](https://github.com/ggml-org/llama.cpp/releases/tag/b13754) _(pre-release)_
<sub>2026-12-28 · today</sub>

> <details open>
> CUDA: refactor MMVQ kernel configuration (#36068)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13753](https://github.com/ggml-org/llama.cpp/releases/tag/b13753) _(pre-release)_
<sub>2026-12-28 · today</sub>

> <details open>
> convert : use ReLU for DistilBERT classification (#35946)
> * convert : use ReLU for DistilBERT classification
> Record the activation for checkpoints with a pre-classifier and load it for rank pooling. Preserve explicit overrides and the fallback for older GGUF files.
> Assisted-by: OpenAI Codex
> * tests : drop the DistilBERT conversion test
> …

### [b13752](https://github.com/ggml-org/llama.cpp/releases/tag/b13752) _(pre-release)_
<sub>2026-12-28 · today</sub>

> <details open>
> convert, quantize : force plamo2 ssm_out to BF16/F32 (#36123)
> The input of the Mamba output projection of PLaMo 2 grows past 1e10, which the matmul cannot take as a half float: with F16 or quantized ssm_out weights the output is NaN.
> Store ssm_out as BF16 when the output type is BF16 and as F32 otherwise, and do not quantize it in llama-quantize.
> Assisted-by: Claude
> </details>
> …

### [b13751](https://github.com/ggml-org/llama.cpp/releases/tag/b13751) _(pre-release)_
<sub>2026-12-28 · today</sub>

> <details open>
> jinja : support dotted attribute paths in filters (#36069)
> Assisted-by: Claude Opus 5.6
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13749](https://github.com/ggml-org/llama.cpp/releases/tag/b13749) _(pre-release)_
<sub>2026-12-28 · today</sub>

> <details open>
> jinja : fix capitalize and title across string parts (#36066)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [ui: clarify voice setup and dictate over selected text (#36114)](https://github.com/ggml-org/llama.cpp/commit/5f59ddd5a9cb3592db9e183886185ed4dc95ba6c) | allozaur |
| 2026-12-28 | [model : scale the input of ssm_out in plamo2 (#35798)](https://github.com/ggml-org/llama.cpp/commit/2da0b02475e852c933bc6613ca86b9a2161440ee) | kangtegong |
| 2026-12-28 | [CUDA: refactor MMVQ kernel configuration (#36068)](https://github.com/ggml-org/llama.cpp/commit/8899c49721efad3d456942684fbf2efc0af18694) | JohannesGaessler |
| 2026-12-28 | [convert : use ReLU for DistilBERT classification (#35946)](https://github.com/ggml-org/llama.cpp/commit/7bda1fc7d53a33c32e48bb8c7b800ef1b99ef9df) | Deimos2002 |
| 2026-12-28 | [convert, quantize : force plamo2 ssm_out to BF16/F32 (#36123)](https://github.com/ggml-org/llama.cpp/commit/252282aaaa6bd9c04b2c07d3c9f6963640cb0643) | kangtegong |
| 2026-12-28 | [jinja : support dotted attribute paths in filters (#36069)](https://github.com/ggml-org/llama.cpp/commit/126f6a93c9b2d0350522780dc2dd9430c2822c9c) | Arsen302 |
| 2026-12-28 | [convert : merge LoRA halves of shared-input tensors for Qwen linear a…](https://github.com/ggml-org/llama.cpp/commit/22cfa6a0b68a93452940757570a724d744102515) | wolfiesch |
| 2026-12-28 | [jinja : fix capitalize and title across string parts (#36066)](https://github.com/ggml-org/llama.cpp/commit/92f5e5c9b83623cd51aa3b82ab283db2950c01a2) | nawazish2 |
| 2026-12-28 | [models : fix M3.1 GGUF compatibility when indexer metadata is absent …](https://github.com/ggml-org/llama.cpp/commit/b95d4dc4cb72b8a12559b8a853e03345957bcd19) | rfwarn |
| 2026-12-28 | [jinja : parse float filter strings like jinja2 (#35831)](https://github.com/ggml-org/llama.cpp/commit/6a1e889f728c662bff50916d71152465b059c69f) | frogscooper |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
