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
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1446.3 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · yesterday</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 22d ago</sub>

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
| 2026-12-23 | [[XLA:GPU] Warn when the autotuner discards a candidate that compiled …](https://github.com/tensorflow/tensorflow/commit/ed685dbaf255311093b38d17793017d2505f9cdc) | chsigg |
| 2026-12-23 | [[XLA:GPU] Keep unit lhs_scale dims when canonicalizing xtile.dot_scaled](https://github.com/tensorflow/tensorflow/commit/a18e5e835fc67104a4b4ec519eaaeff01e44cffb) | chsigg |
| 2026-12-23 | [PR #55812: [XLA:GPU][SPIR-V] Move default address space globals to Cr…](https://github.com/tensorflow/tensorflow/commit/36237ca733f7cc06d24e848c451eb2c87dffd244) | akhilgoe |
| 2026-12-23 | [[XLA:CPU] Test the .so path in many of existing tests](https://github.com/tensorflow/tensorflow/commit/d73e56a2e16944f2e867586e4743821b3d6eeacb) | EusebioDM |
| 2026-12-23 | [[XLA:GPU] Rename TilingConfig anchor fields from parallel/sequential …](https://github.com/tensorflow/tensorflow/commit/cbe53b50e9a14ed9921dcb5cc786b5cad68150c7) | metaflow |
| 2026-12-23 | [[XLA:CPU] Register `__truncsfhf2` and `__extendhfsf2` builtins on Linux](https://github.com/tensorflow/tensorflow/commit/1f61b27a00a0ae246819fbfe27ff549c20026b7f) | EusebioDM |
| 2026-12-23 | [compat: Update forward compatibility horizon to 2026-12-23](https://github.com/tensorflow/tensorflow/commit/8740fc285bb83030893fc7ad391b0268cabee995) | tensorflower-gardener |
| 2026-12-23 | [Update GraphDef version to 2815.](https://github.com/tensorflow/tensorflow/commit/cd5e8ba94d14d522e6aecd1a3d722de59be8273c) | tensorflower-gardener |
| 2026-12-23 | [[TF:XLA] Delete unreachable SetOutputForConstant.](https://github.com/tensorflow/tensorflow/commit/32cd781e4b3587f57f7a8fbfcf02598bcf1bbf62) | PatriosTheGreat |
| 2026-12-23 | [[XLA:CPU] Add ORC-free `xla_aot_function_no_orc`](https://github.com/tensorflow/tensorflow/commit/814d91f8bc5c0612138536777daa9b47a47dd272) | EusebioDM |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
