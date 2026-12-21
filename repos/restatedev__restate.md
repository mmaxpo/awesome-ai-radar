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
| ⭐ **Stars** | 4.9k |
| 🍴 **Forks** | 269 |
| 🐞 **Open issues + PRs** | [549](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.2](https://github.com/restatedev/restate/releases/tag/v1.8.2) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.1 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2](https://github.com/restatedev/restate/releases/tag/v1.8.2)
<sub>2026-12-17 · 4d ago</sub>

> **Restate v1.8.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2
> …

### [v1.8.2-rc.3](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.3) _(pre-release)_
<sub>2026-12-15 · 5d ago</sub>

> **Restate v1.8.2-rc.3**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.3
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.3
> …

### [v1.8.2-rc.2](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.2) _(pre-release)_
<sub>2026-12-08 · 12d ago</sub>

> **Restate v1.8.2-rc.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.2
> …

### [v1.8.2-rc.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.1) _(pre-release)_
<sub>2026-12-07 · 13d ago</sub>

> **Restate v1.8.2-rc.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.1
> …

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 18d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [[invoker] Measure how long input commands wait in the invoker's input…](https://github.com/restatedev/restate/commit/c166b90612d7ec14fcbb1cf344acf15803b8988f) | MohamedBassem |
| 2026-12-19 | [[invoker] Drain up to 16 task outputs per invoker step (#6332)](https://github.com/restatedev/restate/commit/3fe0c9567966496f261c317c87cf69f8d161762c) | MohamedBassem |
| 2026-12-18 | [[admin] Allow modifying a handler's configuration (#6351)](https://github.com/restatedev/restate/commit/6b118f695d0ae4bcf12c330767cf2e14a69e2342) | MohamedBassem |
| 2026-12-18 | [Deployment affinity: run child invocations on the caller's deployment…](https://github.com/restatedev/restate/commit/8139e0f855b8a00911f039e8c07642618b3e6b36) | slinkydeveloper |
| 2026-12-18 | [[Worker] Drop partition_key_action_share from sys_most_active_targets…](https://github.com/restatedev/restate/commit/13edae06c75758d84ed613b1eb127cf02fe261f3) | MohamedBassem |
| 2026-12-18 | [[Worker] Add sys_most_active_partition_keys table (#6335)](https://github.com/restatedev/restate/commit/6cb23246c97ce68a1ff40aa1ab409fbaa28be696) | MohamedBassem |
| 2026-12-18 | [[service-client] Keep pool candidates alive when poll_ready returns P…](https://github.com/restatedev/restate/commit/0f8203933237adecb27cae521115fc789a03993d) | muhamadazmy |
| 2026-12-18 | [[invoker] Ignore stale AwaitingOn reports for eager suspension (#6339)](https://github.com/restatedev/restate/commit/3150f4fe51897b2ff8a59e75b4cb693cf475eb13) | MohamedBassem |
| 2026-12-18 | [[TaskCenter] Export runtime worker busy time in release builds (#6342)](https://github.com/restatedev/restate/commit/8a40e9178181b88938df76a842fc6fe5fc1272ce) | rielas |
| 2026-12-18 | [[service-client] Rework connection pool stream-wait metrics (#6340)](https://github.com/restatedev/restate/commit/eb5ab2f272e9ded58252df5f00e665df8695f349) | muhamadazmy |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
