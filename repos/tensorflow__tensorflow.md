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
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1441.8 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 20d ago</sub>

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
| 2026-12-21 | [Update TPU data non-determinism docs](https://github.com/tensorflow/tensorflow/commit/c2ee733541c027cf84d4fb7fb77723e505afa2f4) | tensorflower-gardener |
| 2026-12-21 | [[XLA:FFI] Remove unused internal extension field from FFI extension s…](https://github.com/tensorflow/tensorflow/commit/d8b50f1083856901de5f67222a852674d7497f52) | sohaibiftikhar |
| 2026-12-21 | [Document non-only SM100+ tags and Google vs OSS semantics.](https://github.com/tensorflow/tensorflow/commit/c1a9f7abe3b6c0d7996bc7c01113611f50f137e3) | tensorflower-gardener |
| 2026-12-21 | [[XLA:GPU][NFC] Move CollectiveConfig into its own target.](https://github.com/tensorflow/tensorflow/commit/677f9d057dc3e342c740206277b382b68cab5d98) | sohaibiftikhar |
| 2026-12-21 | [Add target_compute_capability field to GpuTargetConfig](https://github.com/tensorflow/tensorflow/commit/89064a81cfa9b1f7bed05d4c392c6619820b0b59) | beckerhe |
| 2026-12-21 | [[XLA][Tiling] Replace MultiTileVarInfo with DimensionSemantics::kWind…](https://github.com/tensorflow/tensorflow/commit/6b4b51bf1c1b23c1b6222028951ba4ef49f875fd) | pifon2a |
| 2026-12-21 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/f84abb1aacc4dd9f0fa46da5fe533c7da00a8167) | tensorflower-gardener |
| 2026-12-21 | [Emit per-repeat XProf step markers in FunctionalHloRunner.](https://github.com/tensorflow/tensorflow/commit/ee820025770ec9cd59573e763e250faeb25b029e) | vickyliu-go4it |
| 2026-12-21 | [Fix multi-operand collective-permute cost in GpuHloCostAnalysis.](https://github.com/tensorflow/tensorflow/commit/df41ea75ff68a3f420f0a4001a74ad8547afb43d) | mydatascience |
| 2026-12-21 | [Promote CPU _FusedMatMul bfloat16 computation to float32](https://github.com/tensorflow/tensorflow/commit/b6ca59d6ae703e9dab615c0b48433db2af4c4bb5) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
