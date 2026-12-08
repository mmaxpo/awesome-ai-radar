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
| 🍴 **Forks** | 256 |
| 🐞 **Open issues + PRs** | [489](https://github.com/restatedev/restate/issues) |
| 💻 **Languages** | Rust 100% |
| 📜 **License** | Other |
| 🏷 **Topics** | `distributed-systems` `async-await` `durable-execution` `microservices` `consistent-state` `reliable-communication` `serverless` `event-driven` `cli` `workflow-engine` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-01-04 |
| 📦 **Latest release** | [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3) — 2026-11-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.1 MB |
| 🌐 **Website** | https://docs.restate.dev |

## 📦 Recent releases

### [v1.8.2-rc.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-rc.1) _(pre-release)_
<sub>2026-12-07 · today</sub>

> **Restate v1.8.2-rc.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-rc.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-rc.1
> …

### [v1.8.2-preview.1](https://github.com/restatedev/restate/releases/tag/v1.8.2-preview.1) _(pre-release)_
<sub>2026-12-02 · 5d ago</sub>

> **Restate v1.8.2-preview.1**
> **Install**
> **Pull the Docker images**
> ```sh
> docker pull docker.restate.dev/restatedev/restate:1.8.2-preview.1
> docker pull docker.restate.dev/restatedev/restate-cli:1.8.2-preview.1
> …

### [v1.8.1-hotfix.3](https://github.com/restatedev/restate/releases/tag/v1.8.1-hotfix.3)
<sub>2026-11-20 · 17d ago</sub>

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

### [v1.7.14](https://github.com/restatedev/restate/releases/tag/v1.7.14)
<sub>2026-10-22 · 1mo ago</sub>

> **Restate v1.7.14**
> Restate v1.7.14 is a security release. Restate now rejects TLS certificates issued through compromised emSign intermediate CAs. The release also updates the bundled TLS library to fix several recently disclosed vulnerabilities, and refreshes the OS trust store shipped in the Docker image.
> **🔒 Reject Certificates from Compromised emSign Intermediates**
> The private keys of several emSign (eMudhra) intermediate certificate authorities are publicly known, so anyone can use them to issue certificates that impersonate any server.
> Restate now rejects any certificate chain that passes through these intermediates, including their cross-signed variants. This applies to all outgoing TLS connections, such as calls to service deployments, AWS Lambda, and object stores.
> **Upgrade guidance:** No action is required. A server presenting a certificate from one of these intermediates will now fail the TLS handshake. Replace such certificates with ones from a trusted CA.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [[PartitionStore] Fix threshold for flushing closed partitions](https://github.com/restatedev/restate/commit/5272f2c383abf373b224135bb1fa64c5a6af58c7) | AhmedSoliman |
| 2026-12-08 | [[LogServer] Drop per-record tracing spans from the write path](https://github.com/restatedev/restate/commit/01124db131090310792beb0258e661647fdcc526) | AhmedSoliman |
| 2026-12-07 | [Prepare v1.8.2-rc.1 release](https://github.com/restatedev/restate/commit/94daeebeeb177efa38200112d33b4225f09bb6d5) | tillrohrmann |
| 2026-12-07 | [Publish v1.8.2 release notes](https://github.com/restatedev/restate/commit/b21b2fe95f3e65b57ac10b2dbfc7b0183a354599) | tillrohrmann |
| 2026-12-07 | [Address review: drop stray completion test case, fix retry docs](https://github.com/restatedev/restate/commit/081933dfcf523c49989f151b994f4706495945ef) | tillrohrmann |
| 2026-12-07 | [[Worker] Migrate unpinned invocations when retiring journal v1](https://github.com/restatedev/restate/commit/2564019332e9027f7ce53a6e44e9b81c8fb48217) | tillrohrmann |
| 2026-12-07 | [[storage-query] Skip journal entries on their headers before building…](https://github.com/restatedev/restate/commit/b699aef6d2705a5b7f90716358182706669ae1a4) | AhmedSoliman |
| 2026-12-07 | [config: remove obsolete deprecated options](https://github.com/restatedev/restate/commit/ff6895bf52647d942801f053d9d2c398386035f2) | lsytj0413 |
| 2026-12-07 | [[UI] Updating Restate UI to v1.1.14 published at https://github.com/r…](https://github.com/restatedev/restate/commit/fe56638265740bb1c79758d026815d96d4d483c2) | restatedev-web-ui[bot] |
| 2026-12-07 | [[PartitionStore] Budget journal entries by their stored size (#6196)](https://github.com/restatedev/restate/commit/574f96c22488e6a30f784d48263666dce960734d) | MohamedBassem |

[See all commits ↗](https://github.com/restatedev/restate/commits)

## ⬇️ Get it

```bash
git clone https://github.com/restatedev/restate.git
```
