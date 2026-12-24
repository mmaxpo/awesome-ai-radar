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
| 🐞 **Open issues + PRs** | [780](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1702.0 MB |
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
| 2026-12-24 | [Fix TZstdDecompress missing truncated frames at read boundaries](https://github.com/catboost/catboost/commit/3199939d50cb24d66ea39eb039421df40501a77b) | tobo |
| 2026-12-24 | [Separate Rust build script execution from crate compilation](https://github.com/catboost/catboost/commit/e59a77c45729181567e2c87a04f90f979f8b734b) | 4JustMe4 |
| 2026-12-23 | [Fix column_description parameter.](https://github.com/catboost/catboost/commit/0ec249b13e9a60501dd84135aa0fb38893ae3fe2) | andrey-khropov |
| 2026-12-23 | [Update contrib/libs/zstd to 1.6.0](https://github.com/catboost/catboost/commit/dc8d05029a3ec410984244996109533f35a66cb7) | robot-piglet |
| 2026-12-23 | [Support interruptible TCP connections](https://github.com/catboost/catboost/commit/9b12e12054c834e5e18bc613358c1c4d3c7e5641) | dimdim1177 |
| 2026-12-23 | [Add optional chunk reuse to TOneOneQueue and TManyOneQueue](https://github.com/catboost/catboost/commit/63d3a0dc674f205fb4231f6f87999059cbf5fa27) | tobo |
| 2026-12-23 | [Make Rust host artifacts relocatable and build archives reproducible](https://github.com/catboost/catboost/commit/969c9c720d8b1e9439c00a0e3f00b563442d9f03) | 4JustMe4 |
| 2026-12-22 | [fetch_from_sandbox.py не ходит в сеть](https://github.com/catboost/catboost/commit/1672b278035d6a43b21ae8ccea31f50fd0c12e12) | jolex007 |
| 2026-12-21 | [Bump http-cache-semantics from 4.1.1 to 4.3.0 in /catboost/python-pac…](https://github.com/catboost/catboost/commit/f8e1caec5cc9defbf55c1fa3e3853f40755ff058) | dependabot[bot] [49699333+dependabot |
| 2026-12-21 | [Make CatBoost LDA projections deterministic for a single observed class](https://github.com/catboost/catboost/commit/b7d8ef6accea3667327f86831807054ad1b956e9) | tobo |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
