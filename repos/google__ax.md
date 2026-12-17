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
| 🍴 **Forks** | 867 |
| 🐞 **Open issues + PRs** | [102](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 90% · Shell 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.7 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0)
<sub>2026-12-07 · 9d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0/postgres.yaml
> …

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 12d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.3/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.3/postgres.yaml
> …

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 21d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 26d ago</sub>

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
| 2026-12-16 | [api, cli: make resources create-only and rename ax apply to ax create…](https://github.com/google/ax/commit/f334d29fed443e32c99cc85ca35a554907f40c17) | yongruilin |
| 2026-12-16 | [uniharness: import uniharness and run it in per-session Tasks for Age…](https://github.com/google/ax/commit/7bf8a8a90ac21c381a1a59081b287da6c0cff158) | rakyll |
| 2026-12-16 | [build, release: remove redundant Dockerfile.runner image (#873)](https://github.com/google/ax/commit/8e16c85ca83cd2f35f7a05f73877770b8b60d52a) | Jefftree |
| 2026-12-16 | [runner: record task-done marker for spec.commands and include task id…](https://github.com/google/ax/commit/5a2c3f0adaca9915dd79781e0c4bbb8a3af741a3) | siyuanfoundation |
| 2026-12-15 | [chore(substrate): bump to v1.1.0 (#871)](https://github.com/google/ax/commit/049b56ea6337daa90395542ad668e4626d063abb) | yongruilin |
| 2026-12-14 | [runner, controller, metadata: make runner push synchronous (#847)](https://github.com/google/ax/commit/f7c23d4a56a7615051997196d0214cfefdad691c) | siyuanfoundation |
| 2026-12-14 | [install: start ax-postgres before Substrate bootstrap in ax local sta…](https://github.com/google/ax/commit/9418c51a44813a307d27a081d5a780d789546338) | gangli113 |
| 2026-12-11 | [fix(build): use Go 1.27.5 and golang.org/x/net v0.64.0 (#861)](https://github.com/google/ax/commit/66849e5d2a5c250d1260f0d133e64d2684be3d3e) | yongruilin |
| 2026-12-11 | [chore(substrate): bump to v1.1.0-rc.1 (#852)](https://github.com/google/ax/commit/2bbed8c129035fb7d4c1e1a1f25642714e28d2d9) | yongruilin |
| 2026-12-11 | [Add AgentService preview and built-in default agent (#851)](https://github.com/google/ax/commit/15616a8ecb7632547c9ff9975e32dbbf45892e31) | rakyll |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
