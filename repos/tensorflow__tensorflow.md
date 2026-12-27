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
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1447.9 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 5d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 26d ago</sub>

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
| 2026-12-27 | [[XLA:GPU] Match Triton computation exceptions in PriorityFusion](https://github.com/tensorflow/tensorflow/commit/b2817dc4d6d41e2dfda278b53f27ef8c87f67655) | metaflow |
| 2026-12-27 | [[XLA:GPU] Check Triton grid limits from Schedule instead of root shapes](https://github.com/tensorflow/tensorflow/commit/7f9d27e98c5ee173af83519407c58c9f9b7d1bc5) | metaflow |
| 2026-12-27 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/5d05580982c436d5ee22b5382a9031c53c457d07) | tensorflower-gardener |
| 2026-12-27 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/953456bed8ce5543f6c0106d5e9af889326ee828) | tensorflower-gardener |
| 2026-12-27 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/999574a4cf810dab29e445c672f2ab4a1a0392c9) | tensorflower-gardener |
| 2026-12-27 | [Add TilingSpace::ToString(SymbolicExpr) and BuildIndexingMap helpers.](https://github.com/tensorflow/tensorflow/commit/51aec728ae8704fbe6f00ae14f7e32ee9588d263) | metaflow |
| 2026-12-27 | [compat: Update forward compatibility horizon to 2026-12-27](https://github.com/tensorflow/tensorflow/commit/5685c5eb20f773b6f17a4a9c9a792f8412e4e746) | tensorflower-gardener |
| 2026-12-27 | [Update GraphDef version to 2819.](https://github.com/tensorflow/tensorflow/commit/6f401498caa1b9efec9f46322411f4a741cb7477) | tensorflower-gardener |
| 2026-12-26 | [Invoke GL calls via lambda and outline errors in TFLITE_GPU_CALL_GL.](https://github.com/tensorflow/tensorflow/commit/950a8e0a9516ce1240019768ed29bb01b723a51b) | tensorflower-gardener |
| 2026-12-26 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/11ec4fcdb9fa4d7f473b5367bb1585dea980a986) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
