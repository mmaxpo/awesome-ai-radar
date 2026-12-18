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
| ⭐ **Stars** | 25.2k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/temporalio/temporal/issues) |
| 💻 **Languages** | Go 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.33.0](https://github.com/temporalio/temporal/releases/tag/v1.33.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 184.8 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.33.0](https://github.com/temporalio/temporal/releases/tag/v1.33.0)
<sub>2026-12-17 · today</sub>

> **Schema changes**
> > [!WARNING]
> > Before upgrading to Temporal Server v1.33.0, update your Visibility schema.
> - MySQL and PostgreSQL Visibility schema **v1.15**
> - Elasticsearch Visibility mapping **v15**
> These updates add the built-in `TemporalPriorityKey` and `TemporalFairnessKey` Search Attributes. See the [self-hosted upgrade guide](https://docs.temporal.io/self-hosted-guide/upgrade-server).
> …

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 10d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 10d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · 10d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Revert "Enable AI review agent with automatic reviews" (#14031)](https://github.com/temporalio/temporal/commit/345c168a3361390114c2de136413eeffeca37fec) | yiminc |
| 2026-12-18 | [Enable AI review agent with automatic reviews (#14023)](https://github.com/temporalio/temporal/commit/1c020c7f49796825011cbf1ac99e9cf9c9cc33fe) | yiminc |
| 2026-12-18 | [Fix tests for fully qualified archetype metric tags (#14017)](https://github.com/temporalio/temporal/commit/d4a71c42ce9a6f27bdf24c56326c98fe8a3be4eb) | tekkaya |
| 2026-12-17 | [Honor connectAddr for PostgreSQL Unix socket connections (#13937)](https://github.com/temporalio/temporal/commit/c8a216e17c1e4d6e3f68e02a94e57b3ceef609e5) | chanric |
| 2026-12-17 | [Support Nexus Principal-based authz (#13711)](https://github.com/temporalio/temporal/commit/c10d4207d3483a28ed070d5edf2a0ea9e46d938c) | mavemuri |
| 2026-12-17 | [Use fully qualified name for archetype tag instead of display name (#…](https://github.com/temporalio/temporal/commit/e489b718cc6c3226a983152371f1c36c3c97fe71) | awln-temporal |
| 2026-12-17 | [Say how to fix an api-go tag collision in plan-api-release (#13825)](https://github.com/temporalio/temporal/commit/02c23036406478ef7d332e9fa26189039346a356) | stpierre |
| 2026-12-17 | [Avoid scanning previous runs when locking current executions (#12098)](https://github.com/temporalio/temporal/commit/721a37b4105aad42b360d789cb44ac9289a1666f) | ali-khokhar-nvidia |
| 2026-12-17 | [Enable worker commands and activity cancellation by default (#13472)](https://github.com/temporalio/temporal/commit/a38ed3843b0968b79e4755ce114376885650fa19) | rkannan82 |
| 2026-12-16 | [Use global namespaces in standby workflow replication tests (#13989)](https://github.com/temporalio/temporal/commit/2cecd1e4cb8d345593c4a663d2ad608f9f17f4c7) | rkannan82 |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
