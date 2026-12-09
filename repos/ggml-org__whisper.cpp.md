# ggml-org/whisper.cpp

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ggml-org/whisper.cpp)

> Port of OpenAI's Whisper model in C/C++

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Fast local speech-to-text (Whisper in C/C++) |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 56.1k |
| 🍴 **Forks** | 6.4k |
| 🐞 **Open issues + PRs** | [383](https://github.com/ggml-org/whisper.cpp/issues) |
| 💻 **Languages** | C++ 51% · C 33% · Cuda 9% · Metal 3% · GLSL 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `openai` `speech-to-text` `transformer` `whisper` `inference` `speech-recognition` |
| 🕒 **Last activity** | 2026-12-08 (yesterday) |
| 📅 **Created** | 2022-09-25 |
| 📦 **Latest release** | [v1.9.6](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.9.6) — 2026-11-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 54.4 MB |

## 📦 Recent releases

### [v1.9.6](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.9.6)
<sub>2026-11-23 · 16d ago</sub>

> **Overview**
> New version has been released.
> **Nightly build:** [b5907](https://github.com/ggml-org/whisper.cpp/releases/tag/b5907)
> **More info:** [dist : releases and versioning of ggml-org projects](https://github.com/ggml-org/ggml/discussions/1579)
> **Changelog since v1.9.5**
> 96ec4d98 ggml : revert 5922450fbce (#4200)
> …

### [b5907](https://github.com/ggml-org/whisper.cpp/releases/tag/b5907) _(pre-release)_
<sub>2026-11-20 · 19d ago</sub>

> _No notes._

### [v1.9.5](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.9.5)
<sub>2026-10-06 · 2mo ago</sub>

> **Overview**
> Maintenance release. Updates to [ggml v0.26.0](https://github.com/ggml-org/ggml/releases/tag/v0.26.0).
> **Nightly build:** [b5454](https://github.com/ggml-org/whisper.cpp/releases/tag/b5454)
> **More info:** [dist : releases and versioning of ggml-org projects](https://github.com/ggml-org/ggml/discussions/1579)
> **Changelog since v1.9.4**
> d1be6fde whisper : bump version to 1.9.5 (#4102)
> …

### [b5454](https://github.com/ggml-org/whisper.cpp/releases/tag/b5454) _(pre-release)_
<sub>2026-10-06 · 2mo ago</sub>

> _No notes._

### [v1.9.4](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.9.4)
<sub>2026-09-11 · 2mo ago</sub>

> **Overview**
> New version has been released.
> **Nightly build:** [b5130](https://github.com/ggml-org/whisper.cpp/releases/tag/b5130)
> **More info:** [dist : releases and versioning of ggml-org projects](https://github.com/ggml-org/ggml/discussions/1579)
> **Changelog since v1.9.3**
> 927cfce3 metal : remove leftover ggml-metal.metal kernels file (#4051)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [whisper : when using the greedy algorithm for decoding calculations, …](https://github.com/ggml-org/whisper.cpp/commit/45acbbae461c975622bdb6093176b6ddabd1b9ff) | WenqiangJia2026 |
| 2026-12-07 | [sync : sync ggml](https://github.com/ggml-org/whisper.cpp/commit/140136efff9100c7888b276182073c138c4e4fde) | danbev |
| 2026-12-07 | [hexagon: CONV_2D/3D Cin chunking and cost-based tile solver (llama/32…](https://github.com/ggml-org/whisper.cpp/commit/10592a2a3c4ee9a6eade0d755fc78acbf14ba15d) | marktodorovich |
| 2026-12-07 | [hexagon: move conv2d_dw kernels to a separate file (llama/32982)](https://github.com/ggml-org/whisper.cpp/commit/2729d2529d6b8aa31602e4979ccffaed104d41ed) | marktodorovich |
| 2026-12-07 | [vulkan: add subgroup shader for pool1d (llama/33221)](https://github.com/ggml-org/whisper.cpp/commit/17dec3ada78c4ab64521b8d50e3599b99cc88055) | Rootodus |
| 2026-12-07 | [ggml : bump version to 1.2.0 (ggml/1714)](https://github.com/ggml-org/whisper.cpp/commit/b1d51950b56df19d31ecf1ac660448501cef5ae0) | ggerganov |
| 2026-12-07 | [rpc : fix stale alloc_size cache entry reused for larger src tensor (…](https://github.com/ggml-org/whisper.cpp/commit/d12f1386a8099ccc921158e4e1fea55142127492) | rgerganov |
| 2026-12-07 | [hexagon: conv2d_dw 5x5 performance improvement (llama/32979)](https://github.com/ggml-org/whisper.cpp/commit/b5c6e996bdc2a8fc0eef46d3c931a9431b5deafc) | marktodorovich |
| 2026-12-07 | [vulkan: SSM_SCAN optimizations and coopmat2 support (llama/32916)](https://github.com/ggml-org/whisper.cpp/commit/3453313afc1bbbc18079c5267bcc6ab8fc9687e2) | jeffbolznv |
| 2026-12-07 | [vulkan: hoist K-quant dequant in mul_mat_vecq (llama/31022)](https://github.com/ggml-org/whisper.cpp/commit/2d861d6421697402311764c0dcebf6766b845f1c) | risingpresage |

[See all commits ↗](https://github.com/ggml-org/whisper.cpp/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ggml-org/whisper.cpp.git
```
