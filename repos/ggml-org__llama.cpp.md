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
| ⭐ **Stars** | 139.4k |
| 🍴 **Forks** | 27.3k |
| 🐞 **Open issues + PRs** | [3.2k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13375](https://github.com/ggml-org/llama.cpp/releases/tag/b13375) — 2026-12-16 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 538.5 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13375](https://github.com/ggml-org/llama.cpp/releases/tag/b13375) _(pre-release)_
<sub>2026-12-16 · today</sub>

> <details open>
> vulkan : keep copy sources valid across device transfers (#34489)
> Lock both devices across cross-device staging allocation, copy and readback. Fall back to a synchronous copy when a queued read could outlive the temporary compute buffer of a synchronous producer.
> Assisted-by: OpenAI Codex
> </details>
> **Website:**
> …

### [b13373](https://github.com/ggml-org/llama.cpp/releases/tag/b13373) _(pre-release)_
<sub>2026-12-16 · today</sub>

> <details open>
> tests: skip the non-host MoE cache when the device cannot run it (#34829)
> Experts outside host memory have no fallback without the MoE cache, so
> the context creation throws when the device rejects MUL_MAT_ID on a view
> of the cache bank, as Hexagon does. Report the config as SKIP instead.
> </details>
> …

### [b13372](https://github.com/ggml-org/llama.cpp/releases/tag/b13372) _(pre-release)_
<sub>2026-12-16 · today</sub>

> <details open>
> server: implement disk cache (#32303)
> * server: implement disk cache
> * server : skip short prompts and limit checkpoints in the disk cache
> Assisted-by: GPT-6.3 Astra
> * server : validate disk cache files and count skipped saves
> …

### [b13370](https://github.com/ggml-org/llama.cpp/releases/tag/b13370) _(pre-release)_
<sub>2026-12-16 · today</sub>

> <details open>
> moe-cache : deduplicate physical expert banks across looped MoE layers (#33130)
> * moe-cache : deduplicate physical expert banks across looped MoE layers
> Rebase of #33130 onto master after #33256 and #33963. The ggml-backend.cpp
> split-copy work and the test-backend-sched cases are upstream now, so they
> are gone from this change.
> …

### [b13369](https://github.com/ggml-org/llama.cpp/releases/tag/b13369) _(pre-release)_
<sub>2026-12-16 · today</sub>

> <details open>
> vulkan: dispatch the fused snake over an element grid (#34678)
> * vulkan: dispatch the fused snake over an element grid
> The fused snake kernel dispatched {ne0, ne1, 1} with a local size of
> 256 along x, which binds the channel count to
> maxComputeWorkGroupCount[1] and the row length to 256 times
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [webgpu: fix circular PAD and ROLL on negative indices (#34825)](https://github.com/ggml-org/llama.cpp/commit/98c03e148c97f481373e906b16e7d29e02933613) | ServeurpersoCom |
| 2026-12-16 | [moe-cache : bind the cached experts of each device separately (#34911)](https://github.com/ggml-org/llama.cpp/commit/c4b6890f8ae6051f1e6be32637de1319fc58fb61) | am17an |
| 2026-12-16 | [qwen4 : Qwen4-35B-A3B - fix Dflash2 support (#33695)](https://github.com/ggml-org/llama.cpp/commit/6d44fea7edb4770532ca2e11ddb2b9cc37841959) | n-belokopytov |
| 2026-12-16 | [load_tensors: disable mmap prefetch on oversized models (#34074)](https://github.com/ggml-org/llama.cpp/commit/cb892788b819849d83c893471d0c2e907471f71c) | scutler-nv |
| 2026-12-16 | [CUDA: keep the Inkling 2 depth mix fusion independent of the tensor l…](https://github.com/ggml-org/llama.cpp/commit/ad745b609137d00fbdf3a4b46d1a40df2b1643d2) | praneshgo |
| 2026-12-16 | [moe-cache : compute the CPU share within the graph (#34267)](https://github.com/ggml-org/llama.cpp/commit/d8f2a2a26192c8d4435e72aec71b5859f8f75e0d) | am17an |
| 2026-12-16 | [tests: read the disk cache log as UTF-8 and order the files (#34907)](https://github.com/ggml-org/llama.cpp/commit/db1abdd89d154a3cdd3261c233529c86267b123e) | ServeurpersoCom |
| 2026-12-16 | [server : fix stringop-overflow warning in d1_number_groups (#34908)](https://github.com/ggml-org/llama.cpp/commit/1d805e0b3f44cc782d8f2d67649626c67f042ac1) | ServeurpersoCom |
| 2026-12-16 | [server : typed answers and request options of d1-2B and d1-Omni-2B (#…](https://github.com/ggml-org/llama.cpp/commit/859587afd31e8dc7f8abba4ba474436350894343) | tdakhran |
| 2026-12-16 | [vulkan : keep copy sources valid across device transfers (#34489)](https://github.com/ggml-org/llama.cpp/commit/ad73927e693c85b2141fc29ae85bb068f4f772f9) | bri-prism |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
