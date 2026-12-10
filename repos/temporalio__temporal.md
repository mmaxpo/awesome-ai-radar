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
| 💻 **Languages** | Go 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `workflows` `workflow-engine` `workflow-automation` `workflow-management` `workflow-management-system` `distributed-systems` `golang` `service-bus` `service-fabric` `microservices-architecture` `microservice-framework` `microservice-orchestration` `cronjob-scheduler` `distributed-cron` `orchestrator` `durable-execution` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2019-10-16 |
| 📦 **Latest release** | [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 181.4 MB |
| 🌐 **Website** | https://docs.temporal.io |

## 📦 Recent releases

### [v1.30.10](https://github.com/temporalio/temporal/releases/tag/v1.30.10)
<sub>2026-12-08 · 2d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.30.x by @tekkaya in https://github.com/temporalio/temporal/pull/13080
> * Backport #13144 to release/v1.30.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13145
> * Fix security vulnerabilities for 1.30 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13527
> * Bump ServerVersion to 1.30.10 by @timl3136 in https://github.com/temporalio/temporal/pull/13534
> * Add system role check on ES search attribute operations (#13551) by @awln-temporal in https://github.com/temporalio/temporal/pull/13556
> …

### [v1.32.3](https://github.com/temporalio/temporal/releases/tag/v1.32.3)
<sub>2026-12-07 · 2d ago</sub>

> **What's Changed**
> * Backport Nexus completion request ID validation to v1.32.x by @tekkaya in https://github.com/temporalio/temporal/pull/13078
> * Backport #13144 to release/v1.32.x by @long-nt-tran in https://github.com/temporalio/temporal/pull/13147
> * [v1.32.x] Validate migrated schedule state by @chaptersix in https://github.com/temporalio/temporal/pull/13142
> * Fix security vulnerabilities for 1.32 minor release by @timl3136 in https://github.com/temporalio/temporal/pull/13529
> * Bump ServerVersion to 1.32.3 by @timl3136 in https://github.com/temporalio/temporal/pull/13532
> …

### [v1.31.6](https://github.com/temporalio/temporal/releases/tag/v1.31.6)
<sub>2026-12-08 · 2d ago</sub>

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
| 2026-12-10 | [Split WHN mismatch metric results by token presence (#13759)](https://github.com/temporalio/temporal/commit/e7feedfb02442641f7efc1601119369ccfd9a4fe) | feiyang3cat |
| 2026-12-10 | [Fix field matching in GCS visibility archival queries (#12507)](https://github.com/temporalio/temporal/commit/3242ced7ef03cb54149bbe77fbf2b71fc0ec041d) | Garyouki |
| 2026-12-10 | [Fix dynamic config subscription callback ordering (#12768)](https://github.com/temporalio/temporal/commit/74418e5947209aa9906c6553e8054ce2c67653ae) | akasakariko |
| 2026-12-10 | [Add functional test for cross-run dedup of child workflow starts (#13…](https://github.com/temporalio/temporal/commit/fc1a700f8aa2f1abcb3c7d87accbd5ec5abed8c4) | simvlad |
| 2026-12-10 | [Fix GCS visibility archival pagination completion (#12494)](https://github.com/temporalio/temporal/commit/2092bafc7b001a0a922cf047b3d918a9afa79612) | Garyouki |
| 2026-12-10 | [Fix duplicate task queue user data acknowledgements (#13134)](https://github.com/temporalio/temporal/commit/b0bf9bc87268a10aa5a02ed68cb2352840b2cceb) | hikaru-212 |
| 2026-12-10 | [Add admin and CHASM payload visitor (#13389)](https://github.com/temporalio/temporal/commit/5407aca6949a83897150aea02a05d197c04b3283) | pseudomuto |
| 2026-12-10 | [Flow control (G): collect idle limiter state (#13457)](https://github.com/temporalio/temporal/commit/97ccf3eeddd65131b499abc36441760668bd7415) | dnr |
| 2026-12-10 | [Bump server version to 1.34.0 (#13720)](https://github.com/temporalio/temporal/commit/21bd50ce16f14c165a7a21fef3659ac3b39f3217) | awln-temporal |
| 2026-12-10 | [contextutil: take iter.Seq in `WithLatestDeadline` (#13760)](https://github.com/temporalio/temporal/commit/81ac7edef30973cd04e6d651c9186eab54ef2fdb) | carlydf |

[See all commits ↗](https://github.com/temporalio/temporal/commits)

## ⬇️ Get it

```bash
git clone https://github.com/temporalio/temporal.git
```
