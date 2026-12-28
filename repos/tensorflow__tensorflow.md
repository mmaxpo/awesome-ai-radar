# tensorflow/tensorflow

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tensorflow/tensorflow)

> An Open Source Machine Learning Framework for Everyone

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Google's end-to-end machine-learning framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 200.4k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.7k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1448.5 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 6d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 27d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 1mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc0) — TensorFlow 2.22.0-rc0 _(pre-release)_
<sub>2026-09-24 · 3mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.21.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0) — TensorFlow 2.21.0
<sub>2026-03-06 · 9mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> * The TensorBoard (TB) dependency has been removed starting with TF 2.21.
> **Major Features and Improvements**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [[XLA][XTile] Emit sequential-loop scatter in fusion emitter](https://github.com/tensorflow/tensorflow/commit/6fff9c21f1fa41a7930e5f4911740e8ffbe8cf01) | pifon2a |
| 2026-12-28 | [PR #54797: [XLA:GPU][oneAPI] Generate oneDNN OpenCL kernel sources th…](https://github.com/tensorflow/tensorflow/commit/9112895e4500e194fc022ac11f787e1d630693c2) | mdfaijul |
| 2026-12-28 | [[XLA:GPU] Run representative Triton lit tests under new_config too](https://github.com/tensorflow/tensorflow/commit/c8729714ca1e353e2a1f2ba48d0a9a7d762aa817) | metaflow |
| 2026-12-28 | [[XLA:CPU] Test legacy tiling parity and loop fallback under new_config](https://github.com/tensorflow/tensorflow/commit/d751089a4e6b7d2ae5111a43b96d0f3385d2ded4) | metaflow |
| 2026-12-28 | [[XLA:Tiling] Add legacy-to-TilingConfig converter behind new_config](https://github.com/tensorflow/tensorflow/commit/d9beb3bbdc0db993afb8dc53e2e8d19c6e495ff4) | metaflow |
| 2026-12-28 | [PR #56089: [ROCm] Set the full AMDGPU triple when the input module ha…](https://github.com/tensorflow/tensorflow/commit/391de6bad6166898a8026aa91237dce0cb36657d) | hsharsha |
| 2026-12-28 | [PR #54990: [ROCm] [GFX12] Match correct barrier instructions in tilin…](https://github.com/tensorflow/tensorflow/commit/73e11bcb02bb7eb2d502dc4984857f4f915dfc52) | Exile333 |
| 2026-12-28 | [Add CPU AOT tests for RngSeedThunk and RngGetAndUpdateStateThunk.](https://github.com/tensorflow/tensorflow/commit/8f49cdf3ae80397e5422cfc921e09a8f48d351a6) | mydatascience |
| 2026-12-28 | [[XLA][XTile] Add xtile.scatter op and Triton lowering](https://github.com/tensorflow/tensorflow/commit/d203e1bca84724b9e36c021f697ad204bb963b77) | pifon2a |
| 2026-12-28 | [[XLA:OSS] Temporarily make JAX Linux x86 AMD Instinct GPU non-blocking](https://github.com/tensorflow/tensorflow/commit/a6eb06217afbcd4377c5a88015f38e17f33344a8) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
