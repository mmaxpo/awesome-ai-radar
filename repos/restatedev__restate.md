# restatedev/restate

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/restatedev/restate)

> Restate is the platform for building resilient applications that tolerate all infrastructure faults w/o the need for a PhD.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Durable execution platform for resilient apps/workflows |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.8k |
| 🍴 **Forks** | 262 |
| 🐞 **Open issues + PRs** | [511](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 122.3 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-rc.2](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.2) _(pre-release)_
<sub>2026-12-08 · 5d ago</sub>

> **Restate v1.8.2-rc.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.2
> …

### [v1.8.2-rc.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.1) _(pre-release)_
<sub>2026-12-07 · 7d ago</sub>

> **Restate v1.8.2-rc.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.1
> …

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 12d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 23d ago</sub>

> **Restate v1.8.1-hotfix.3**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.1-hotfix.3
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.1-hotfix.3
> …

### [v1.8.1-hotfix.2](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.2)
<sub>2026-11-02 · 1mo ago</sub>

> **Restate v1.8.1-hotfix.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.1-hotfix.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.1-hotfix.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [[QueryEngineV2] Build a hash join on its bounded input at parallelism 1](https://github.com/restatedev/restate/commit/943bd259669a3fb708fbcf657a80d4413fb4d427) | AhmedSoliman |
| 2026-12-14 | [[QueryEngineV2] Make the query task request timeout configurable](https://github.com/restatedev/restate/commit/a4a45759fe8c11b259a1f6c178375135ed6e2b43) | AhmedSoliman |
| 2026-12-14 | [[core] Don't register tasks once shutdown has cancelled the root](https://github.com/restatedev/restate/commit/27c02a561dcbd699a229ae2740a4173fb7bab87e) | tillrohrmann |
| 2026-12-14 | [[metadata-server] Release the connections lock before spawning a conn…](https://github.com/restatedev/restate/commit/0cbd681a693e7c0449796efd346e4c5cd19f9cd8) | tillrohrmann |
| 2026-12-14 | [[metadata-server] Answer requests that race with the server's shutdown](https://github.com/restatedev/restate/commit/d02c4b71af5db53c94996062ead909a2fc0108ea) | tillrohrmann |
| 2026-12-14 | [[QueryEngineV2] Stop dropping a standalone TRUE from scan filters](https://github.com/restatedev/restate/commit/fc2b79a75dc7c2593ae5dd5fa55dc62ce1a84c96) | AhmedSoliman |
| 2026-12-14 | [[QueryEngineV2] Run uncorrelated scalar subqueries as V1 does](https://github.com/restatedev/restate/commit/83274e4402232e79f6bace1d73316ab15b717152) | AhmedSoliman |
| 2026-12-14 | [[QueryEngineV2] Read only the rows a scalar subquery's value selects](https://github.com/restatedev/restate/commit/d8c987bd082b3da4b8d43aa0ff120c86db51c3df) | AhmedSoliman |
| 2026-12-14 | [[QueryEngineV2] Send scalar subquery values to the owner tasks that r…](https://github.com/restatedev/restate/commit/35a1c34419565402c10f0d714feda48f1192d857) | AhmedSoliman |
| 2026-12-14 | [[QueryEngineV2] Read only the chosen invocation's journal for a subqu…](https://github.com/restatedev/restate/commit/f2cd14176d893323a6e1a1d7d0bc9135c6548c7c) | AhmedSoliman |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
