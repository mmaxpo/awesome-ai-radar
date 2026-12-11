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
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 419.7 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 11d ago</sub>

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
| 2026-12-11 | [ENH: Add double_precision=None in to_json (#72626)](https://github.com/pandas-dev/pandas/commit/7fecd82f416be57b25f7a32607fe214ab855b81c) | rhshadrach |
| 2026-12-11 | [FIX: duplicate indices in sparse series from coo matrix (#72650)](https://github.com/pandas-dev/pandas/commit/34eeda4d09d22264961ed51e4ea24a5fcb2fd273) | kianelbo |
| 2026-12-11 | [STY: Enable ruff rule UP047 (non-pep695-generic-function) (#72967)](https://github.com/pandas-dev/pandas/commit/b6af8951872f8360814dc0512d75b65d018ba739) | Navjot-Singh265 |
| 2026-12-11 | [CHORE/DOC: Use Rediraffe for redirects (#72938)](https://github.com/pandas-dev/pandas/commit/6d25c4a258430e7ba216380313dabcd839413e73) | afeld |
| 2026-12-11 | [ERR: consistent messages for invalid setitem values (GH#60218) (#72152)](https://github.com/pandas-dev/pandas/commit/2e66d5fbe77f10d936f9e4b720cfd59f3fda3277) | jbrockmendel |
| 2026-12-11 | [REGR: Series.map with nullable int NA and a uint-indexed mapper (#72633)](https://github.com/pandas-dev/pandas/commit/d7b202d71a724d88e09a0c7feb0b46ac44ddebcc) | jbrockmendel |
| 2026-12-11 | [BUG: raise ValueError for invalid limit_area in ffill and bfill (GH#7…](https://github.com/pandas-dev/pandas/commit/621502686171a32a69ab29c41a308d50996030e3) | rrawat10 |
| 2026-12-10 | [BUG: origin="end" changed resample closed/label defaults where origin…](https://github.com/pandas-dev/pandas/commit/5078dac04d1c3c11ecac462db1d59d8b750bae50) | jbrockmendel |
| 2026-12-10 | [BUG: DataFrameGroupBy.transform misaligning reindexed UDF results (GH…](https://github.com/pandas-dev/pandas/commit/4c066659ba2f8f8da2ef3d2c990b8f879ffdcb25) | jbrockmendel |
| 2026-12-10 | [BUG: DataFrame.apply(raw=True) with list-like results of a different …](https://github.com/pandas-dev/pandas/commit/b974e51ed64a8e29a27ff4f968fafcb6e715382c) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
