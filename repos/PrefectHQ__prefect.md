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
| 🐞 **Open issues + PRs** | [887](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.8) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 254.0 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.9.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev3) — 3.9.9.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-17 · today</sub>

> **What's Changed**
> **Uncategorized**
> * Update prefect-docker integration pin by @prefect-ci-bot-public[bot] in https://github.com/PrefectHQ/prefect/pull/24381
> * docs: link Airflow Unfactor and make the migration example runnable by @zzstoatzz in https://github.com/PrefectHQ/prefect/pull/24444
> * Explain scheduled-run lookahead in the Upcoming tab by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24457
> * docs: Add release notes for `prefect-dbt==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24423
> …

### [3.9.9.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev2) — 3.9.9.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-13 · 4d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Require prefect-bitbucket 0.4.0 for the bitbucket extra by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24389
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.9.dev1...3.9.9.dev2

### [3.9.9.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev1) — 3.9.9.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-12 · 5d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * fix(docker): add "504 Gateway Timeout" to transient build error patterns by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24370
> **Uncategorized**
> * Update axios and tinyexec in ui/ and ui-v2/ npm lockfiles by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24334
> * Deprecate `return_state` on `Task.submit` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24328
> …

### [3.9.8](https://github.com/PrefectHQ/prefect/releases/tag/3.9.8) — 3.9.8 - Just JSON
<sub>2026-12-10 · 6d ago</sub>

> **Integrations & Dependencies 🤝**
> * Remove `orjson` from `prefect` and `prefect-client`; upgrade notes: use the standard `json` serializer backend for new writes instead of `jsonlib="orjson"` (existing hook-free `orjson` results remain readable), add `orjson` explicitly if your code imports it, and note that `prefect[redis]` requires `prefect-redis>=0.5.0` — by [@desertaxle](https://github.com/desertaxle) in [#24318](https://github.com/PrefectHQ/prefect/pull/24318)
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7...3.9.8

### [3.9.7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7) — 3.9.7 - Now with improved digestion
<sub>2026-12-10 · 6d ago</sub>

> **3.9.7 - Now with improved digestion**
> *Released on December 10, 2026*
> **Enhancements ➕➕**
> * Parse JSON values in `prefect deploy --job-variable key=value`; valid JSON values are now decoded, so pass quotes within quotes (e.g. `key=\"value\"`) for literal strings — by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24152](https://github.com/PrefectHQ/prefect/pull/24152)
> * Mask the Docket Redis URL in settings output; `server.docket.url` is now a `SecretStr`, so Python callers reading `settings.server.docket.url` should call `.get_secret_value()` and CLI users can pass `--show-secrets` to `prefect config view` — by [@snikch](https://github.com/snikch) in [#24164](https://github.com/PrefectHQ/prefect/pull/24164)
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by [@devin-ai-integration](https://github.com/apps/devin-ai-integration) in [#24177](https://github.com/PrefectHQ/prefect/pull/24177)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [docs: link deployment job variables to the base job template guide (#…](https://github.com/PrefectHQ/prefect/commit/bf9ff2ef556da184735fd5b3b0a2dfff1dad1caa) | himanshuchawla0807-gif |
| 2026-12-16 | [docs: clarify runtime attribute defaults outside a run (#24462)](https://github.com/PrefectHQ/prefect/commit/d09e2d99e41f29086892265622de177edbe42dc1) | himanshuchawla0807-gif |
| 2026-12-16 | [docs: Add release notes for `prefect-dask==0.4.0` (#24422)](https://github.com/PrefectHQ/prefect/commit/3d79d41de8d1f9773001fcb88a679ed062b987e6) | devin-ai-integration[bot] |
| 2026-12-16 | [docs: Add release notes for `prefect-azure==0.5.1` (#24421)](https://github.com/PrefectHQ/prefect/commit/8600fa51e451dc2302ecf77290c3a982f7358c06) | devin-ai-integration[bot] |
| 2026-12-16 | [docs: Add release notes for `prefect-dbt==0.8.2` (#24423)](https://github.com/PrefectHQ/prefect/commit/7a64f9e5049352de4efa5baf9bd0c6fac30ab7c5) | devin-ai-integration[bot] |
| 2026-12-16 | [Explain scheduled-run lookahead in the Upcoming tab (#24457)](https://github.com/PrefectHQ/prefect/commit/1b7eec41af89908829ea983508ba55bd3479e20f) | devin-ai-integration[bot] |
| 2026-12-15 | [docs: link Airflow Unfactor and make the migration example runnable (…](https://github.com/PrefectHQ/prefect/commit/9b541bce1baf48c1cfb4807a258a740aa813fc12) | zzstoatzz |
| 2026-12-14 | [Update prefect-docker integration pin (#24381)](https://github.com/PrefectHQ/prefect/commit/5030ad1878b8007302748cf82ce11764d91a42ee) | prefect-ci-bot-public[bot] |
| 2026-12-12 | [Require prefect-bitbucket 0.4.0 for the bitbucket extra (#24389)](https://github.com/PrefectHQ/prefect/commit/d405dd930d6754b3983cc2fdbfd779b2dc6e736b) | devin-ai-integration[bot] |
| 2026-12-11 | [docs: Add release notes for `prefect-kubernetes==0.8.4` (#24349)](https://github.com/PrefectHQ/prefect/commit/d205e38bcb0603b0e3e78f6da060bacfd5d2aace) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
