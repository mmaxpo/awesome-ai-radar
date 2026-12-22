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
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1443.8 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · today</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 21d ago</sub>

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
<sub>2026-09-24 · 2mo ago</sub>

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
| 2026-12-22 | [[XLA][NFC] Merge anchor_ref and tiling_config_verifier into tiling_co…](https://github.com/tensorflow/tensorflow/commit/ee17e3412d33d628eb4e7005fa0a52d25cc366a4) | metaflow |
| 2026-12-22 | [PR #56041: [XLA:GPU][oneAPI] Mock oneAPI compute capability in gpu_ex…](https://github.com/tensorflow/tensorflow/commit/01892823880bbf62d5e711d389b81484ec0e9317) | akhilgoe |
| 2026-12-22 | [[XLA:GPU] Reject scaled dots without non-contracting dims in Triton](https://github.com/tensorflow/tensorflow/commit/775389fcec3be91550390df096b738d749b2feef) | chsigg |
| 2026-12-22 | [Fix wrong _FusedConv2D results for float16 NCHW inputs on GPU.](https://github.com/tensorflow/tensorflow/commit/cfe24194331667ac9a0668b1fe25fd31d9380c32) | paulmcmullin |
| 2026-12-22 | [PR #55867: [ROCm] Ignore third_party libs under tsan rocm builds](https://github.com/tensorflow/tensorflow/commit/12250b48ac1cd74e6fae3ad96026554135694263) | alekstheod |
| 2026-12-22 | [Update GraphDef version to 2814.](https://github.com/tensorflow/tensorflow/commit/da193f472cd530f1d2ef198a7b0f96f47a4d5524) | tensorflower-gardener |
| 2026-12-22 | [compat: Update forward compatibility horizon to 2026-12-22](https://github.com/tensorflow/tensorflow/commit/bccfe170ad591228640d7191f0af4545b65989fb) | tensorflower-gardener |
| 2026-12-22 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/c77716fba9e0743a0a11b039ff73181ad64c1ce7) | tensorflower-gardener |
| 2026-12-22 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/5589f591abe1b1d80107c0d36394c27063009982) | tensorflower-gardener |
| 2026-12-22 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/95519ec0643ff167a2dce578fe42a71cbd89b0dd) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
