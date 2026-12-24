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
| ⭐ **Stars** | 140.5k |
| 🍴 **Forks** | 27.8k |
| 🐞 **Open issues + PRs** | [3.4k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 7% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b13685](https://github.com/ggml-org/llama.cpp/releases/tag/b13685) — 2026-12-24 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 548.2 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b13685](https://github.com/ggml-org/llama.cpp/releases/tag/b13685) _(pre-release)_
<sub>2026-12-24 · today</sub>

> <details open>
> ggml : add HGGC backend (#34899)
> * ggml : add PPU backend
> Enable PPU inference through the HGGC runtime and ACBLAS.
> Reuse CUDA kernels with backend registration, build support and fallbacks for NVIDIA-only paths.
> Assisted-by: Qoder
> …

### [b13683](https://github.com/ggml-org/llama.cpp/releases/tag/b13683) _(pre-release)_
<sub>2026-12-24 · today</sub>

> <details open>
> opencl : fix remaining warm program cache misses (#35699)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13682](https://github.com/ggml-org/llama.cpp/releases/tag/b13682) _(pre-release)_
<sub>2026-12-24 · today</sub>

> <details open>
> opencl : fix Adreno 830 invalid work-group size in q6_K tiled GEMM (#31485)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13681](https://github.com/ggml-org/llama.cpp/releases/tag/b13681) _(pre-release)_
<sub>2026-12-24 · today</sub>

> <details open>
> llama : gather DFlash target features on the target device (#35642)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b13680](https://github.com/ggml-org/llama.cpp/releases/tag/b13680) _(pre-release)_
<sub>2026-12-24 · today</sub>

> <details open>
> hex-gdn: use widening multiply on qf16 add result in f16 output path (#34902)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [model : set n_rot for plamo2 (#35789)](https://github.com/ggml-org/llama.cpp/commit/3eb48dc7ea7bfedc76724ce88c37ac02825f268d) | kangtegong |
| 2026-12-24 | [models : add GLM-5.4 text support (#35707)](https://github.com/ggml-org/llama.cpp/commit/29bf7a1b237341063bd14b40b3b372eeec218c2c) | notforu777 |
| 2026-12-24 | [vulkan: add Intel Xe2 int8 coopmat matmul support (#35560)](https://github.com/ggml-org/llama.cpp/commit/0e0a8c2e4f414ba22a5ce609c2d89dd62c0e7976) | 0cc4m |
| 2026-12-24 | [ui: fix skip reasoning after a tool call (#35777)](https://github.com/ggml-org/llama.cpp/commit/b01ad285306969f03b94e3948b7f48dd283d4c6a) | 0x3ddie |
| 2026-12-24 | [ggml : add HGGC backend (#34899)](https://github.com/ggml-org/llama.cpp/commit/5f85959287ca8e7e9bdeff2b03508be33e384010) | shizongcaiAlibaba |
| 2026-12-24 | [ui: use the regular MCP sign-in for the Hugging Face MCP server (#35588)](https://github.com/ggml-org/llama.cpp/commit/fe3744d1126ad9b43f792fc1fa225a11914c256d) | allozaur |
| 2026-12-24 | [opencl : fix remaining warm program cache misses (#35699)](https://github.com/ggml-org/llama.cpp/commit/d5805a310531ead22814f7be4c148252bb0bcb4b) | MultiVerse2501 |
| 2026-12-24 | [opencl : fix Adreno 830 invalid work-group size in q6_K tiled GEMM (#…](https://github.com/ggml-org/llama.cpp/commit/f8d1d48fd4856fbef46afc68c231255b2721eca0) | fasternfaster |
| 2026-12-24 | [llama : gather DFlash target features on the target device (#35642)](https://github.com/ggml-org/llama.cpp/commit/1d113fe07aaf9ab8cd2348b386df10c6df711374) | am17an |
| 2026-12-23 | [hex-gdn: use widening multiply on qf16 add result in f16 output path …](https://github.com/ggml-org/llama.cpp/commit/d3b8b1d7ade42f50a92ff964f469385b182dc79b) | aparmp-quic |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
