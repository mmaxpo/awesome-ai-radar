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
| ⭐ **Stars** | 50.7k |
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 417.9 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 2d ago</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 28d ago</sub>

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
| 2026-12-03 | [BUG: Series/Index.equals with NaN inside tuples or lists (GH#45945) (…](https://github.com/pandas-dev/pandas/commit/a49fc3a293b7bce555b32a6b70314a50349ff465) | jbrockmendel |
| 2026-12-03 | [DOC: document adding an Accessor to groupby/resample/window classes (…](https://github.com/pandas-dev/pandas/commit/5856e569fe57ea084af80a418ec9c1ccc2e463de) | jbrockmendel |
| 2026-12-03 | [BUG: read_fwf reading comments outside every column as data (GH#53922…](https://github.com/pandas-dev/pandas/commit/61324d8f078fa517fe75176157db98cb79e7706b) | jbrockmendel |
| 2026-12-03 | [DOC: fix docstring defaults that disagree with actual behavior (GH#59…](https://github.com/pandas-dev/pandas/commit/75810e3add826785db26410cdd82a2d5ecf10f4d) | jbrockmendel |
| 2026-12-02 | [BUG fix RangeIndex intersection sort with negative steps (#72525)](https://github.com/pandas-dev/pandas/commit/b7c5ab1ce34ffe264204b86cd25090bc42a98cf4) | THEERAJ2006 |
| 2026-12-02 | [BUG: Fix DatetimeIndex.snap() raising error when no argument passed. …](https://github.com/pandas-dev/pandas/commit/cb0339f3643bc6586999c47963bbda655677ef84) | jasonpham2002 |
| 2026-12-02 | [BUG: preserve falsy index names when mapping to tuples (#72523)](https://github.com/pandas-dev/pandas/commit/8386639457abf027b7f2f8ea259811c6ae1f420d) | puzi12138 |
| 2026-12-02 | [TST: add test for DataFrame.agg with a list of UDF and string (#71730)](https://github.com/pandas-dev/pandas/commit/9e4cb3c6793df992beeb427bfb14f6b201ed4d0c) | Shriraj1901 |
| 2026-12-02 | [ENH: future.python_scalars for formatters and float_format in to_stri…](https://github.com/pandas-dev/pandas/commit/198a9a99d53d0e791cee024836ef6400d2978cf6) | rhshadrach |
| 2026-12-02 | [ENH: future.python_scalars for partial-string get_loc slices and Grou…](https://github.com/pandas-dev/pandas/commit/e8bfdf465d2f764ff504cdf61c5ecddf831c9903) | rhshadrach |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
