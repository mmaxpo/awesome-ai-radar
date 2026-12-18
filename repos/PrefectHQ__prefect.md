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
| ⭐ **Stars** | 24.3k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [891](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.8.9](https://github.com/PrefectHQ/prefect/releases/tag/3.8.9) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 254.0 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.9.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev4) — 3.9.9.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-18 · today</sub>

> **What's Changed**
> **Uncategorized**
> * docs: Add release notes for `prefect-aws==0.8.3` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24420
> * Update prefect-dbt integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24474
> * Update prefect-azure integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24475
> * Update seroval to 1.9.4 in ui-v2 by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24478
> …

### [3.8.9](https://github.com/PrefectHQ/prefect/releases/tag/3.8.9) — 3.8.9 - Security update
<sub>2026-12-17 · today</sub>

> This patch removes `orjson` from `prefect` and `prefect-client` following the [security disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/).
> It backports [#24318](https://github.com/PrefectHQ/prefect/pull/24318) to the 3.8 series.
> Use the standard `json` backend for new JSON results. Prefect can still read existing results stored with `jsonlib="orjson"` and no custom decoder.
> If your code imports `orjson` directly, migrate those calls as well. Rebuild your environment and check whether another dependency still installs it.
> Both packages continue to support Python 3.10. The optional `prefect[redis]` integration requires Python 3.11 or later and `prefect-redis>=0.5.0`. On Python 3.10 the extra does not install the integration.
> **[Full changelog](https://github.com/PrefectHQ/prefect/compare/3.8.8...3.8.9)**

### [3.9.9.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev3) — 3.9.9.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-17 · yesterday</sub>

> **What's Changed**
> **Uncategorized**
> * Update prefect-docker integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24381
> * docs: link Airflow Unfactor and make the migration example runnable by @zzstoatzz in https://github.com/PrefectHQ/prefect/pull/24444
> * Explain scheduled-run lookahead in the Upcoming tab by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24457
> * docs: Add release notes for `prefect-dbt==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24423
> …

### [3.9.9.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev2) — 3.9.9.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-13 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Require prefect-bitbucket 0.4.0 for the bitbucket extra by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24389
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.9.dev1...3.9.9.dev2

### [3.9.9.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev1) — 3.9.9.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-12 · 6d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * fix(docker): add "504 Gateway Timeout" to transient build error patterns by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24370
> **Uncategorized**
> * Update axios and tinyexec in ui/ and ui-v2/ npm lockfiles by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24334
> * Deprecate `return_state` on `Task.submit` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24328
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [ci: gate downstream Docker and Helm jobs on GitHub Latest (#24485)](https://github.com/PrefectHQ/prefect/commit/e70f2bdb0582e263b51a18cf38f2d11def74e329) | devin-ai-integration[bot] |
| 2026-12-17 | [build: pin Node.js to 26.15.1 for CVE-2026-143945 (#24483)](https://github.com/PrefectHQ/prefect/commit/712c65e34e683d06abf56bc992031290140ea71f) | devin-ai-integration[bot] |
| 2026-12-17 | [Update markdown-it-py to 4.1.0 for docs tests (#24479)](https://github.com/PrefectHQ/prefect/commit/5ac1db1e4201b5e4f3b7d728412d001220435448) | devin-ai-integration[bot] |
| 2026-12-17 | [Use the filesystem path protocol for local file inputs (#24481)](https://github.com/PrefectHQ/prefect/commit/51b4a0473a4e3ce642388856ad9421a37b519de4) | devin-ai-integration[bot] |
| 2026-12-17 | [Parse templated command options as booleans in run_shell_script (#24480)](https://github.com/PrefectHQ/prefect/commit/8402ce5e35034060cc8ea736aa7b43dae8dd629a) | devin-ai-integration[bot] |
| 2026-12-17 | [Update urllib3 to 2.8.1 (#24477)](https://github.com/PrefectHQ/prefect/commit/28b30f5bf969b07a1b34ff376e4e510435857adf) | devin-ai-integration[bot] |
| 2026-12-17 | [Update seroval to 1.9.4 in ui-v2 (#24478)](https://github.com/PrefectHQ/prefect/commit/0cfa9a992e55e615831ff53a12daaf50a33a53d5) | devin-ai-integration[bot] |
| 2026-12-17 | [Update prefect-azure integration pin (#24475)](https://github.com/PrefectHQ/prefect/commit/dd53ce0f10d7a3d4918c294c5c8eb09d4c166ede) | prefect-ci-bot-public[bot] |
| 2026-12-17 | [Update prefect-dbt integration pin (#24474)](https://github.com/PrefectHQ/prefect/commit/7f085e9c172e62d20aaa8d6cd798376c43984b51) | prefect-ci-bot-public[bot] |
| 2026-12-17 | [docs: Add release notes for `prefect-aws==0.8.3` (#24420)](https://github.com/PrefectHQ/prefect/commit/077fadb6b84a8aafaa5f910140765c863b98935e) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
