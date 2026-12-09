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
| ⭐ **Stars** | 25.0k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 180.8 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · yesterday</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · yesterday</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · yesterday</sub>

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
| 2026-12-09 | [matching: count each task once in tasks_added, poll_success, and task…](https://github.com/temporalio/temporal/commit/c2166f0012eb451bbae033e7fd8cb3882cda1ad8) | moody-temporal |
| 2026-12-09 | [Look up cluster name by ID without copying cluster metadata (#13489)](https://github.com/temporalio/temporal/commit/e89c304d3a4f56df1ef1d55a7c137a71db3f1338) | jiechenz |
| 2026-12-09 | [Build replication sender caller context once per lane (#13488)](https://github.com/temporalio/temporal/commit/c77653003494b6864a2f51729092d87598a4bcd7) | jiechenz |
| 2026-12-09 | [Enforce SQLite VARBINARY length checks in tests (#13721)](https://github.com/temporalio/temporal/commit/d84e1e357165d49544fb66d48c5e53eba48f6153) | stephanos |
| 2026-12-09 | [Fix MySQL workflow heartbeat notification tests (#13716)](https://github.com/temporalio/temporal/commit/e7334718112a277304001eaae6ec139647105909) | feiyang3cat |
| 2026-12-09 | [Share the worker command request builder (#13713)](https://github.com/temporalio/temporal/commit/06c567eeb09f4e7f59e1bf969b0628e0b2147e72) | rkannan82 |
| 2026-12-09 | [Test Workflow Update callbacks with legacy-only references (#13499)](https://github.com/temporalio/temporal/commit/36a71296ac4c55213ed1db510115172ffcc4f5b2) | tekkaya |
| 2026-12-09 | [Gate legacy mirrors for CHASM Update callback request IDs (#13566)](https://github.com/temporalio/temporal/commit/4f597c67d374c28af2c9a3d1b92b7a3c0bd1db22) | tekkaya |
| 2026-12-09 | [Scope Update callback retry deduplication to the target Update (#13423)](https://github.com/temporalio/temporal/commit/71bb65caefcaffcdc2152ef0cd944732d11853a8) | tekkaya |
| 2026-12-09 | [Expose CHASM Update callback references in DescribeWorkflow (#13354)](https://github.com/temporalio/temporal/commit/a00a3c9a053ece69c28709086eaa801cbc72a119) | tekkaya |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
