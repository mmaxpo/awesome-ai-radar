# plasma-umass/scalene

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/plasma-umass/scalene)

> Scalene: a high-performance, high-precision CPU, GPU, and memory profiler for Python with AI-powered optimization proposals

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | CPU/GPU/memory profiler for Python with AI optimization tips |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 13.6k |
| 🍴 **Forks** | 457 |
| 🐞 **Open issues + PRs** | [151](https://github.com/plasma-umass/scalene/issues) |
| 💻 **Languages** | Python 61% · JavaScript 15% · C++ 9% · TypeScript 7% · Lean 6% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `profiling` `performance-analysis` `cpu-profiling` `profiler` `python-profilers` `gpu-programming` `scalene` `profiles-memory` `performance-cpu` `cpu` `memory-allocation` `gpu` `memory-consumption` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2019-12-17 |
| 📦 **Latest release** | [v2.4.0](https://github.com/plasma-umass/scalene/releases/tag/v2.4.0) — 2026-10-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 19.5 MB |

## 📦 Recent releases

### [v2.4.0](https://github.com/plasma-umass/scalene/releases/tag/v2.4.0) — Free-threaded wheels, M4 fix, safer API keys, and formal verification
<sub>2026-10-23 · 1mo ago</sub>

> **What's Changed**
> **Headlines**
> * **Free-threaded Python wheels on PyPI:** `cp313t` and `cp314t` wheels for macOS and Windows, and `cp314t` for Linux. Release builds now check that every wheel's native modules import, and that on free-threaded builds they don't re-enable the GIL.
> * **Apple Silicon M4+ fix:** on chips with SME, profiling numpy/Accelerate code could silently corrupt numerical results (#1056). CPU sampling on those chips no longer uses signals.
> * **Safer AI-provider keys:** API keys are never embedded in generated HTML. The new opt-in `scalene view --api-keys-from-env` serves them from memory over localhost instead. The GUI is now served from a private directory rather than the whole temp dir.
> * **Correctness:** fixes found by new formal models (TLA+ and Lean) of Scalene's sampling and attribution, including several divide-by-zero and unbounded-sampling bugs.
> …

### [v2.3.0](https://github.com/plasma-umass/scalene/releases/tag/v2.3.0) — New visualizations, accuracy improvements, and bug fixes
<sub>2026-05-12 · 7mo ago</sub>

> **What's Changed**
> **Headlines**
> * Adds call graphs ("flame graphs") spanning from Python to native code, organized by % of time
> * Timeline view of call graphs ("flame chart"), including GIL, I/O, and GC activity
> * Flame graph for memory allocations, attributing memory to call stacks
> * Improved memory attribution (now tracked per-thread)
> …

### [v2.2.1](https://github.com/plasma-umass/scalene/releases/tag/v2.2.1) — Scalene v2.2.1
<sub>2026-03-22 · 9mo ago</sub>

> **Scalene v2.2.1**
> **Bug Fixes**
> - **sys.monitoring tool ID conflict with PyTorch** (#1015, #1019): Fixed SIGSEGV crash when using Scalene with PyTorch Lightning on Python 3.12+. When PROFILER_ID is already claimed by another tool, Scalene now falls back to alternative tool IDs (3 or 4), or gracefully uses the legacy `PyEval_SetTrace` tracer.
> - **TensorFlow 2.21+ compatibility** (#1018): Fixed compatibility with TensorFlow 2.21+ where `trace.enabled` changed from a callable to a bool. Scalene now applies a compatibility fix at profiler start time.
> - **Multiprocessing resource tracker** (#1017): Fixed `BrokenPipeError` on NixOS with Python 3.13/3.14 when the resource tracker subprocess dies during semaphore creation. Scalene now falls back from `spawn`/`forkserver` to `fork` context.
> - **Subprocess profiling** (#1013): Fixed profiling failing when Python interpreter flags (like `-B` or `-u`) precede `-c` or `-m` in subprocess invocations.
> …

### [v2.1.4](https://github.com/plasma-umass/scalene/releases/tag/v2.1.4) — Maintenance release with bugfixes and performance improvements
<sub>2026-02-15 · 10mo ago</sub>

> **What's Changed**
> * Refined attribution approach for C vs. Python by @emeryberger in https://github.com/plasma-umass/scalene/pull/1001
> * Fix Python 3.14 compatibility for eval()/exec() keyword arguments by @emeryberger in https://github.com/plasma-umass/scalene/pull/1002
> * Fix memory explosion and extreme slowness during profiling by @emeryberger in https://github.com/plasma-umass/scalene/pull/1004
> **Full Changelog**: https://github.com/plasma-umass/scalene/compare/v2.1.3...v2.1.4

### [v2.1.3](https://github.com/plasma-umass/scalene/releases/tag/v2.1.3) — Improved attribution, off-line mode, and fix for Jupyter
<sub>2026-01-31 · 10mo ago</sub>

> **What's Changed**
> * Fix loop backward-jump sampling bias with even redistribution by @emeryberger in https://github.com/plasma-umass/scalene/pull/995
> * Fix Google Analytics loading delay in offline/standalone mode by @Copilot in https://github.com/plasma-umass/scalene/pull/996
> * Fixed Jupyter magics. by @emeryberger in https://github.com/plasma-umass/scalene/pull/997
> **Full Changelog**: https://github.com/plasma-umass/scalene/compare/v2.1.2...v2.1.3

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Merge per-line CPU and core utilization across workers (#1176)](https://github.com/plasma-umass/scalene/commit/cf674b0490533c3389247d8399dad36f7f397b80) | Bembaby |
| 2026-12-19 | [GUI: round elapsed time once so carries reach minutes and hours (#1175)](https://github.com/plasma-umass/scalene/commit/985fc8289cf0ec46d674d530a16de3ecdaadbaa0) | emeryberger |
| 2026-12-19 | [Format elapsed time using whole hours and minutes (#1173)](https://github.com/plasma-umass/scalene/commit/dd70d7f36ea908407a87bd98eccbbd7956fc6242) | Bembaby |
| 2026-12-19 | [tests: skip TorchScript tests on PyTorch without torch.jit.script (#1…](https://github.com/plasma-umass/scalene/commit/02d0af0d061012e7b9d4dfcb40444d18aa6b266d) | emeryberger |
| 2026-12-15 | [Replace AI models that providers no longer list (#1167)](https://github.com/plasma-umass/scalene/commit/116dd8e4b4d914b8d8c33b8f82bc556b604af169) | github-actions[bot] |
| 2026-12-15 | [tests: give spawned child Pythons 60 s to start, not 10 s (#1171)](https://github.com/plasma-umass/scalene/commit/30629070c415110a13c1c6fda76474ea8db347c5) | emeryberger |
| 2026-12-15 | [Fix pytorch profiling time overhead (#1158)](https://github.com/plasma-umass/scalene/commit/6de5974b60dec722cf8d0a2f8ac79f7d168b8bea) | KuzAlexey |
| 2026-12-14 | [Cut PyTorch profiling overhead: bound event processing with short sam…](https://github.com/plasma-umass/scalene/commit/4a52df17bcc11d02358480661d9ef97a11748ca6) | emeryberger |
| 2026-12-14 | [Apply YAML --config options with non-None defaults and preserve CLI o…](https://github.com/plasma-umass/scalene/commit/3fd1b202654f2e59a0cd9e6341dc6b14026e5a8d) | Manoj7ar |
| 2026-12-14 | [Fix aarch64 crashes: keep libunwind's non-signal-safe fallbacks out o…](https://github.com/plasma-umass/scalene/commit/4d1dfebc264bf0f0952897ab974a37e895332328) | emeryberger |

[See all commits ↗](https://github.com/plasma-umass/scalene/commits)

## ⬇️ Get it

```bash
git clone https://github.com/plasma-umass/scalene.git
```
