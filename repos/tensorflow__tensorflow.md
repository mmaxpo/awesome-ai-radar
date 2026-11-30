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
| ⭐ **Stars** | 201.9k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.4k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.21.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0) — 2026-03-06 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1421.2 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 13d ago</sub>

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
<sub>2026-03-06 · 8mo ago</sub>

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

### [v2.21.0-rc0](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0-rc0) — TensorFlow 2.21.0-rc0 _(pre-release)_
<sub>2026-02-09 · 9mo ago</sub>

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
| 2026-11-30 | [[XLA:GPU] Forward execution_scoped_state in CustomCallThunk::Record.](https://github.com/tensorflow/tensorflow/commit/42ba56504aa5a9efb93d42cada1aff49ddd40e2e) | chsigg |
| 2026-11-30 | [PR #53884: Bump actions/setup-go from 7.0.0 to 7.1.0](https://github.com/tensorflow/tensorflow/commit/5c8652a11bf76144f4726f70d6263e0b837c3ccc) | dependabot[bot] |
| 2026-11-30 | [Support Softcapped SwiGLU activation in the XNNPACK MoE delegate kernel.](https://github.com/tensorflow/tensorflow/commit/f672e28c8e03f0f9e52268b33a2362b4ae0d0f85) | tensorflower-gardener |
| 2026-11-30 | [Integrate LLVM at llvm/llvm-project@c622ffa1ba30](https://github.com/tensorflow/tensorflow/commit/fa4d0f894d1be725150a541f7b5525778f8173e5) | tensorflower-gardener |
| 2026-11-30 | [Remove unused GPU dependencies from xla/codegen/emitters/](https://github.com/tensorflow/tensorflow/commit/c9480333070ba2017c0fb4a0f2b8de72013e3b81) | akuegel |
| 2026-11-30 | [MLIR interpreter dialects need to pass handles for runtime-managed re…](https://github.com/tensorflow/tensorflow/commit/842c0bca5fe158004f4f6080418dd6fbf5cdaac2) | dextero |
| 2026-11-30 | [Integrate Triton up to 5155a9a3901a8243f36b6af3377d8260c6e8405a](https://github.com/tensorflow/tensorflow/commit/a5dcaad7ff41d32132d96e7ae9b4a4776358a132) | mydatascience |
| 2026-11-30 | [[XLA] Document C++20 idioms and compatibility boundaries in AGENTS.md](https://github.com/tensorflow/tensorflow/commit/b1b7247a5520df42c8cf9d37b7685b14fda53677) | chsigg |
| 2026-11-30 | [Avoid double-pushing tombstones in HloComputation constructor](https://github.com/tensorflow/tensorflow/commit/4826186a4693953015dfd7b856904dbfc0c5e6bf) | tensorflower-gardener |
| 2026-11-30 | [[XLA:GPU] Reject reduction ops for non-reducible FP8 types in NCCL an…](https://github.com/tensorflow/tensorflow/commit/36c050ffd4618378c014dad71b0174f643d3ef7d) | mooskagh |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
