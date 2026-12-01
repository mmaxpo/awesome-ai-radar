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
| ⭐ **Stars** | 136.9k |
| 🍴 **Forks** | 26.4k |
| 🐞 **Open issues + PRs** | [2.7k](https://github.com/ggml-org/llama.cpp/issues) |
| 💻 **Languages** | C++ 55% · C 18% · Python 8% · TypeScript 6% · Cuda 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ggml` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-03-10 |
| 📦 **Latest release** | [b12909](https://github.com/ggml-org/llama.cpp/releases/tag/b12909) — 2026-12-01 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 512.9 MB |
| 🌐 **Website** | https://llama.app |

## 📦 Recent releases

### [b12909](https://github.com/ggml-org/llama.cpp/releases/tag/b12909) _(pre-release)_
<sub>2026-12-01 · today</sub>

> <details open>
> vulkan: read IQ1/IQ2/IQ3 grid tables from a storage buffer (#32915)
> Upload the grid tables once per device and copy them to shared memory
> from a storage buffer instead of from GLSL constant arrays, avoiding
> divergent constant loads in init_iq_shmem.
> Assisted-by: Claude Opus 5.5
> …

### [b12907](https://github.com/ggml-org/llama.cpp/releases/tag/b12907) _(pre-release)_
<sub>2026-12-01 · today</sub>

> <details open>
> jinja : iterate over strings in for loops (#33433)
> * jinja : iterate over strings in for loops
> * jinja : pre-reserve the string expansion
> * jinja : mark byte-based string handling with FIXMEs
> * jinja : drop redundant iteration comment
> …

### [b12905](https://github.com/ggml-org/llama.cpp/releases/tag/b12905) _(pre-release)_
<sub>2026-12-01 · today</sub>

> <details open>
> cuda : use dst strides in unary_op_kernel_strided (#33322)
> Index dst via dst->nb[0..3] byte strides in unary_op_kernel_strided and dispatch the strided path whenever src0 or dst is non-contiguous so inplace unary ops on strided views do not overwrite padding.
> Assisted-by: Antigravity
> </details>
> **Website:**
> …

### [b12904](https://github.com/ggml-org/llama.cpp/releases/tag/b12904) _(pre-release)_
<sub>2026-12-01 · today</sub>

> <details open>
> vulkan: reduce cm1 int8 MMQ performance gap between AMD shader compilers - part 1: accumulate folding (#32528)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

### [b12903](https://github.com/ggml-org/llama.cpp/releases/tag/b12903) _(pre-release)_
<sub>2026-12-01 · today</sub>

> <details open>
> server: add "repetition_penalty" as alias for "repeat_penalty" (#33439)
> </details>
> **Website:**
> - <https://llama.app>
> **Attestations:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [model: add clef-omni (#33354)](https://github.com/ggml-org/llama.cpp/commit/94be107ac2f2069d8751950487fa7c117242111f) | gecBurton |
| 2026-12-01 | [hexagon: optimize IQ2_XSS grid gathers (#33407)](https://github.com/ggml-org/llama.cpp/commit/92f76e5c564e0510e1e0a9574dc82209d509491b) | ebateni |
| 2026-12-01 | [ggml-cuda : optimize mmvq nwarps for Pascal DP4A (#25479)](https://github.com/ggml-org/llama.cpp/commit/509468d5aa49609466d9e05e660d8c98c6d07b12) | animeshsri14 |
| 2026-12-01 | [jinja : support Unicode whitespace and multi-byte chars in strip/trim…](https://github.com/ggml-org/llama.cpp/commit/b9073e5483713f370755b3180d94c1f22c1ba740) | matheusbrittod3v |
| 2026-12-01 | [Vulkan: one thread per row for soft_max and sum_rows on short rows (#…](https://github.com/ggml-org/llama.cpp/commit/e5cd6e34ba1070a3e39c49d2388d7f188ef4fe35) | ServeurpersoCom |
| 2026-12-01 | [metal : add apertus to the Metal fusion baseline (#33453)](https://github.com/ggml-org/llama.cpp/commit/cda9b4113cd4caa58b206e9f3f0478092686890e) | ServeurpersoCom |
| 2026-12-01 | [opencl: add log and non-contig scale (#33237)](https://github.com/ggml-org/llama.cpp/commit/562f4b85b24784965ca2c391b2ddfd2996889121) | lhez |
| 2026-12-01 | [ggml-et : fix multi-line L2 flush and replace L2-SCP polling with FCC…](https://github.com/ggml-org/llama.cpp/commit/94524527648367390024e2b48d29cd7b1dd417db) | karabambus |
| 2026-12-01 | [metal : detect Neural Accelerators without hardcoding chips (#33272)](https://github.com/ggml-org/llama.cpp/commit/06fa894b15f744d952df69357d4d2591cddac0d3) | nikwen |
| 2026-12-01 | [CUDA/HIP: Use the MMA FA kernel for maskless attention on RDNA (#32930)](https://github.com/ggml-org/llama.cpp/commit/30b900181be8193ff2e5267a28e9259eba5d1b0c) | ErsongWang |

[See all commits ↗](https://github.com/ggml-org/llama.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/llama.cpp.git
```
