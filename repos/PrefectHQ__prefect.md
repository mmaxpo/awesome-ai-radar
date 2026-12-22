# PrefectHQ/prefect

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/PrefectHQ/prefect)

> Prefect is a workflow orchestration framework for building resilient data pipelines in Python.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Python workflow orchestration with scheduling and retries |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 24.4k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [857](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.8.9](https://github.com/PrefectHQ/prefect/releases/tag/3.8.9) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 255.0 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.9.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev6) — 3.9.9.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-22 · today</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test-projects copytree race by ignoring __pycache__ by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24529
> * Fix `hosted_api_server` startup hang and `open_process` cleanup on exception by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24493
> * Fix flaky cache expiration tests in `tests/test_task_engine.py` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24531
> **Uncategorized**
> …

### [3.9.9.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev5) — 3.9.9.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-19 · 3d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Update prefect-aws integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24476
> * Reuse computed defaults and decorator context during flow loading by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24492
> * Keep local directory copies consistent with selected paths by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24496
> * Check profile and manifest file types in prefect-dbt by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24495
> …

### [3.9.9.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev4) — 3.9.9.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-18 · 4d ago</sub>

> **What's Changed**
> **Uncategorized**
> * docs: Add release notes for `prefect-aws==0.8.3` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24420
> * Update prefect-dbt integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24474
> * Update prefect-azure integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24475
> * Update seroval to 1.9.4 in ui-v2 by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24478
> …

### [3.8.9](https://github.com/PrefectHQ/prefect/releases/tag/3.8.9) — 3.8.9 - Security update
<sub>2026-12-17 · 4d ago</sub>

> This patch removes `orjson` from `prefect` and `prefect-client` following the [security disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/).
> It backports [#24318](https://github.com/PrefectHQ/prefect/pull/24318) to the 3.8 series.
> Use the standard `json` backend for new JSON results. Prefect can still read existing results stored with `jsonlib="orjson"` and no custom decoder.
> If your code imports `orjson` directly, migrate those calls as well. Rebuild your environment and check whether another dependency still installs it.
> Both packages continue to support Python 3.10. The optional `prefect[redis]` integration requires Python 3.11 or later and `prefect-redis>=0.5.0`. On Python 3.10 the extra does not install the integration.
> **[Full changelog](https://github.com/PrefectHQ/prefect/compare/3.8.8...3.8.9)**

### [3.9.9.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev3) — 3.9.9.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-17 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Update prefect-docker integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24381
> * docs: link Airflow Unfactor and make the migration example runnable by @zzstoatzz in https://github.com/PrefectHQ/prefect/pull/24444
> * Explain scheduled-run lookahead in the Upcoming tab by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24457
> * docs: Add release notes for `prefect-dbt==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24423
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [ci(benches): consolidate Python benchmarks under CodSpeed (#24376)](https://github.com/PrefectHQ/prefect/commit/6c70276fc400a231e09a8a541595532a555df8c6) | devin-ai-integration[bot] |
| 2026-12-22 | [Add visibility into slow deployment pull steps (#24456)](https://github.com/PrefectHQ/prefect/commit/b15deb9d59dd4098f743ed808c6c4c82280212be) | devin-ai-integration[bot] |
| 2026-12-22 | [docs: Explain how to retry intermittent failures (#24324)](https://github.com/PrefectHQ/prefect/commit/3fa526f3e67d7c8be273ca211a5e95ec5d54fd01) | RealChrisSean |
| 2026-12-22 | [docs(dask): explain task log filters on workers (#24350)](https://github.com/PrefectHQ/prefect/commit/d59858854b520faa034c2788dd0f3f61aa52297b) | maherp24 |
| 2026-12-21 | [docs: refresh Prefect Docs social cards with Mintlify thumbnails (#24…](https://github.com/PrefectHQ/prefect/commit/5af69a885596283729ffdcd428a611194e82a61c) | devin-ai-integration[bot] |
| 2026-12-21 | [End the OpenTelemetry span of a sync task run that times out (#24384)](https://github.com/PrefectHQ/prefect/commit/4377e13e80d056246013a9142bf8022f5d0421ea) | Jelly-RayTian |
| 2026-12-21 | [fix(deploy): keep job variables from prefect.yaml with -jv (#24388)](https://github.com/PrefectHQ/prefect/commit/8b66f1dbacf83d4d5fd7c2bbafa59879e33e9344) | RezaRahemtola |
| 2026-12-21 | [Return 422 instead of 500 when scheduling dates overflow (#24393)](https://github.com/PrefectHQ/prefect/commit/dcf6af2547a4d075c3dd0052f43410f5addd0264) | Rishabh00b |
| 2026-12-21 | [Fix flaky cache expiration tests in `tests/test_task_engine.py` (#24531)](https://github.com/PrefectHQ/prefect/commit/cd94ee00d38ee2b03e1b6e2db136fe9bd2a32d96) | devin-ai-integration[bot] |
| 2026-12-21 | [Add SNS notification block to prefect-aws (#24458)](https://github.com/PrefectHQ/prefect/commit/b6c3bd65d1c720e5013ef46e19d69548abe9731d) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
