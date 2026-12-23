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
| ⭐ **Stars** | 140.3k |
| 🍴 **Forks** | 27.7k |
| 🐞 **Open issues + PRs** | [3.4k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13655](https://github.com/ggml-org/llama.cpp/releases/tag/b13655) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 548.1 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13655](https://github.com/ggml-org/llama.cpp/releases/tag/b13655) _(pre-release)_
<sub>2026-12-23 · today</sub>

> <details open>
> jinja : implement str.isalnum() (#35654)
> * jinja : implement str.isalnum()
> The Relic-Y2K-20B-Chat chat template calls it on tool schema keys, so a request with an array or object tool parameter failed with HTTP 500.
> ASCII only, like the byte-based string iteration.
> Assisted-by: Claude
> …

### [b13654](https://github.com/ggml-org/llama.cpp/releases/tag/b13654) _(pre-release)_
<sub>2026-12-23 · today</sub>

> <details open>
> imatrix : guard collect_imatrix against ops without sources (#35666)
> Assisted-by: Antigravity
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13649](https://github.com/ggml-org/llama.cpp/releases/tag/b13649) _(pre-release)_
<sub>2026-12-23 · today</sub>

> <details open>
> metal: fix misaligned matrix loads in mul_mm (#35659)
> The mul_mm kernels load src0 and src1 through matrix types, which need
> 16-byte aligned addresses for float and 8-byte for half and bfloat.
> Use the existing element-wise path when an address or a stride is not
> aligned, for MUL_MAT and MUL_MAT_ID.
> …

### [b13648](https://github.com/ggml-org/llama.cpp/releases/tag/b13648) _(pre-release)_
<sub>2026-12-23 · today</sub>

> <details open>
> CUDA: avoid cublasSgemmBatched on misaligned OUT_PROD matrices (#35572)
> cublasSgemmBatched gets its matrix pointers from device memory, so it
> can not check their alignment on the host. A src0 view that is not
> 16-byte aligned, with a broadcast, aborts with "misaligned address".
> Run one cublasSgemm per matrix when a pointer or a batch stride is not
> …

### [b13647](https://github.com/ggml-org/llama.cpp/releases/tag/b13647) _(pre-release)_
<sub>2026-12-23 · today</sub>

> <details open>
> CUDA: avoid cublasGemmBatchedEx when batch pointers are not 16-byte aligned (#35567)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [ui: refine reasoning and microphone controls (#35675)](https://github.com/ggml-org/llama.cpp/commit/fb681a34c587db77a4b64006448270ae4df033ff) | allozaur |
| 2026-12-23 | [webgpu: fix CI, destroy the device before the driver cleans up at exi…](https://github.com/ggml-org/llama.cpp/commit/0b144e87cc5af4946e98f350f571a794c81a285a) | ServeurpersoCom |
| 2026-12-23 | [jinja : implement str.isalnum() (#35654)](https://github.com/ggml-org/llama.cpp/commit/d7d27617a2f5446e45b6909e184168eed7f8b34e) | kangtegong |
| 2026-12-23 | [imatrix : guard collect_imatrix against ops without sources (#35666)](https://github.com/ggml-org/llama.cpp/commit/b73db588ec6e54fec6a08850c596d951e0731901) | eatingDream |
| 2026-12-23 | [skills : add test-backend-ops skill (#35251)](https://github.com/ggml-org/llama.cpp/commit/5fa6accd3629373f178852be484939ba7358c306) | ggerganov |
| 2026-12-23 | [convert : reject duplicate tensor names across shards (#35571)](https://github.com/ggml-org/llama.cpp/commit/d483d45c1a11b2ae4e98d3ba1c01ee96dc211ce1) | elice4321 |
| 2026-12-23 | [ui: keep the quantizer badge visible during model downloads (#35665)](https://github.com/ggml-org/llama.cpp/commit/6876fbd06e8f831889a185ab3b1d3ec10e4a3043) | allozaur |
| 2026-12-23 | [convert : download tokenizer.jsonl for --remote models (#35645)](https://github.com/ggml-org/llama.cpp/commit/a8c760a84ee9d7b03c67db474e3a5a96582e0760) | kangtegong |
| 2026-12-23 | [metal: fix misaligned matrix loads in mul_mm (#35659)](https://github.com/ggml-org/llama.cpp/commit/0dc1839057881c3e00f5dcfc8f957153586b2d6d) | ServeurpersoCom |
| 2026-12-23 | [CUDA: avoid cublasSgemmBatched on misaligned OUT_PROD matrices (#35572)](https://github.com/ggml-org/llama.cpp/commit/4ad6576f7e67ee72ca812e6619a0333302aafc8f) | ServeurpersoCom |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
