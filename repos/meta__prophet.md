# meta/prophet

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/meta/prophet)

> Tool for producing high quality forecasts for time series data that has multiple seasonality with linear or non-linear growth.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Time-series forecasting (formerly the fbprophet package) |
| **Added** | 2026-11-11 |

↪️ **Moved** — was `facebook/prophet` · 🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 20.5k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [453](https://github.com/meta/prophet/issues) |
| 💻 **Languages** | Python 67% · R 31% · Stan 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `forecasting` `r` `python` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2016-11-16 |
| 📦 **Latest release** | [v1.6.0](https://github.com/meta/prophet/releases/tag/v1.6.0) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 67.0 MB |
| 🌐 **Website** | https://facebook.github.io/prophet |

## 📦 Recent releases

### [v1.6.0](https://github.com/meta/prophet/releases/tag/v1.6.0) — 1.6.0
<sub>2026-12-05 · yesterday</sub>

> **What's Changed**
> * Adding references to Helter Skelter project by @diegoruotolo in https://github.com/meta/prophet/pull/2750
> * fix: keep the scaling option when copying a model for cross-validation by @kwy404 in https://github.com/meta/prophet/pull/2753
> * fix: do not modify the holidays dataframe passed to Prophet by @Thanatos9404 in https://github.com/meta/prophet/pull/2757
> * Fix Prophet init failure on Windows in UTF-8 mode (#2758) by @hippi345 in https://github.com/meta/prophet/pull/2759
> * refactor: compute component plot data in private helpers by @Thanatos9404 in https://github.com/meta/prophet/pull/2756
> …

### [v1.5.0](https://github.com/meta/prophet/releases/tag/v1.5.0) — 1.5.0
<sub>2026-10-05 · 2mo ago</sub>

> **What's Changed**
> * fix: close cross-validation executor pools by @mameikagou in https://github.com/facebook/prophet/pull/2745
> * fix cross-validation with shared seasonality conditions by @Shubham-Padkonde in https://github.com/facebook/prophet/pull/2748
> * fix: avoid deprecated class-scoped fixture instance method by @RblxDev-ALS in https://github.com/facebook/prophet/pull/2746
> * fix: do not modify the metrics list passed to performance_metrics by @kwy404 in https://github.com/facebook/prophet/pull/2751
> * refactor: separate performance_metrics into metrics module to resolve circular import by @fabiooliveir in https://github.com/facebook/prophet/pull/2747
> …

### [v1.4.0-patched](https://github.com/meta/prophet/releases/tag/v1.4.0-patched) — v1.4.0 patched
<sub>2026-08-15 · 3mo ago</sub>

> Patched wheel build.

### [v1.4.0](https://github.com/meta/prophet/releases/tag/v1.4.0)
<sub>2026-08-01 · 4mo ago</sub>

> **What's Changed**
> * Drop support for Python <3.10 by @jorenham in https://github.com/facebook/prophet/pull/2716
> * full static typing support by @jorenham in https://github.com/facebook/prophet/pull/2720
> * Add optional regressor predictor models and propagate their uncertainty by @tcuongd with @Copilot in https://github.com/facebook/prophet/pull/2703
> **Full Changelog**: https://github.com/facebook/prophet/compare/v1.3.0...v1.4.0

### [v1.3.0](https://github.com/meta/prophet/releases/tag/v1.3.0)
<sub>2026-01-27 · 10mo ago</sub>

> **What's Changed**
> * minor: Support pandas 3.0 and numpy 2.4 by @tcuongd in https://github.com/facebook/prophet/pull/2715
> **Full Changelog**: https://github.com/facebook/prophet/compare/v1.2.2...v1.3.0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [minor: 1.6.0 release (#2805)](https://github.com/meta/prophet/commit/bc14ac2f7a14b70e4f3755b108acb5ccd6b2265e) | tcuongd |
| 2026-12-05 | [fix: cap the auto yearly seasonality order at what the sampling rate …](https://github.com/meta/prophet/commit/91cd07b80b6cd28e5a1a7b2661c5fff16d4d4d1a) | NishchayMahor |
| 2026-12-05 | [Keep per-forecast errors for small negative rolling windows in Python…](https://github.com/meta/prophet/commit/72ff236594248614632e056a1fa7e0bbd0a00f53) | yqia03 |
| 2026-12-05 | [feat: allow changepoint_range to be a (start, end) date tuple (#2778)](https://github.com/meta/prophet/commit/d940e899a130350ce92725ea241aa726c7f11e26) | Skpkush |
| 2026-12-05 | [fix: accept partial and list-valued init dicts in sanitize_custom_ini…](https://github.com/meta/prophet/commit/619ad01c6a3227ed37bc14161d44ad3927ae43f6) | aashish254 |
| 2026-12-05 | [fix: preserve fit_kwargs when copying model for cross-validation (#2764)](https://github.com/meta/prophet/commit/bb83ccebbebd9fc8a6b12b66e59cffb9d6eece96) | Roxen-AS |
| 2026-12-05 | [fix: validate periods is non-negative in make_future_dataframe (#2765)](https://github.com/meta/prophet/commit/ef7fe5c9cab63ad7875b340e14f2fca97a13b6d8) | Roxen-AS |
| 2026-12-05 | [fix: reject a non-positive cross_validation period instead of looping…](https://github.com/meta/prophet/commit/0ab67541d2970e5ad738d18c7956bac0ea4d6a41) | NishchayMahor |
| 2026-12-05 | [fix: support logistic models with minmax scaling in seasonality_plot_…](https://github.com/meta/prophet/commit/6d33733e3c9652abc4d4646df6597b9fd2377816) | Fire162 |
| 2026-12-05 | [fix: make_future_dataframe returns 1970 dates when ds is an integer c…](https://github.com/meta/prophet/commit/700d9eda082a0c3bdb6d5dd2018374ec164804a4) | k0nnect |

[See all commits ↗](https://github.com/meta/prophet/commits)

## ⬇️ Get it

```bash
git clone https://github.com/meta/prophet.git
```
