# lmcinnes/umap

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/lmcinnes/umap)

> Uniform Manifold Approximation and Projection

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | UMAP: fast dimensionality reduction and visualization |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 8.4k |
| 🍴 **Forks** | 910 |
| 🐞 **Open issues + PRs** | [545](https://github.com/lmcinnes/umap/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `umap` `dimensionality-reduction` `visualization` `machine-learning` `topological-data-analysis` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2017-07-02 |
| 📦 **Latest release** | [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0) — 2026-11-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.5 MB |
| 🌐 **Website** | https://umap-learn.readthedocs.io |

## 📦 Recent releases

### [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Embed combined models without densMAP instead of failing with KeyError by @raashish1601 in https://github.com/lmcinnes/umap/pull/1304
> * Read neighbours straight from the CSR arrays in breadth_first_search() by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1326
> * Initialise new points in update() from the same neighbours as the graph by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1325
> * Allow plot.show() to display interactive plots with search by @Don-Yin in https://github.com/lmcinnes/umap/pull/1321
> * 0.6.0 release version by @lmcinnes in https://github.com/lmcinnes/umap/pull/1333
> …

### [release-0.6.0rc1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0rc1) _(pre-release)_
<sub>2026-11-03 · 1mo ago</sub>

> **What's Changed**
> * Preserve input dtype in transform and fit_transform output by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1253
> * Add py.typed marker for type checkers by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1252
> * Fix _select_font_color ValueError on hex backgrounds by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1251
> * Remove fastmath=True from layouts.py optimization functions by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1255
> * Update pipelines to use uv and turn off macOS builds by @gclendenning in https://github.com/lmcinnes/umap/pull/1258
> …

### [release-0.5.12](https://github.com/lmcinnes/umap/releases/tag/release-0.5.12)
<sub>2026-04-08 · 8mo ago</sub>

> **What's Changed**
> * Remove nomic atlas reference from plotting.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1238
> * [MINOR] Update README.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1241
> * Remove more atlas references / fix doc build warnings by @cakiki in https://github.com/lmcinnes/umap/pull/1243
> * Fix for #1180 and #1200 - NaN loss on Parametric UMAP retraining. by @jacobgolding in https://github.com/lmcinnes/umap/pull/1244
> * Edit distance fixes + fast short ascii method (Myers) by @jh83775 in https://github.com/lmcinnes/umap/pull/1247
> …

### [release-0.5.11](https://github.com/lmcinnes/umap/releases/tag/release-0.5.11)
<sub>2026-01-12 · 11mo ago</sub>

> **What's Changed**
> * Deterministic sort for fast_knn_indices by @bohemian-miser in https://github.com/lmcinnes/umap/pull/1236
> **New Contributors**
> * @bohemian-miser made their first contribution in https://github.com/lmcinnes/umap/pull/1236
> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post2...release-0.5.11

### [release-0.5.10.post2](https://github.com/lmcinnes/umap/releases/tag/release-0.5.10.post2)
<sub>2025-12-11 · 1y ago</sub>

> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post1...release-0.5.10.post2

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Merge pull request #1329 from vineoy/fix/gaussian-energy-wrapped-angle](https://github.com/lmcinnes/umap/commit/d3d169e8054426c60d85a54e610d82dc279a3451) | lmcinnes |
| 2026-12-15 | [Merge pull request #1393 from AryanGurav106/fix/densmap-zero-distance…](https://github.com/lmcinnes/umap/commit/8a95e189c9c23794e0991e1730d5373c8e128e9d) | lmcinnes |
| 2026-12-15 | [Merge pull request #1391 from AryanGurav106/fix/inverse-transform-unique](https://github.com/lmcinnes/umap/commit/99707c186b67f6748982ff24ac57879dbb952275) | lmcinnes |
| 2026-12-15 | [Merge pull request #1396 from lmcinnes/init-balance-scale](https://github.com/lmcinnes/umap/commit/e70de0d37a9eea3a05ebfcb60b612c39263d27f6) | lmcinnes |
| 2026-12-14 | [Start layouts at their force-balance scale (init_rescale="balance")](https://github.com/lmcinnes/umap/commit/3310f1066135d033c06a2f3f61b610f54d3f6d24) | lmcinnes |
| 2026-12-12 | [Count zero edge distances as zero in the densMAP radii](https://github.com/lmcinnes/umap/commit/f19f75cc82acb1aedcdbe943aca7a625a160039d) | AryanGurav106 |
| 2026-12-12 | [Use the deduplicated rows in inverse_transform for unique=True models](https://github.com/lmcinnes/umap/commit/1c1442ec8cfceb22a5987308dacbc7ee31ef9f5b) | AryanGurav106 |
| 2026-12-11 | [Merge pull request #1367 from hj-n/umato-layout](https://github.com/lmcinnes/umap/commit/9ce81f20e57f12f6982c4b75e75bef7477bdb9c4) | lmcinnes |
| 2026-12-11 | [Merge branch 'master' into umato-layout](https://github.com/lmcinnes/umap/commit/4be9f873b6b501abba9e3b4d23e2c17ac0e7b949) | lmcinnes |
| 2026-12-11 | [Merge pull request #1386 from lmcinnes/layout-rework-speedups2](https://github.com/lmcinnes/umap/commit/b204ffd12c9c81a51d8a5e276452320a21c8848b) | lmcinnes |

[See all commits ↗](https://github.com/lmcinnes/umap/commits)

## ⬇️ Get it

```bash
git clone https://github.com/lmcinnes/umap.git
```
