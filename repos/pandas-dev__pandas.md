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
| 🍴 **Forks** | 20.7k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — 2026-11-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 417.5 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 26d ago</sub>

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

### [v3.0.5](https://github.com/pandas-dev/pandas/releases/tag/v3.0.5) — pandas 3.0.5
<sub>2026-07-22 · 4mo ago</sub>

> We are pleased to announce the release of pandas 3.0.5.
> This is a patch release in the 3.0.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.0.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.0.5.html) for a list of all the changes.
> Pandas 3.0 supports Python 3.11 and higher.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.0.*
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [TST: Make `test_downsample_across_dst` independent of local time zone…](https://github.com/pandas-dev/pandas/commit/997b32a53e9f192bb6d371d156e233d16d177a11) | agriyakhetarpal |
| 2026-11-30 | [DOC/CHORE: render figures as SVGs rather than PNGs (#72421)](https://github.com/pandas-dev/pandas/commit/9b6a026a04748ca6f805081b21bd503f51e840b0) | afeld |
| 2026-11-30 | [DOC: cleanup 3.1.2 whatsnew (#72439)](https://github.com/pandas-dev/pandas/commit/6b4b779edfce4d500969843a02502f45f0366e44) | jorisvandenbossche |
| 2026-11-30 | [DOC: link delegated accessor properties to their source (GH#53667) (#…](https://github.com/pandas-dev/pandas/commit/32ab7555c03a39e66547ca9f9a3d42f7664a096f) | jbrockmendel |
| 2026-11-30 | [TST: avoid deprecated array keys to set_index in plotting tests (#72432)](https://github.com/pandas-dev/pandas/commit/ee2e18b6cbb880fb690534e5f5009788d46a60eb) | jbrockmendel |
| 2026-11-30 | [BUG: assert_series_equal check_exact treats NaN and None as equal in …](https://github.com/pandas-dev/pandas/commit/b2372844b83449d0223db9437efc8f8affecb645) | jbrockmendel |
| 2026-11-30 | [ENH: add dtype argument to read_html (GH#39804) (#71102)](https://github.com/pandas-dev/pandas/commit/a0eb2bb5beb86e3dbfe88c58dd812e3bc618e8cf) | jbrockmendel |
| 2026-11-30 | [BUG: DataFrame.loc row expansion converting NaN to NaT (GH#12499) (#7…](https://github.com/pandas-dev/pandas/commit/1fcc6c442baab1d978365258ab40ba2274faba56) | jbrockmendel |
| 2026-11-30 | [BUG: string float_format in to_string for EA and object floats (GH#53…](https://github.com/pandas-dev/pandas/commit/ed8a39496c072828a2dc1f223acb60f67ab81aab) | jbrockmendel |
| 2026-11-30 | [BUG: clarify that agents can perform read-only actions against pull r…](https://github.com/pandas-dev/pandas/commit/b2212bfc928bd59193fd9d5e1e6d47e998732d30) | afeld |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
