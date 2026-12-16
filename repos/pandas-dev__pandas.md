# pandas-dev/pandas

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pandas-dev/pandas)

> Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | The standard Python data-analysis library (cheat sheet in doc/cheatsheet) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 50.8k |
| 🍴 **Forks** | 20.9k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 422.3 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 15d ago</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.1.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.1.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0) — pandas 3.1.0
<sub>2026-10-22 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.0.
> This release includes some new features, bug fixes, and performance improvements. We recommend that all users upgrade to this version.
> Highlights include:
> - [New `DataFrame.select()` and updated `DataFrame.filter()` method](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#new-method-dataframe-select)
> - [Faster `pd.read_csv()`, with parallel reads of large files](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#whatsnew-310-enhancements-read-csv)
> See the [detailed release notes](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html) for a list of all the changes.
> …

### [v3.1.0rc0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0rc0) — pandas 3.1.0rc0 _(pre-release)_
<sub>2026-09-30 · 2mo ago</sub>

> We are pleased to announce a release candidate for pandas 3.1.0.
> See the [whatsnew](https://pandas.pydata.org/docs/dev/whatsnew/v3.1.0.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade --pre pandas==3.1.0rc0
> Or from conda-forge
>     conda install -c conda-forge/label/pandas_rc pandas==3.1.0rc0
> …

### [v3.0.6](https://github.com/pandas-dev/pandas/releases/tag/v3.0.6) — pandas 3.0.6
<sub>2026-09-17 · 2mo ago</sub>

> We are pleased to announce the release of pandas 3.0.6.
> This is a patch release in the 3.0.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.0.x series upgrade to this version. This is also the first release to support Python 3.15.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.0.6.html) for a list of all the changes.
> Pandas 3.0 supports Python 3.11 and higher.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.0.*
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [REGR: DataFrame.loc dropping list-like values on a frame with no colu…](https://github.com/pandas-dev/pandas/commit/f1f5295f806d6c400d1b8a94325377fcc1c22717) | jbrockmendel |
| 2026-12-16 | [BUG: narrow uint Index matching out-of-range int keys (#72630)](https://github.com/pandas-dev/pandas/commit/196d77c796b682ec059df340b6ef7f42837c1c44) | jbrockmendel |
| 2026-12-16 | [BUG: DataFrame.diff with axis=1 raising for bool dtype (#72258)](https://github.com/pandas-dev/pandas/commit/64339536b7d6c5939d1b903f88372d22a0b44385) | dilksh-sharma |
| 2026-12-16 | [BUG: fix np.all/np.any on PyArrow-backed arrays (#72592)](https://github.com/pandas-dev/pandas/commit/f462f69d629a88b983fab95455135a4726f3422f) | Sid13SST |
| 2026-12-16 | [BUG: Clearer error from Series.unstack when unstacking all levels (#7…](https://github.com/pandas-dev/pandas/commit/19e52fec0c986e8c480d3e6a6ba6ec07ceea2727) | rhshadrach |
| 2026-12-16 | [ENH: DataFrame constructor accepts a dict for dtype (GH#71142) (#71692)](https://github.com/pandas-dev/pandas/commit/341129d8ec4cfd6f2218ffc391c9ee622b2cd16c) | jbrockmendel |
| 2026-12-15 | [BUG: .loc with a tuple label on a non-MultiIndex axis (GH#21574) (#72…](https://github.com/pandas-dev/pandas/commit/8459eb52767ab027f5f552cf9bfe51579f7c28a2) | jbrockmendel |
| 2026-12-15 | [BUG: DataFrame.isetitem with several positions could scramble column …](https://github.com/pandas-dev/pandas/commit/ffe1306952d166da36b730e2134efd7da1c85266) | jbrockmendel |
| 2026-12-15 | [BUG: raise for non-bool regex in Series.str.contains/replace/split (#…](https://github.com/pandas-dev/pandas/commit/c26aa9f9dd2db104bbd5ffc5e6036587007dfb9b) | jbrockmendel |
| 2026-12-15 | [CLN: use Series wording for out-of-bounds Index.take (#73028)](https://github.com/pandas-dev/pandas/commit/7ccb2817a6aff48226789a8ff83e5ef4c3e7fc32) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
