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
| 🍴 **Forks** | 2.7k |
| 🐞 **Open issues + PRs** | [802](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 79% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.7.dev7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev7) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 253.1 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.7.dev7](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev7) — 3.9.7.dev7: Nightly Development Release _(pre-release)_
<sub>2026-12-09 · today</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky circular schema ref tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24270
> **Uncategorized**
> * ui-v2: advance relative Event Feed date ranges while polling by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24264
> * fix(client): avoid sleeping after final failed retry by @Sudharsan-T in https://github.com/PrefectHQ/prefect/pull/24259
> …

### [3.9.7.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev6) — 3.9.7.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test_increment_active_slots_denied_slots_decay_over_time by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/23926
> * Clear RouteErrorState retry reset timeout on unmount by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24253
> **Uncategorized**
> * Bump filelock from 4.2.4 to 4.3.0 by @dependabot[bot] in https://github.com/PrefectHQ/prefect/pull/24236
> …

### [3.9.7.dev5](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev5) — 3.9.7.dev5: Nightly Development Release _(pre-release)_
<sub>2026-12-05 · 4d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky control channel E2E tests when negotiation exceeds 1s under CI load by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24150
> **Uncategorized**
> * test(prefect-gcp): avoid log worker noise in warning assertions by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24200
> * docs: document delete_stale_files option for S3 and GCS push steps by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24166
> …

### [3.9.7.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev4) — 3.9.7.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-04 · 5d ago</sub>

> **What's Changed**
> **Documentation 📓**
> * docs: Add release notes for `prefect-aws==0.8.2` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24198
> * docs: Add release notes for `prefect-gcp==0.7.1` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24199
> **Uncategorized**
> * Mask the Docket Redis URL in settings output by @snikch in https://github.com/PrefectHQ/prefect/pull/24164
> …

### [3.9.7.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.7.dev3) — 3.9.7.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-03 · 6d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Add opt-in Rich tracebacks to `PrefectConsoleHandler` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24177
> * docs: Add release notes for `prefect-snowflake==0.29.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24179
> * docs: Add release notes for `prefect-redis==0.4.0` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24178
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.7.dev2...3.9.7.dev3

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Preserve deployment `paused` state when redeploying without `paused` …](https://github.com/PrefectHQ/prefect/commit/bd1830d022f322409707bea1759f5cd4750fa3b6) | devin-ai-integration[bot] |
| 2026-12-09 | [Keep open automation buckets when a lagging triggers service restarts…](https://github.com/PrefectHQ/prefect/commit/32f47c55453b1d07f2462e1da8b01ddf07f631ba) | devin-ai-integration[bot] |
| 2026-12-09 | [Make flow run creation idempotent across client retries (#24210)](https://github.com/PrefectHQ/prefect/commit/cc7bf580ae5aea5020af9f1b08831ddaed1f46b7) | ningsiyuan1024 |
| 2026-12-09 | [Validate work queue names on rename (#24291)](https://github.com/PrefectHQ/prefect/commit/bdd573b9ff6bcd0bae9416acc21195e2b2ea169a) | Krish231204 |
| 2026-12-09 | [Include branch name in git clone failure message (#24292)](https://github.com/PrefectHQ/prefect/commit/f3a631de8526ec9904bdb1fe15a6a2c7a27c1ebf) | vyagubov |
| 2026-12-09 | [docs: full module titles and descriptions in API reference (#24216)](https://github.com/PrefectHQ/prefect/commit/6d92a791f08e108c617fee840d2a31166f43f18f) | zzstoatzz |
| 2026-12-09 | [Raise httpcore.ConnectTimeout instead of AssertionError when SSRF-pro…](https://github.com/PrefectHQ/prefect/commit/490a189ce11c7b7105d5fbba284c3f934888d216) | xgbtxy |
| 2026-12-09 | [Add a CI check for docs links that only work through a redirect (#24280)](https://github.com/PrefectHQ/prefect/commit/58e0a85adeb9b35ed93bfe70de9be086d2d19adf) | madureira-gabriel |
| 2026-12-09 | [docs: preserve intentionally paused schedules during maintenance (#24…](https://github.com/PrefectHQ/prefect/commit/0680040380c895b89c18a071da13c6fbe1d7ec26) | aahanaahir22 |
| 2026-12-09 | [Do not log ERROR in run_flow on post-completion TerminationSignal (#2…](https://github.com/PrefectHQ/prefect/commit/5f22f4a3a68634b1bace5f84a29d091ef487672b) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
