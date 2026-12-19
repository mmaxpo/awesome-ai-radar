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
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 422.5 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 18d ago</sub>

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
<sub>2026-09-17 · 3mo ago</sub>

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
| 2026-12-18 | [BUG: concat/merge raising on array-like attrs values (GH#45824) (#72138)](https://github.com/pandas-dev/pandas/commit/1a55f968ebbc9edf54235d744c60711c067081b8) | jbrockmendel |
| 2026-12-18 | [BUG: to_sql column types for categorical and extension array columns …](https://github.com/pandas-dev/pandas/commit/67c26e6b91cb99b57b2b64879276bdfedc2c04d8) | jbrockmendel |
| 2026-12-18 | [BUG: Series.str.get_dummies drops the original index with an extensio…](https://github.com/pandas-dev/pandas/commit/4fb4d28caf54e4d99fce0e4bcd6a99e57f373fa3) | rashedrana |
| 2026-12-18 | [BUG: support builtin frozendict in DataFrame construction (#71959)](https://github.com/pandas-dev/pandas/commit/3933a2b4dd6a0644202686984c09ea6afed15eb7) | darshpatel1052 |
| 2026-12-18 | [DEPR: flavor/parser keywords in read_html/read_xml/to_xml in favor of…](https://github.com/pandas-dev/pandas/commit/d3a35f9b0d127a4c0c7e8148fd0430c90f8977a8) | jbrockmendel |
| 2026-12-17 | [BUG: Return NA for masked var/std when ddof >= count (#72265)](https://github.com/pandas-dev/pandas/commit/68d84e66b088b75ed9fa4e15808c7f221a056c5a) | lance-lii |
| 2026-12-17 | [BUG: Series.unstack with a tuple level name returns MultiIndex column…](https://github.com/pandas-dev/pandas/commit/7f86d2ec632d1496f029cc4a263dd73e4012ef7a) | rhshadrach |
| 2026-12-17 | [PERF: Avoid copying data in group order in GroupBy.quantile (#72293)](https://github.com/pandas-dev/pandas/commit/aa972ca710203e56025ae767206fee413201dbbb) | rhshadrach |
| 2026-12-17 | [DEPR: positional option arguments in Series/DataFrame/Index methods (…](https://github.com/pandas-dev/pandas/commit/e35d5b51e0840656d780ccf0b679d3ba2bb7abeb) | jbrockmendel |
| 2026-12-17 | [REGR: Series.map with a defaultdict not matching pd.NA to a np.nan ke…](https://github.com/pandas-dev/pandas/commit/e402d9fef24b397cdbbb38466b60b274b74c9e7f) | trifangrobert |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
