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
| ⭐ **Stars** | 29.0k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [463](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 17% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 2026-09-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.3 MB |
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
<sub>2026-08-04 · 3mo ago</sub>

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
| 2026-11-29 | [[python] Add type hints to plotting, tracker, SHAP and eval metric te…](https://github.com/dmlc/xgboost/commit/73b97548e906151ff51317b01bca863cc03ad8c8) | leninworld |
| 2026-11-29 | [[python] Reject constructor metadata when DMatrix uses a data iterato…](https://github.com/dmlc/xgboost/commit/9cf879c0a354462275d710de62127d818cdb7856) | WeiLiuu |
| 2026-11-29 | [[python] Handle automatic thread counts in custom ranking metrics. (#…](https://github.com/dmlc/xgboost/commit/9edb2bc8d0fa14d26390c32242538c36bd4fd69f) | WeiLiuu |
| 2026-11-29 | [[python] Add type hints to early stopping and training continuation t…](https://github.com/dmlc/xgboost/commit/62ac9dfc723c9b37f7b605183356918d915f7ff7) | leninworld |
| 2026-11-27 | [Fix tweedie-nloglik at rho=1 (#12849)](https://github.com/dmlc/xgboost/commit/4b6dcbabfba325f9b827c518d367dcadda95c93d) | ZainnQureshii |
| 2026-11-25 | [[python] drop unnecessary 'setuptools' uses (#12894)](https://github.com/dmlc/xgboost/commit/eca74538c55137543821206f11d57bb89c1d8ec3) | jameslamb |
| 2026-11-25 | [Register SYCL quantile objective kernels through kernel dispatch (#12…](https://github.com/dmlc/xgboost/commit/e338746156a274320c6b5f71039f62ea207d3625) | avolkov-intel |
| 2026-11-25 | [Revert "Cap OpenMP loop threads at the loop size (#12792)" (#12852)](https://github.com/dmlc/xgboost/commit/f2ba9365c218b952a1c2925506fc69cb6efb8404) | nh13 |
| 2026-11-24 | [Bump the github-actions group with 2 updates (#12890)](https://github.com/dmlc/xgboost/commit/8bb836c166d98876393cac8ead9d97f5bc3919e2) | dependabot[bot] |
| 2026-11-19 | [[R] Warn about ignored arguments in `predict.xgboost` (#12616)](https://github.com/dmlc/xgboost/commit/e0e4564aea606e688b6db58d6a9235ac19748dcb) | Eliaaazzz |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
