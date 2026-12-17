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
| ⭐ **Stars** | 139.5k |
| 🍴 **Forks** | 27.3k |
| 🐞 **Open issues + PRs** | [3.2k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 17% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13414](https://github.com/ggml-org/llama.cpp/releases/tag/b13414) — 2026-12-17 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 538.5 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13414](https://github.com/ggml-org/llama.cpp/releases/tag/b13414) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> vulkan: compile shaderc with optimizations even in a debug build to avoid CI slowdown (#34988)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13413](https://github.com/ggml-org/llama.cpp/releases/tag/b13413) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> metal : touching memory ranges do not intersect (#34985)
> The concurrency check compares half-open [p0, p1) ranges but used
> mr.p1 >= cmp.p0, so a range that ends exactly where another begins
> counted as overlapping and the node got a barrier it does not need.
> Assisted-by: Claude Opus 5.5
> …

### [b13412](https://github.com/ggml-org/llama.cpp/releases/tag/b13412) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> Enable Gate/Up/Swiglu fusion (#34973)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13411](https://github.com/ggml-org/llama.cpp/releases/tag/b13411) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> ggml-alloc : don't insert zero-size blocks into the free list (#34898)
> Co-authored-by: praneshgo <227579474+praneshgo@users.noreply.github.com>
> </details>
> **Website:**
> - <https://llama.app>
> …

### [b13410](https://github.com/ggml-org/llama.cpp/releases/tag/b13410) _(pre-release)_
<sub>2026-12-17 · today</sub>

> <details open>
> ggml-cpu : ignore skipped nodes in ggml_graph_plan (#34957)
> Nodes without GGML_TENSOR_FLAG_COMPUTE are not computed, so they should not raise the thread count or the work size. Since #34579 the unselected mixed-embedding branch (DUP, SET_ROWS) stays in the CPU split with the token GET_ROWS, so every decode token woke the whole threadpool.
> Assisted-by: Claude Opus 5.5
> </details>
> **Website:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [CUDA: use the tile kernel for DKQ=576 FA with a separate V (#34962)](https://github.com/ggml-org/llama.cpp/commit/2d69dd657e5ef863759e435e42feed3bcbf01dff) | am17an |
| 2026-12-17 | [mtmd : fix the op list of the unsupported ops warning (#34778)](https://github.com/ggml-org/llama.cpp/commit/bca9a7498343cf3d1cad20b44190d10b91b04db3) | r-near |
| 2026-12-17 | [gglm-cpu: Add POWER9 VSX path for ggml_vec_dot_f16_f32 (#34788)](https://github.com/ggml-org/llama.cpp/commit/77d428cd108ce44220489bd8539ee296d18db498) | shalinib-ibm |
| 2026-12-17 | [ggml-zdnn: use remote zAIU capability for operations (#33262)](https://github.com/ggml-org/llama.cpp/commit/89f9c8041cdcc9386e56acd89698bd87dea3f0bd) | taronaeo |
| 2026-12-17 | [ggml-zdnn: add mmap support (#34478)](https://github.com/ggml-org/llama.cpp/commit/06320e253e01a5c30f2f0ce6e9725b27f33ab857) | taronaeo |
| 2026-12-17 | [common : link libutil on IBM i (#34524)](https://github.com/ggml-org/llama.cpp/commit/be2042903478282a08ed8bf08bf663d0db49b48e) | itsdevansh |
| 2026-12-17 | [llama : reject lora adapters with a wrong expert count (#29144)](https://github.com/ggml-org/llama.cpp/commit/5e13c87f2f1f0afb01d2d08b48ce962488880ca2) | NolanMasc17 |
| 2026-12-17 | [CUDA: avoid J=32 MMQ register spills on RDNA3 (#31751)](https://github.com/ggml-org/llama.cpp/commit/b06819177df7a0d97d7dbe69a9247c018278393d) | ravel7524 |
| 2026-12-17 | [cuda : support noncontiguous inputs for argmax and cross entropy loss…](https://github.com/ggml-org/llama.cpp/commit/da7482f889fa0ea9aa5a9141c0554707703456f7) | JohannesGaessler |
| 2026-12-17 | [ci : drop debug builds from ci/run.sh (#34989)](https://github.com/ggml-org/llama.cpp/commit/bc1e56f5f664344e02d0b4e6bc8cdfbc83ba702e) | ggerganov |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
