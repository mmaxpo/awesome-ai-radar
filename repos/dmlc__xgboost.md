# dmlc/xgboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/dmlc/xgboost)

> Scalable, Portable and Distributed Gradient Boosting (GBDT, GBRT or GBM) Library,  for Python, R, Java, Scala, C and more. Runs on single machine, Hadoop, Spark, Dask, Flink and DataFlow

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that wins tabular-data competitions |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 29.1k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [466](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 16% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 2026-09-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.7 MB |
| 🌐 **Website** | https://xgboost.readthedocs.io/ |

## 📦 Recent releases

### [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 3.3.1 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.3.0 release, except that it now support Python 3.11.

### [v3.4.2](https://github.com/dmlc/xgboost/releases/tag/v3.4.2) — 3.4.2 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.4.1 release, except that it now supports Python 3.11.

### [v3.4.1](https://github.com/dmlc/xgboost/releases/tag/v3.4.1) — 3.4.1 Patch Release
<sub>2026-08-15 · 3mo ago</sub>

> **What's Changed**
> * [jvm] Fix batch predict for SparseVector features (#12347)
> *  Fix model slicing with category container. (#12462)
> **Full Changelog**: https://github.com/dmlc/xgboost/compare/v3.4.0...v3.4.1
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> …

### [v3.4.0](https://github.com/dmlc/xgboost/releases/tag/v3.4.0) — Release 3.4.0 stable
<sub>2026-08-04 · 4mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.4.0.html
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

### [v3.3.0](https://github.com/dmlc/xgboost/releases/tag/v3.3.0) — Release 3.3.0 stable
<sub>2026-06-17 · 5mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.3.0.html
> **Additional artifacts:**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Small cleanups for GPU updaters. (#12969)](https://github.com/dmlc/xgboost/commit/6b3c4dee7c3cc531395231a13e55999fc0e60b18) | trivialfis |
| 2026-12-11 | [Partition GPU histogram rows directly from expand entries (#12966)](https://github.com/dmlc/xgboost/commit/e453b29e4620063e79e8e5bd5e96221bdf953044) | RAMitchell |
| 2026-12-11 | [Unify the Python softmax definitions. (#12970)](https://github.com/dmlc/xgboost/commit/87e87d2fd387fee9a5e43a864ad09ed7831f46d4) | trivialfis |
| 2026-12-11 | [[python] Validate the feature names assigned to a Booster (#12846)](https://github.com/dmlc/xgboost/commit/6b7021d0b0ccdf913e2e35404106ffabd9d7f9fe) | caxaxa |
| 2026-12-11 | [Return accepted splits and parents for child evaluation from Driver::…](https://github.com/dmlc/xgboost/commit/9479be92ff00a2149d9376d5af66f6b58c2465a9) | RAMitchell |
| 2026-12-11 | [Validate Arrow dictionary category names and offsets (#12786)](https://github.com/dmlc/xgboost/commit/a5928343500b50a6b63f36e85c79b942735dc5c7) | resonance-null |
| 2026-12-11 | [[dask] Keep the objective set on DaskXGBClassifier (#12952)](https://github.com/dmlc/xgboost/commit/1d76faa689e41ef075d63d22d874c0263cae5655) | mekala27-45 |
| 2026-12-11 | [[doc] Show how to save and restore booster configuration in R and Pyt…](https://github.com/dmlc/xgboost/commit/34c71bd9028eafd475678f36116a8e7f949ad1ef) | dsmolchanov |
| 2026-12-11 | [Fix compiler warnings from clang. (#12959)](https://github.com/dmlc/xgboost/commit/0846cd2caa93b5ac23849d6f50bbb63c9c17b8f7) | trivialfis |
| 2026-12-10 | [Reuse parent histogram buffer for CUDA updaters. (#12962)](https://github.com/dmlc/xgboost/commit/32c8085aa733e7a3102365248eaa70161194c9b6) | trivialfis |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
