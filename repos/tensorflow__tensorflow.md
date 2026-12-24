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
| ⭐ **Stars** | 200.2k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1449.0 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 2d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 23d ago</sub>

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
| 2026-12-24 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/c9776b3b8bfe56887fa699426176a34a524eb30a) | tensorflower-gardener |
| 2026-12-24 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/b9d27dff2dd17c7d665262b4b5d1912693b12bdd) | tensorflower-gardener |
| 2026-12-24 | [PR #55988: [ROCm] Repin MORI to xla-pin-20261221](https://github.com/tensorflow/tensorflow/commit/c7cbbc58e2c0d16745e99df66c44d9c53f98959b) | pemeliya |
| 2026-12-24 | [Update GraphDef version to 2816.](https://github.com/tensorflow/tensorflow/commit/5917e8118633e79c41ad5b66ee82856ce0fca4f9) | tensorflower-gardener |
| 2026-12-24 | [compat: Update forward compatibility horizon to 2026-12-24](https://github.com/tensorflow/tensorflow/commit/bffbb1c9026c04be3d914d8d4140c819b810c324) | tensorflower-gardener |
| 2026-12-24 | [Update XLA hlo_dump_ui_bin_sanitized.js golden after safevalues update.](https://github.com/tensorflow/tensorflow/commit/072337be30cb97c49924895f4a7bb760d88dd53a) | tensorflower-gardener |
| 2026-12-24 | [[IFRT] Update `program_memory_tracer_test_lib` and `xla_executable_im…](https://github.com/tensorflow/tensorflow/commit/9878a98c9b51232578d8009e9cff819b416ef28e) | junwhanahn |
| 2026-12-24 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/ca509e93b72bd2cc8e8c67cd643b6e9d0f9f7ace) | tensorflower-gardener |
| 2026-12-24 | [[XLA:GPU] Skip NCCL barrier prep when RaggedAllToAll cannot use it.](https://github.com/tensorflow/tensorflow/commit/846a761e0b5e65e1fd4553b59b561a9a42f24a58) | sunnyps |
| 2026-12-24 | [Integrate LLVM at llvm/llvm-project@68037a5bb333](https://github.com/tensorflow/tensorflow/commit/606b43ae3da38d3dd29859ee483e6c95d4450aa1) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
