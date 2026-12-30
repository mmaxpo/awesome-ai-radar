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
| 🐞 **Open issues + PRs** | [877](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 80% · TypeScript 19% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 256.1 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.10.dev4](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev4) — 3.9.10.dev4: Nightly Development Release _(pre-release)_
<sub>2026-12-30 · today</sub>

> **What's Changed**
> **Enhancements ➕➕**
> * Warn when blocks receive unexpected fields by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/22772
> **Development & Tidiness 🧹**
> * Fix flaky `test_concurrency_context_releases_slots_async` and `wait_for_server` tests by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24692
> * Fix flaky `test_initial_connection_backoff_timing` by scoping `asyncio.sleep` patch by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24696
> …

### [3.9.10.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev3) — 3.9.10.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-29 · yesterday</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Fix default_factory handling for task and flow parameter defaults by @kingsley-123 in https://github.com/PrefectHQ/prefect/pull/23811
> **Uncategorized**
> * Render a UI URL for `DeploymentResponse` in automation templates by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24558
> * Match multi-word state names in `prefect task-run ls --state` by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24560
> …

### [3.9.10.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev2) — 3.9.10.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-24 · 6d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Validate source and work_pool_id on client WorkPoolAction by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24572
> * Default omitted `collision_strategy` to `ENQUEUE` in `prefect deploy` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24569
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.10.dev1...3.9.10.dev2

### [3.9.10.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev1) — 3.9.10.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-23 · 7d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Sign all published Prefect container images by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24573
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.9...3.9.10.dev1

### [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 3.9.9 - Put the rest on my Tab
<sub>2026-12-22 · 7d ago</sub>

> **New Features 🎉**
> * Add a command to install shell completion for the Prefect CLI by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24463](https://github.com/PrefectHQ/prefect/pull/24463)
> **Enhancements ➕➕**
> * Explain the scheduled-run lookahead in the Upcoming tab by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24457](https://github.com/PrefectHQ/prefect/pull/24457)
> * Warn when deployment pull steps run for more than one minute without canceling them; narrow the storage path when pulls are slow by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24456](https://github.com/PrefectHQ/prefect/pull/24456)
> * Show all logs from `prefect task-run logs` by default; use `--num-logs` to limit output by [@parabol123654](https://github.com/parabol123654) in [#24406](https://github.com/PrefectHQ/prefect/pull/24406)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [docs: Add release notes for `prefect-shell==0.4.1` (#24611)](https://github.com/PrefectHQ/prefect/commit/ddcf5b0d349253c71549535f418bb1190720c27b) | devin-ai-integration[bot] |
| 2026-12-29 | [docs: Add release notes for `prefect-aws==0.8.5` (#24697)](https://github.com/PrefectHQ/prefect/commit/03072d064f9353aef4b043065b91e46e454001e9) | devin-ai-integration[bot] |
| 2026-12-29 | [Fix `wait(futures, timeout=0)` classification and completion draining…](https://github.com/PrefectHQ/prefect/commit/9d1e55d123887d8cb7a1facc2c2641d081730d95) | devin-ai-integration[bot] |
| 2026-12-29 | [Fix flaky `test_full_handshake_after_connection` by awaiting connecti…](https://github.com/PrefectHQ/prefect/commit/ba0a56b19a8e15dc37732c194cb8ffec306c10ea) | devin-ai-integration[bot] |
| 2026-12-29 | [Skip database-free server tests in SQLite CI (#24731)](https://github.com/PrefectHQ/prefect/commit/6bd5cb3a9e635a1d901ead98cb77dc3e5da4cb51) | devin-ai-integration[bot] |
| 2026-12-29 | [Keep dots in the default `GitRepository` directory name (#24725)](https://github.com/PrefectHQ/prefect/commit/ceae7a9edb88ae07fdbfac6bd158d9e12663b1a5) | kamalbuilds |
| 2026-12-29 | [Keep IPv6 brackets in `strip_auth_from_url` (#24724)](https://github.com/PrefectHQ/prefect/commit/6f33a3ac58dfca393f4b2b732620513674a15b3c) | kamalbuilds |
| 2026-12-29 | [Let `Task.with_options` replace an inherited `cache_key_fn` or `cache…](https://github.com/PrefectHQ/prefect/commit/a42924d3adb8fa48c8b5d64cc12e2fb0629b8c13) | kunalgoesbyken |
| 2026-12-29 | [fix(schema): merge duplicate error nodes and preserve required proper…](https://github.com/PrefectHQ/prefect/commit/c4fdee2b1da1e5831ef4747f3f42fad77113183c) | Jake-Jiahao-Pan |
| 2026-12-29 | [fix(timeout): only convert CancelledError when the scope itself timed…](https://github.com/PrefectHQ/prefect/commit/4f1710e8fe582a4b0e9b2bfeac792b582c3b6e12) | Pooria82 |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
