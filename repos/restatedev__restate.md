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
| 🍴 **Forks** | 258 |
| 🐞 **Open issues + PRs** | [494](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 121.6 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-rc.2](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.2) _(pre-release)_
<sub>2026-12-08 · yesterday</sub>

> **Restate v1.8.2-rc.2**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.2
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.2
> …

### [v1.8.2-rc.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.1) _(pre-release)_
<sub>2026-12-07 · 3d ago</sub>

> **Restate v1.8.2-rc.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.1
> …

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 7d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 19d ago</sub>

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
| 2026-12-10 | [[log-server] Compute read and trim bounds with OffsetRange](https://github.com/restatedev/restate/commit/2f2098e50de158dbcbba7e34710b563b8b1c6de0) | AhmedSoliman |
| 2026-12-10 | [[bifrost] Return None from read_opt on an empty loglet](https://github.com/restatedev/restate/commit/b7f372a7f10bbcb794032c0abaedea5f715bdca0) | AhmedSoliman |
| 2026-12-10 | [[log-server] Include logical trim in local progress](https://github.com/restatedev/restate/commit/d351a517b4b2aa51e8bbfb3a64571daeceee7ed2) | AhmedSoliman |
| 2026-12-10 | [[log-server] Keep empty-log trims below the local tail](https://github.com/restatedev/restate/commit/c8407ff602892769f0802e4d4cb55cb62ede3e16) | AhmedSoliman |
| 2026-12-10 | [[log-server] Keep record and digest reads consistent across trims](https://github.com/restatedev/restate/commit/5c6a4b9a35c98a8c2a6bacce3e25e9030d7c60ff) | AhmedSoliman |
| 2026-12-10 | [[log-server] Refactor local progress tracking and completion APIs](https://github.com/restatedev/restate/commit/6699073580cf80a78ffa02ce139c7337fb653a3a) | AhmedSoliman |
| 2026-12-10 | [[types] Add monotonic log offset and tail merge support](https://github.com/restatedev/restate/commit/c09771682a8c5a26a5f230f3ed80ca69eeb4c610) | AhmedSoliman |
| 2026-12-10 | [[encoding] Support generic newtypes in BilrostNewType](https://github.com/restatedev/restate/commit/4b039bfa10b31bcbdd477b855ed9ea2bdfd5962e) | AhmedSoliman |
| 2026-12-10 | [[LogServer] Add rocksdb-wal-bytes-per-sync](https://github.com/restatedev/restate/commit/164c038e82956f25c3b54fb2334c2d2a701f602b) | AhmedSoliman |
| 2026-12-10 | [[LogServer] Default to Lz4 on every level](https://github.com/restatedev/restate/commit/d5b1305c0fbecfb732be9339bab0e711c7f2b635) | AhmedSoliman |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
