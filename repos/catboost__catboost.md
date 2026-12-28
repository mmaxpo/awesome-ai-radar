# catboost/catboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/catboost/catboost)

> A fast, scalable, high performance Gradient Boosting on Decision Trees library, used for ranking, classification, regression and other machine learning tasks for Python, R, Java, C++. Supports computation on CPU and GPU.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that handles categorical features well |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 9.3k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [783](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1702.1 MB |
| 🌐 **Website** | https://catboost.ai |

## 📦 Recent releases

### [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — Node package release 1.27.0 
<sub>2026-02-21 · 10mo ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.10)
> * Fix prediction of type `Probability` on CPUs that do not have SSE4 instruction set (that includes all ARM CPUs).
>   Values with probability 0 have been erroneously computed as `nan`.
> * Fix a race condition in error messages in exceptions in multithreaded programs.
> * \[Performance\]\[Windows\] `__SSE__` compiler flag was not enabled for Windows builds with MSVC compiler. This affected code that relied on this flag including quantization during model inference. It is important to note that the compiler itself was configured for SSE support and could still apply automatic SSE optimizations.
> * \[Build\] Switch to Conan 2.x. #2582
> …

### [v1.2.10](https://github.com/catboost/catboost/releases/tag/v1.2.10) — 1.2.10
<sub>2026-02-19 · 10mo ago</sub>

> **New features**
> * \[JVM applier\] Add `predictTransposed` method #2927. Thanks to @levs2001.
> * \[Spark\]: Support Spark 4.0.x and 4.1.x #2946. Thanks to @jdries.

### [v1.2.9](https://github.com/catboost/catboost/releases/tag/v1.2.9) — 1.2.9
<sub>2026-02-18 · 10mo ago</sub>

> > :warning: **There are no JVM artifacts for this release due to issues with publishing.**: They are available in the next release 1.2.10.
> **Major changes**
> * \[Python-package\] Add [`polars`](https://docs.pola.rs/api/python/stable/reference/index.html) input data support. #2524.
>   `Polars` data structures are supported for features, labels and auxiliary data like `weight`, `timestamp` etc.
> **New features**
> * \[R-package\] Make 'predict' an S3 method #1657. Thanks to @david-cortes.
> …

### [v1.2.8](https://github.com/catboost/catboost/releases/tag/v1.2.8) — 1.2.8
<sub>2025-04-13 · 1y ago</sub>

> **Python package**
> * Support Python 3.13 #2748. Thanks to @jeremy010203.
> * Support NumPy 2.x. #2671
> * Drop support for obsolete Python 3.7.
> * Use the proper name of the implementation class as a string id when storing values calculated for custom metrics on GPU. #1792
> * Propagate exceptions from custom metrics code on GPU. #1792
> …

### [node-package-v1.26.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.26.0) — Node package release 1.26.0
<sub>2024-12-07 · 2y ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.7)
> * Fix MultiClassification models support. #1903
> * Fix predict on GPU. #1901, #1923.
> * Make specifying categorical features parameter optional.
> * Support text and embedding features. #2523
> * Add support for 'MultiProbability' prediction type
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Use Y_NO_UNIQUE_ADDRESS instead [[no_unique_address]] for Windows builds](https://github.com/catboost/catboost/commit/7077bc9bdbf4acd7ecd63e92445d1071edda261e) | yuri-pechatnov |
| 2026-12-28 | [YTFLOW: Allow empty deleters to share storage in ref-counted wrappers](https://github.com/catboost/catboost/commit/9310a6e1652ab58ef3b8e2010644d1ed7b6a7b3d) | yuri-pechatnov |
| 2026-12-28 | [Make CatBoost LDA projections deterministic for ranking and regression](https://github.com/catboost/catboost/commit/5ba3991ce6f08be1051f997a24990deff20c05b1) | tobo |
| 2026-12-27 | [Document 'data_can_be_none' parameter.](https://github.com/catboost/catboost/commit/cc36e44a460d93822706207be228269092286392) | andrey-khropov |
| 2026-12-26 | [Doxygenize](https://github.com/catboost/catboost/commit/546c4a72d443e7b9d2ab59f3ce80fd5e57c4d3ed) | andrey-khropov |
| 2026-12-25 | [Выбор уровня сжатия LZ4 HC и повторное использование контекстов Zstd](https://github.com/catboost/catboost/commit/7cf1498695812c7baf2f6db3e5e45baef5c591ef) | iajwjw |
| 2026-12-25 | [Do not use a default value handler in SetFlag / StoreTrue / StoreFalse](https://github.com/catboost/catboost/commit/7d03c023dc8aebfb7a95e6be769eabd9fa7b1cb9) | georgthegreat |
| 2026-12-25 | [use a bit faster visit](https://github.com/catboost/catboost/commit/3b0d70d0f0241f581c28b0166758949d9d508e60) | ilnurkh |
| 2026-12-25 | [Intermediate changes](https://github.com/catboost/catboost/commit/7bb706857c24ca0e7bf7be642ae0e676e5180961) | robot-piglet |
| 2026-12-25 | [ability to visit elements without double type checks](https://github.com/catboost/catboost/commit/f2895050e6c7541fe64451575d546908ec162462) | ilnurkh |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
