# google/ax

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/google/ax)

> Agent Executor (AX) is Google's open agentic orchestration runtime

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔁 Durable workflows & orchestration |
| **Project** | — |
| **Why it's worth a look** | Kubernetes-style infrastructure for AI agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 15.4k |
| 🍴 **Forks** | 866 |
| 🐞 **Open issues + PRs** | [101](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 89% · Shell 10% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.9 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0)
<sub>2026-12-07 · 10d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0/postgres.yaml
> …

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 13d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.3/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.3/postgres.yaml
> …

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 22d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 27d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.1/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.1/postgres.yaml
> …

### [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1)
<sub>2026-09-25 · 2mo ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(ci, docs): account for ax apply in v0.4.0 (#893)](https://github.com/google/ax/commit/ac1dc355272ac26a464681831204622fd56f0dad) | yongruilin |
| 2026-12-17 | [Postgres rollback CI (#883)](https://github.com/google/ax/commit/2b590186ae5ff44ca95adb5db4b4534fa305c347) | michaelasp |
| 2026-12-17 | [Postgres schema compat (#882)](https://github.com/google/ax/commit/9050bdb6eb7293d1b869e326bc13ed8a4a43a299) | michaelasp |
| 2026-12-17 | [store/postgres: apply versioned migrations with Goose (#881)](https://github.com/google/ax/commit/6666d5656dcf99db6ad93c382e05bd53de7989fc) | michaelasp |
| 2026-12-17 | [examples: add verifier reference example (#876)](https://github.com/google/ax/commit/0eb9e52c9a782ca15e04b124cd45f2628486e4a1) | siyuanfoundation |
| 2026-12-16 | [api, cli: make resources create-only and rename ax apply to ax create…](https://github.com/google/ax/commit/f334d29fed443e32c99cc85ca35a554907f40c17) | yongruilin |
| 2026-12-16 | [uniharness: import uniharness and run it in per-session Tasks for Age…](https://github.com/google/ax/commit/7bf8a8a90ac21c381a1a59081b287da6c0cff158) | rakyll |
| 2026-12-16 | [build, release: remove redundant Dockerfile.runner image (#873)](https://github.com/google/ax/commit/8e16c85ca83cd2f35f7a05f73877770b8b60d52a) | Jefftree |
| 2026-12-16 | [runner: record task-done marker for spec.commands and include task id…](https://github.com/google/ax/commit/5a2c3f0adaca9915dd79781e0c4bbb8a3af741a3) | siyuanfoundation |
| 2026-12-15 | [chore(substrate): bump to v1.1.0 (#871)](https://github.com/google/ax/commit/049b56ea6337daa90395542ad668e4626d063abb) | yongruilin |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
