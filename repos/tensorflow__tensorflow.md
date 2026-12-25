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
| ⭐ **Stars** | 200.3k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1447.4 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 3d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 24d ago</sub>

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
| 2026-12-25 | [compat: Update forward compatibility horizon to 2026-12-25](https://github.com/tensorflow/tensorflow/commit/53349842a6920f480b32c47d33a8e2a0e3a2fd93) | tensorflower-gardener |
| 2026-12-25 | [Update GraphDef version to 2817.](https://github.com/tensorflow/tensorflow/commit/08502d6ad411d0ea069c0c7f20b628902ddaced5) | tensorflower-gardener |
| 2026-12-25 | [Minor internal changes](https://github.com/tensorflow/tensorflow/commit/5c8f2345702b28d43f3455794415cacc0e710440) | tensorflower-gardener |
| 2026-12-24 | [Reverts 78b52d51822ef7f8549990c437616ba4e1d02f33](https://github.com/tensorflow/tensorflow/commit/a58d9cf7310d7543f0adc7e535d9afb3aac6d518) | tensorflower-gardener |
| 2026-12-24 | [[TF:GPU] Serialize legacy XLA compute stream enqueueing with a per-de…](https://github.com/tensorflow/tensorflow/commit/8e9f8868550c4f6c20d091d4e3fecb1dbe8453d4) | PatriosTheGreat |
| 2026-12-24 | [Avoid temporary std::string copies in StringToHashBucketStrong.](https://github.com/tensorflow/tensorflow/commit/6277444142fd05eedc733f3855312b02b2174e41) | mrry |
| 2026-12-24 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/c9776b3b8bfe56887fa699426176a34a524eb30a) | tensorflower-gardener |
| 2026-12-24 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/b9d27dff2dd17c7d665262b4b5d1912693b12bdd) | tensorflower-gardener |
| 2026-12-24 | [PR #55988: [ROCm] Repin MORI to xla-pin-20261221](https://github.com/tensorflow/tensorflow/commit/c7cbbc58e2c0d16745e99df66c44d9c53f98959b) | pemeliya |
| 2026-12-24 | [Update GraphDef version to 2816.](https://github.com/tensorflow/tensorflow/commit/5917e8118633e79c41ad5b66ee82856ce0fca4f9) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
