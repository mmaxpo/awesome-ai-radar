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
| ⭐ **Stars** | 139.3k |
| 🍴 **Forks** | 27.3k |
| 🐞 **Open issues + PRs** | [3.1k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13358](https://github.com/ggml-org/llama.cpp/releases/tag/b13358) — 2026-12-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 540.9 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13358](https://github.com/ggml-org/llama.cpp/releases/tag/b13358) _(pre-release)_
<sub>2026-12-15 · today</sub>

> <details open>
> mtmd : cast F32 K/V to F16 before attention permutation (#34737)
> * mtmd : cast F32 K/V to F16 before attention permutation
> Assisted-by: Codex
> * mtmd : always cast before permute and skip cast when already F16
> Assisted-by: Codex
> …

### [b13357](https://github.com/ggml-org/llama.cpp/releases/tag/b13357) _(pre-release)_
<sub>2026-12-15 · today</sub>

> <details open>
> cuda : keep MUL_MAT_ID tiles contiguous per expert (#34805)
> Signed-off-by: ynankani <ynankani@nvidia.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13356](https://github.com/ggml-org/llama.cpp/releases/tag/b13356) _(pre-release)_
<sub>2026-12-15 · today</sub>

> <details open>
> ci : split SpacemiT cross-build workflow and enable PR triggers (#34763)
> * ci : split SpacemiT cross-build workflow and enable PR triggers
> Move the SpacemiT RISC-V cross-build job from build-cross.yml into a dedicated build-riscv-spacemit.yml workflow with push and pull_request path triggers, and drop the SpacemiT path from build-riscv.yml since it does not enable GGML_CPU_RISCV64_SPACEMIT.
> Assisted-by: Antigravity (Gemini)
> * ci : drop weekly schedule and trigger SpacemiT CI on riscv arch paths
> …

### [b13355](https://github.com/ggml-org/llama.cpp/releases/tag/b13355) _(pre-release)_
<sub>2026-12-15 · today</sub>

> <details open>
> ggml-cpu : support quantized and asymmetric KV in tiled flash attention (#33664)
> Assisted-by: Antigravity (Gemini)
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13350](https://github.com/ggml-org/llama.cpp/releases/tag/b13350) _(pre-release)_
<sub>2026-12-15 · today</sub>

> <details open>
> rpc : erase the cached graphs on the server when a buffer is freed (#34669)
> * rpc : erase the cached graphs on the server when a buffer is freed
> Since #34054 the client forgets its graph uids on FREE_BUFFER, but the
> server only set the graph pointers of its cached entries to nullptr and
> kept the entries. The server cache then reached GRAPH_CACHE_MAX (1024)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [mtmd : cast F32 K/V to F16 before attention permutation (#34737)](https://github.com/ggml-org/llama.cpp/commit/08c00f2becc85024ef5cb4d705e402bf9a65b0a0) | liangliangchang |
| 2026-12-15 | [cuda : keep MUL_MAT_ID tiles contiguous per expert (#34805)](https://github.com/ggml-org/llama.cpp/commit/4530d1c836d84d77a9956e2f2d7d575cf0ccb0b2) | ynankani |
| 2026-12-15 | [ci : split SpacemiT cross-build workflow and enable PR triggers (#34763)](https://github.com/ggml-org/llama.cpp/commit/ca09e073df9866eed711ddaa029a3d1dd7ca34d0) | alex-spacemit |
| 2026-12-15 | [ggml-cpu : support quantized and asymmetric KV in tiled flash attenti…](https://github.com/ggml-org/llama.cpp/commit/94f0743ebdf0aefeae335cfe58af96731bd5b584) | ex25 |
| 2026-12-15 | [ci : fix cache name clash (#34814)](https://github.com/ggml-org/llama.cpp/commit/1a7536af0de94004bede809beb456d641fc7f12a) | CISC |
| 2026-12-15 | [Use large scratch space used during prefill as MOE cache during decod…](https://github.com/ggml-org/llama.cpp/commit/f8b2ea0be02dbe44c5714a876f0356b04b9168d0) | gaugarg-nv |
| 2026-12-15 | [ci : fix cache name clash with cpu (#34813)](https://github.com/ggml-org/llama.cpp/commit/2613ce99748cd87b35b0048d032bdb2523d08540) | CISC |
| 2026-12-15 | [ci : migrate windows ccache to buckets (#34810)](https://github.com/ggml-org/llama.cpp/commit/372ff2a63e79e7fce862e68c36e3a9d1a5557a83) | CISC |
| 2026-12-15 | [rpc : erase the cached graphs on the server when a buffer is freed (#…](https://github.com/ggml-org/llama.cpp/commit/557d16642f31c0de2a1781b6b5a2d9ab403e83c3) | am17an |
| 2026-12-15 | [ui: give the editor's svg block test time to load the highlighter (#3…](https://github.com/ggml-org/llama.cpp/commit/17cc84664dc95481dbd1dd3bf207a67a81261269) | allozaur |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
