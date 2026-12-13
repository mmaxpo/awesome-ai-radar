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
| ⭐ **Stars** | 201.3k |
| 🍴 **Forks** | 77.2k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1436.5 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 13d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 26d ago</sub>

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
| 2026-12-13 | [Validate operand counts and shape/sharding compatibility for memory a…](https://github.com/tensorflow/tensorflow/commit/1f319d3b3e48ebc8a7555cd7709e7979e4b6e9cf) | tensorflower-gardener |
| 2026-12-13 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/628e06b5952b3295eadc046445bd55f083bbab60) | tensorflower-gardener |
| 2026-12-13 | [Update GraphDef version to 2805.](https://github.com/tensorflow/tensorflow/commit/7e105872e872486cc2ef500c06f44a2685bf5a59) | tensorflower-gardener |
| 2026-12-13 | [compat: Update forward compatibility horizon to 2026-12-13](https://github.com/tensorflow/tensorflow/commit/45e03d22aceccb7fc7dfc5282bf1b1940afcb4be) | tensorflower-gardener |
| 2026-12-13 | [[XLA] Run DynamicPadder for static dynamic-reshape and dynamic custom…](https://github.com/tensorflow/tensorflow/commit/2061489b99377f9749bb92f80c72f53b60b45437) | chsigg |
| 2026-12-13 | [Import distinct named sharding meshes deterministically in ImportShar…](https://github.com/tensorflow/tensorflow/commit/e3e0bcfb18b7f7dbe973bb26a6ff51fe41ea8c79) | bixia1 |
| 2026-12-12 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/c66d7c477c464b07f19fd6733293279f1765ba79) | h-joo |
| 2026-12-12 | [[XLA:CPU] Add `AGENTS.md` guidelines for `xla/backends/cpu`](https://github.com/tensorflow/tensorflow/commit/000428266252a08f5eb57021415399e07378c1ae) | seantalts |
| 2026-12-12 | [[XLA:SPMD] Clear indices_are_sorted on all uneven scatter index padding](https://github.com/tensorflow/tensorflow/commit/08aa8cfcc13d16af54145571562da3b262a3bffa) | SamGinzburg |
| 2026-12-12 | [[Shardy] Guard PartialReduce Stage 2 comparator select for init identity](https://github.com/tensorflow/tensorflow/commit/8221ca0771377b0521ba7eff3808399156143253) | SamGinzburg |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
