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
| 🍴 **Forks** | 263 |
| 🐞 **Open issues + PRs** | [509](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 122.0 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-rc.2](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.2) _(pre-release)_
<sub>2026-12-08 · 3d ago</sub>

> **Restate v1.8.2-rc.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.2
> …

### [v1.8.2-rc.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.1) _(pre-release)_
<sub>2026-12-07 · 5d ago</sub>

> **Restate v1.8.2-rc.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.1
> …

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 9d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 21d ago</sub>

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
| 2026-12-11 | [[bifrost] Keep a segment's gaps inside the segment](https://github.com/restatedev/restate/commit/28e6f2b958b2c8ab2a411a0327c4236afb6a8311) | AhmedSoliman |
| 2026-12-11 | [[log-server] Keep trimmed records deleted](https://github.com/restatedev/restate/commit/f367499c29e3faecc9f828cdbe4ac092cf2c525a) | AhmedSoliman |
| 2026-12-11 | [[log-server] Acknowledge trims only after they are persisted](https://github.com/restatedev/restate/commit/8972d0dc7c6b4f202df6d6df718abaa4adf1424b) | AhmedSoliman |
| 2026-12-11 | [[log-server] Carry loglet state with each write](https://github.com/restatedev/restate/commit/fd22e06381db52ff6d949ab5952614c366b9b41c) | AhmedSoliman |
| 2026-12-11 | [[cli] Count active invocations per deployment in one query (#6255)](https://github.com/restatedev/restate/commit/022feaa49985228d2a1e75aff5aacb7f75ccebbf) | MohamedBassem |
| 2026-12-11 | [Update release notes regardin congestion control (#6237)](https://github.com/restatedev/restate/commit/eb8e4d11f1664e2353b93843ef50d36562781d78) | muhamadazmy |
| 2026-12-10 | [[bifrost] Apply trim gaps that start before the repair start](https://github.com/restatedev/restate/commit/492067e5b134f860bafd097e284b13ee6357d29e) | AhmedSoliman |
| 2026-12-10 | [[bifrost] Stop tail repair once the read stream ends](https://github.com/restatedev/restate/commit/90230169aa167ff00ec8fd206f3bc9d055c12fc5) | AhmedSoliman |
| 2026-12-10 | [[bifrost] Compute replicated-loglet bounds with OffsetRange](https://github.com/restatedev/restate/commit/509f88c03995bc67fac0da6e35f1ff78b1e0a942) | AhmedSoliman |
| 2026-12-10 | [[log-server] Compute read and trim bounds with OffsetRange](https://github.com/restatedev/restate/commit/2f2098e50de158dbcbba7e34710b563b8b1c6de0) | AhmedSoliman |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
