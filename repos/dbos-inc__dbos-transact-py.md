# dbos-inc/dbos-transact-py

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/dbos-inc/dbos-transact-py)

> Database-Backed Durable Python Workflows

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Durable Python workflows backed by Postgres |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 1.8k |
| 🍴 **Forks** | 155 |
| 🐞 **Open issues + PRs** | [29](https://github.com/dbos-inc/dbos-transact-py/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `dbos` `postgresql` `microservice-orchestration` `orchestration` `workflow-engine` `durable-execution` `microservices-orchestration` `agentic-workflow` `cronjob-scheduler` `workflows` `sqlite` |
| 🕒 **Last activity** | 2026-12-21 (yesterday) |
| 📅 **Created** | 2024-07-19 |
| 📦 **Latest release** | [3.9.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.9.0) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4.5 MB |
| 🌐 **Website** | https://docs.dbos.dev |

## 📦 Recent releases

### [3.9.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.9.0)
<sub>2026-12-18 · 4d ago</sub>

> **What's Changed**
> * Add the missing CODE_OF_CONDUCT.md that CONTRIBUTING.md links to by @sashaosman in https://github.com/dbos-inc/dbos-transact-py/pull/1013
> * Fix DBOS stream EOF when starting past the close offset by @nickhuuu in https://github.com/dbos-inc/dbos-transact-py/pull/1012
> * Optimize Status Updates by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/1019
> * Recover Database Failures During Dequeue by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/1017
> * Retry host name lookup failures when connecting by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/1022
> …

### [3.8.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.8.0)
<sub>2026-12-15 · 7d ago</sub>

> **What's Changed**
> * Pin the partitioned dequeue's PENDING check to index probes by @buftio in https://github.com/dbos-inc/dbos-transact-py/pull/976
> * Skip the wait setup for zero-timeout recv and get_event by @buftio in https://github.com/dbos-inc/dbos-transact-py/pull/977
> * Stop the auto-upgrade loop before the workflow drain by @maxdml in https://github.com/dbos-inc/dbos-transact-py/pull/979
> * stop auto-upgrader after the drain but before releasing the backgroun… by @maxdml in https://github.com/dbos-inc/dbos-transact-py/pull/982
> * Conductor client by @maxdml in https://github.com/dbos-inc/dbos-transact-py/pull/972
> …

### [3.7.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.7.0)
<sub>2026-11-24 · 28d ago</sub>

> **What's Changed**
> * Batch Async Result Polling by @oleksii-tumanov in https://github.com/dbos-inc/dbos-transact-py/pull/962
> * Delete By Level by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/969
> * Workflow Archiving by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/959
> * Bulk rewind by @lanice in https://github.com/dbos-inc/dbos-transact-py/pull/971
> * Suspend Workflow GetResult by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/970
> …

### [3.6.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.6.0)
<sub>2026-11-17 · 1mo ago</sub>

> **Behavior Changes**
> This release changes how DBOS workflow management operations (cancel, resume, fork rewind) interact with queues. Previously, these operations would clear queue information, so the workflow was no longer associated with any queue. Now, these operations do not clear queue operations, so cancelling and resuming a workflow re-enqueues the workflow to its original queue, and rewinding or forking a workflow similarly re-enqueues it (a cancelled or otherwise terminated workflow still does not consume a queue slot until resumed and re-enqueued). You can override this behavior by passing a different queue into resume, rewind, or fork. We made this change because of consistent user feedback that the original behavior (clearing queue information) was unintuitive.
> **What's Changed**
> * Timestamp Workflows from Statement Time by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/950
> * DBOS.recover_workflows by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/951
> * Consistently Make DBOS Methods Durable Steps by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/955
> …

### [3.5.0](https://github.com/dbos-inc/dbos-transact-py/releases/tag/3.5.0)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Better Queue Locking by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/932
> * Suspend by @maxdml in https://github.com/dbos-inc/dbos-transact-py/pull/927
> * External Storage by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/928
> * Async Suspend by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/933
> * Fast Path for Binary Serialization by @kraftp in https://github.com/dbos-inc/dbos-transact-py/pull/934
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Fix OTLP Tracing With Third-Party Tracer Providers (#1040)](https://github.com/dbos-inc/dbos-transact-py/commit/92efdb3172cfb81fc9c83e313e062642dda1b11a) | anganger |
| 2026-12-21 | [Re-enqueue recovered workflows in batches (#1036)](https://github.com/dbos-inc/dbos-transact-py/commit/71e79d5f46d1d614612017958f73ef0202ce5064) | buftio |
| 2026-12-21 | [Close coroutines submitted to the event loop during shutdown (#1035)](https://github.com/dbos-inc/dbos-transact-py/commit/debed2056f474db6af337ffc9fa20f727c5fa8c4) | buftio |
| 2026-12-21 | [Log a workflow's own cancellation once, and store missing attributes …](https://github.com/dbos-inc/dbos-transact-py/commit/8da6f9e25223e8f00793abd14a05a2646b184b67) | buftio |
| 2026-12-21 | [Keep the delayed workflow index available to generic Postgres plans (…](https://github.com/dbos-inc/dbos-transact-py/commit/054fa10afd90726c1fa8f75d012b5429c1b31ac5) | buftio |
| 2026-12-17 | [Add DBOS.wake_queue and count dequeued workflows before they start (#…](https://github.com/dbos-inc/dbos-transact-py/commit/685f5122431859a7440c8b77645224522d55deb8) | maxdml |
| 2026-12-17 | [Fix OpenTelemetry Logging With Third-Party Logger Providers (#1024)](https://github.com/dbos-inc/dbos-transact-py/commit/15befe6bcfccaa8f888b5e313434f3ce3171f297) | barapa |
| 2026-12-16 | [Optimize Step Checkpoint Writes (#1023)](https://github.com/dbos-inc/dbos-transact-py/commit/74f9a98f1daca6eb01a205e1dfade9c4a25d866c) | kraftp |
| 2026-12-16 | [Retry host name lookup failures when connecting (#1022)](https://github.com/dbos-inc/dbos-transact-py/commit/c2f30029b85f21b3d14786ce358d51691a29ad53) | kraftp |
| 2026-12-16 | [Recover Database Failures During Dequeue (#1017)](https://github.com/dbos-inc/dbos-transact-py/commit/ee4f15214d4e7340cb6d4b606d3f0fb2bbe8fdb6) | kraftp |

[See all commits ↗](https://github.com/dbos-inc/dbos-transact-py/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dbos-inc/dbos-transact-py.git
```
