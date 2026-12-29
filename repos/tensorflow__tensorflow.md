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
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1450.3 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 7d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 28d ago</sub>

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
| 2026-12-29 | [Migrate CPU and Triton codegen callers to SymbolicExprContext.](https://github.com/tensorflow/tensorflow/commit/8eb0e99e7a43459ec636420154199515cef2e092) | pifon2a |
| 2026-12-29 | [Support multi-index-dimension gather in symbolic tiling and XTile cod…](https://github.com/tensorflow/tensorflow/commit/aecd005557ac42cf9a6980cd3b175f29f5744d53) | pifon2a |
| 2026-12-29 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/76474c5622e40ce6b1e11a789ddf163355bb2bc5) | tensorflower-gardener |
| 2026-12-29 | [PR #56268: [ROCm] Use MI350 Triton configs on gfx1250](https://github.com/tensorflow/tensorflow/commit/064061e5146ff9177e92269fc8af7d12eedb5538) | zoranjovanovic-ns |
| 2026-12-29 | [[XLA] Reland: Hoist transpose bitcast out of slice(bitcast(concat(...)))](https://github.com/tensorflow/tensorflow/commit/01ee6c3982bc31281fff60e89117eb1576016c5c) | ilya-biryukov |
| 2026-12-29 | [[XLA:GPU] Emit non-default-layout reductions and inserts in physical …](https://github.com/tensorflow/tensorflow/commit/dcbfe680cdfd31f4a9e7847bf9e31c21c20ffb33) | ilya-biryukov |
| 2026-12-29 | [Tableify cost model metrics](https://github.com/tensorflow/tensorflow/commit/c7115585508da77dce10b67869003a0678264487) | nputikhin |
| 2026-12-29 | [Migrate shared emitter callers to SymbolicExprContext.](https://github.com/tensorflow/tensorflow/commit/7b90b67bf14b9fe3d136a5aec8107e5f1307a682) | pifon2a |
| 2026-12-29 | [Migrate GPU emitter callers to SymbolicExprContext.](https://github.com/tensorflow/tensorflow/commit/d01cb9ffa776a441da6226c9100ac0d80489151b) | pifon2a |
| 2026-12-29 | [Migrate xtile callers to SymbolicExprContext.](https://github.com/tensorflow/tensorflow/commit/13bfab960d0ce99d5e76c0002cc679521cdff068) | pifon2a |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
