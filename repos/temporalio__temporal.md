# temporalio/temporal

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/temporalio/temporal)

> Temporal service

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Durable workflow execution engine (Temporal server) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.1k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 183.7 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 9d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 9d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · 9d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.31.x by @tekkaya in https://github.com/temporalio/temporal/pull/13079
> * [v1.31.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13126
> * Backport #13144 to release/v1.31.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13146
> * Fix security vulnerabilities for 1.31 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13528
> * Bump ServerVersion to 1.31.6 by @timl3136 in https://github.com/temporalio/temporal/pull/13533
> …

### [v1.32.2](https://github.com/temporalio/temporal/releases/tag/v1.32.2)
<sub>2026-11-02 · 1mo ago</sub>

> **What's Changed**
> * Fix security vulnerabilities for 1.32 minor release by @yycptt in https://github.com/temporalio/temporal/pull/12831
> * [release/v1.32.x] Bump auto-scaled-workers to v0.2.1-1.32.0.158.0 by @gcristea-temporal in https://github.com/temporalio/temporal/pull/12849
> * Fix sticky queue stats zeroed out by @rkannan82 in https://github.com/temporalio/temporal/pull/11527
> * Fix a race condition that can leave a poll to not get cancelled during shutdown by @rkannan82 in https://github.com/temporalio/temporal/pull/11841
> * Fix priority backlog acknowledgement after expired tasks by @cbsandeep10 in https://github.com/temporalio/temporal/pull/12595
> …

### [v1.31.5](https://github.com/temporalio/temporal/releases/tag/v1.31.5)
<sub>2026-11-02 · 1mo ago</sub>

> **What's Changed**
> * Fix security vulnerabilities for 1.31 minor release by @yycptt in https://github.com/temporalio/temporal/pull/12829
> * [release/v1.31.x] Bump auto-scaled-workers to v0.0.1-1.31.2 by @gcristea-temporal in https://github.com/temporalio/temporal/pull/12850
> **Potential Breaking Change**
> - `ValidateWorkerDeploymentVersionComputeConfig` now requires Write access to the namespace. The API has persistent side-effects inconsistent with read-only access, so this requirement is aligned with the API bahavior. Please refer to https://github.com/temporalio/temporal/pull/12843 for details.
> **Full Changelog**: https://github.com/temporalio/temporal/compare/v1.31.4...v1.31.5

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Avoid scanning previous runs when locking current executions (#12098)](https://github.com/temporalio/temporal/commit/721a37b4105aad42b360d789cb44ac9289a1666f) | ali-khokhar-nvidia |
| 2026-12-17 | [Enable worker commands and activity cancellation by default (#13472)](https://github.com/temporalio/temporal/commit/a38ed3843b0968b79e4755ce114376885650fa19) | rkannan82 |
| 2026-12-16 | [Use global namespaces in standby workflow replication tests (#13989)](https://github.com/temporalio/temporal/commit/2cecd1e4cb8d345593c4a663d2ad608f9f17f4c7) | rkannan82 |
| 2026-12-16 | [Bump go.temporal.io/testx to 82f48cad5](https://github.com/temporalio/temporal/commit/6fcfe9093b77837053cf04878e3a048ea94a0135) | temporal-data |
| 2026-12-16 | [Run the gRPC and HTTP fault injection on failpoints (#13516)](https://github.com/temporalio/temporal/commit/efd9536160bd185865bdda2ade8f2f4954c50f1f) | stephanos |
| 2026-12-16 | [Operate the test-only failpoints on the failpoint registry (#13919)](https://github.com/temporalio/temporal/commit/82f48cad5394c9af4d7cb647f41ed78213d0c1e9) | stephanos |
| 2026-12-16 | [Add failpoint adapters for gRPC and HTTP calls (#13971)](https://github.com/temporalio/temporal/commit/1f4366ab6c06b7b827afe0b5725a76494fcb5003) | stephanos |
| 2026-12-16 | [Add recurrence, filters, a Panic action and the declared-key catalog …](https://github.com/temporalio/temporal/commit/2e35018d4a84e7c8a6987e49b209dfd162832169) | stephanos |
| 2026-12-16 | [Count failpoint rule activations and fires (#13871)](https://github.com/temporalio/temporal/commit/6b72bf519fa92d03178b9a16b038eb22876af7ae) | stephanos |
| 2026-12-16 | [Log failpoint rule activations and fires (#13299)](https://github.com/temporalio/temporal/commit/9fbfb0e65dbb867b60833d9ffa2e1c5ef11fd849) | stephanos |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
