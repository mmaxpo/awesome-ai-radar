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
| 🐞 **Open issues + PRs** | [905](https://github.com/PrefectHQ/prefect/issues) |
| 💻 **Languages** | Python 80% · TypeScript 20% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `python` `workflow` `data-engineering` `data-science` `workflow-engine` `prefect` `infrastructure` `ml-ops` `data-ops` `automation` `orchestration` `data` `observability` `pipeline` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2018-06-29 |
| 📦 **Latest release** | [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 255.3 MB |
| 🌐 **Website** | https://prefect.io |

## 📦 Recent releases

### [3.9.10.dev3](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev3) — 3.9.10.dev3: Nightly Development Release _(pre-release)_
<sub>2026-12-29 · today</sub>

> **What's Changed**
> **Bug Fixes 🐞**
> * Fix default_factory handling for task and flow parameter defaults by @kingsley-123 in https://github.com/PrefectHQ/prefect/pull/23811
> **Uncategorized**
> * Render a UI URL for `DeploymentResponse` in automation templates by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24558
> * Match multi-word state names in `prefect task-run ls --state` by @parabol123654 in https://github.com/PrefectHQ/prefect/pull/24560
> …

### [3.9.10.dev2](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev2) — 3.9.10.dev2: Nightly Development Release _(pre-release)_
<sub>2026-12-24 · 5d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Validate source and work_pool_id on client WorkPoolAction by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24572
> * Default omitted `collision_strategy` to `ENQUEUE` in `prefect deploy` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24569
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.10.dev1...3.9.10.dev2

### [3.9.10.dev1](https://github.com/PrefectHQ/prefect/releases/tag/3.9.10.dev1) — 3.9.10.dev1: Nightly Development Release _(pre-release)_
<sub>2026-12-23 · 6d ago</sub>

> **What's Changed**
> **Uncategorized**
> * Sign all published Prefect container images by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24573
> **Full Changelog**: https://github.com/PrefectHQ/prefect/compare/3.9.9...3.9.10.dev1

### [3.9.9](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9) — 3.9.9 - Put the rest on my Tab
<sub>2026-12-22 · 6d ago</sub>

> **New Features 🎉**
> * Add a command to install shell completion for the Prefect CLI by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24463](https://github.com/PrefectHQ/prefect/pull/24463)
> **Enhancements ➕➕**
> * Explain the scheduled-run lookahead in the Upcoming tab by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24457](https://github.com/PrefectHQ/prefect/pull/24457)
> * Warn when deployment pull steps run for more than one minute without canceling them; narrow the storage path when pulls are slow by [@devin-ai-integration](https://github.com/apps/devin-ai-integration)[bot] in [#24456](https://github.com/PrefectHQ/prefect/pull/24456)
> * Show all logs from `prefect task-run logs` by default; use `--num-logs` to limit output by [@parabol123654](https://github.com/parabol123654) in [#24406](https://github.com/PrefectHQ/prefect/pull/24406)
> …

### [3.9.9.dev6](https://github.com/PrefectHQ/prefect/releases/tag/3.9.9.dev6) — 3.9.9.dev6: Nightly Development Release _(pre-release)_
<sub>2026-12-22 · 7d ago</sub>

> **What's Changed**
> **Development & Tidiness 🧹**
> * Fix flaky test-projects copytree race by ignoring __pycache__ by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24529
> * Fix `hosted_api_server` startup hang and `open_process` cleanup on exception by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24493
> * Fix flaky cache expiration tests in `tests/test_task_engine.py` by @devin-ai-integration[bot] in https://github.com/PrefectHQ/prefect/pull/24531
> **Uncategorized**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Trim redundant SDK tests and run the SMB and pickle checks (#24699)](https://github.com/PrefectHQ/prefect/commit/8bf3b6013874753e0f6ec2883747a64369e9259b) | devin-ai-integration[bot] |
| 2026-12-29 | [Fix slot release when global concurrency limit is lowered to 0 (#24622)](https://github.com/PrefectHQ/prefect/commit/c104ba580cb68d562c5e0fa19ec7ffd8bc1d21ea) | devin-ai-integration[bot] |
| 2026-12-29 | [chore(deps): Update npm dependencies (#24687)](https://github.com/PrefectHQ/prefect/commit/92e51b6b5f12021a86010db5ca57f9a4e5457702) | prefect-renovate[bot] |
| 2026-12-29 | [chore(deps): Update github actions (#24686)](https://github.com/PrefectHQ/prefect/commit/de0d3619309b6e78791bc965cf26ccf361bf8ec7) | prefect-renovate[bot] |
| 2026-12-29 | [Accept datetimes without a timezone in the graph and schedule endpoin…](https://github.com/PrefectHQ/prefect/commit/ff4adc278f1e155ccef96bb4259e43377bcd1e09) | Krish231204 |
| 2026-12-29 | [Sync UI v2 OpenAPI types for memo_store_path (#24668)](https://github.com/PrefectHQ/prefect/commit/a5a9036f5ba4287acae04e69f3a6934708762cfe) | g-ringeisen |
| 2026-12-29 | [docs: make the ECS secret policy and work pool environment valid JSON…](https://github.com/PrefectHQ/prefect/commit/d0cde68e03cfe75f6cb5ab4f49493b49523a29bf) | luxiaoyu070 |
| 2026-12-29 | [docs: improve integration logo contrast in dark mode (#24635)](https://github.com/PrefectHQ/prefect/commit/bdea4a6727b35dc4281e75270896496fd7209006) | aahanaahir22 |
| 2026-12-28 | [Make the sender and GreeterInput snippets self-contained (#24614)](https://github.com/PrefectHQ/prefect/commit/9b20750f2a9f4ef4d509a9a940c03bd68de22af8) | Lushiyao5 |
| 2026-12-28 | [Import flow in the remote daemonization example (#24613)](https://github.com/PrefectHQ/prefect/commit/5752307edf65c06d0d88ca70575eab81f56d3655) | Lushiyao5 |

[See all commits ↗](https://github.com/PrefectHQ/prefect/commits)

## ⬇️ Get it

```bash
git clone https://github.com/PrefectHQ/prefect.git
```
