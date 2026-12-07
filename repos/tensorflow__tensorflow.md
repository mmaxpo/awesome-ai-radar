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
| ⭐ **Stars** | 201.4k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1423.4 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 6d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 20d ago</sub>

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

### [v2.21.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0-rc1) — TensorFlow 2.21.0-rc1 _(pre-release)_
<sub>2026-03-02 · 9mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> **Major Features and Improvements**
> * `tf.lite`
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [[xla:cpu] xla_compile: instrument AOT CPU code with msan under --conf…](https://github.com/tensorflow/tensorflow/commit/c585ccdf03ff171bb584dd26a15b3e42811412fa) | cota |
| 2026-12-07 | [PR #54113: [XLA] Fix imaginary NaN handling in HloParser::SetValueInL…](https://github.com/tensorflow/tensorflow/commit/1b08486a373c02ab1eef9116b1c5f3c86ea4583e) | BlueIrisSky |
| 2026-12-07 | [[XLA:GPU] Record symbolic concatenate alignment constraints in Tiling…](https://github.com/tensorflow/tensorflow/commit/034f9dc7bda89bab81ad8acbdd2add3ad240c658) | metaflow |
| 2026-12-07 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/7bd4522d2cd8b1bd53bbf218e179c0c0448b0bb1) | tensorflower-gardener |
| 2026-12-07 | [[XLA] Check tuple subshapes in BFloat16ConversionFolding](https://github.com/tensorflow/tensorflow/commit/dd4475d67088c5687630402979f832c5de8eada6) | thcmbs |
| 2026-12-07 | [[XLA:CPU] Lower CPU exp to YNNPACK SIMD bitcode kernels.](https://github.com/tensorflow/tensorflow/commit/06127b19f1ddd32836c02fe713c32599db851513) | kodlan |
| 2026-12-07 | [[xla:cpu] elementwise_benchmark_test: split into per-op and per-type …](https://github.com/tensorflow/tensorflow/commit/afbd2ce3f77aec29b37149d675b0e612d91ab7c6) | cota |
| 2026-12-07 | [Apply large 2nd-minor layout before copy_to_vmem in Pallas matmul ben…](https://github.com/tensorflow/tensorflow/commit/ee376e01bb63b6206df698409e3bfde595a09f81) | tensorflower-gardener |
| 2026-12-07 | [In Python 3.15, `PyModuleObject` added per-module state lifecycle fie…](https://github.com/tensorflow/tensorflow/commit/0d6420d64d4e80eaddb4445c1fef3c8954906bfd) | tensorflower-gardener |
| 2026-12-07 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/2ab659fa003d32cbd534781384e80cae23e7e330) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
