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
| ⭐ **Stars** | 50.9k |
| 🍴 **Forks** | 20.9k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 423.2 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 25d ago</sub>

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
<sub>2026-10-22 · 2mo ago</sub>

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
| 2026-12-25 | [BUG: DataFrame(dict) not copying object str arrays inferred as python…](https://github.com/pandas-dev/pandas/commit/f6b3856d5baf960c829c804278301d07d730e34d) | jbrockmendel |
| 2026-12-25 | [DEPR: positional option arguments in read_sql, read_sql_query, read_s…](https://github.com/pandas-dev/pandas/commit/519bb2edaac1f3c5648ff6c231cb6679f5aa77f5) | jbrockmendel |
| 2026-12-25 | [BUG: raise on out-of-range level in DataFrame.unstack (#73218)](https://github.com/pandas-dev/pandas/commit/4c44177ea3590f33c0f786abd6e9bd43ca506019) | jafersathikb48 |
| 2026-12-25 | [PERF: improve StringArray.isna for common case of mostly strings (#73…](https://github.com/pandas-dev/pandas/commit/20a995914fcdc40759d8acf7c69ef30171283007) | jorisvandenbossche |
| 2026-12-25 | [DOC: add requirements for listing a project on the ecosystem page (#7…](https://github.com/pandas-dev/pandas/commit/323d0ddb9904a436b50b0b6ba4603d7845109cd6) | rhshadrach |
| 2026-12-24 | [BUG: arrow-backed Series.dt exposing datetime attributes on durations…](https://github.com/pandas-dev/pandas/commit/cf335f519551a2c0aaa6b05d0ff032b955b0d57c) | jbrockmendel |
| 2026-12-24 | [BUG: Index.sort_values ignoring a list passed as ascending (#73022)](https://github.com/pandas-dev/pandas/commit/7634578d73b02ac220c17062d241825f558c7dad) | jbrockmendel |
| 2026-12-24 | [BUG: DataFrame.shift and Series.shift with multiple periods return em…](https://github.com/pandas-dev/pandas/commit/0eeb0be1c205ee18e87ba2a2a668fc74bbdd838a) | rashedrana |
| 2026-12-24 | [PERF: Don't use bottleneck in certain ops where its slower (#70950)](https://github.com/pandas-dev/pandas/commit/71902be5336ded1cd7015125f47434cd8a1affce) | rhshadrach |
| 2026-12-23 | [DEPR: setting a 2-D value into a single row (GH#70257) (#71787)](https://github.com/pandas-dev/pandas/commit/7d97a8fb0944640257f9ebc54666623186390387) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
