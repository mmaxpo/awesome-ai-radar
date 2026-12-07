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
| ⭐ **Stars** | 15.1k |
| 🍴 **Forks** | 840 |
| 🐞 **Open issues + PRs** | [83](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 90% · Shell 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-06 (yesterday) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1) — 2026-09-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.4 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 2d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.3/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.3/postgres.yaml
> …

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 11d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 16d ago</sub>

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

### [v0.3.0](https://github.com/google/ax/releases/tag/v0.3.0)
<sub>2026-09-20 · 2mo ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [deploy: remove unused secrets ClusterRole for ax-server (#838)](https://github.com/google/ax/commit/7b734036acefdc844e6e7b49531ada52fb89e09a) | Jefftree |
| 2026-12-04 | [ci: add protect-release-branches and protect-tags rulesets (#835)](https://github.com/google/ax/commit/c9d92e242100551bb0464ef0ba66fe16d3cfc43b) | MushuEE |
| 2026-12-04 | [store, server: index tasks by Workspace and Gateway for delete checks…](https://github.com/google/ax/commit/ee3f5370a772da930d8d3a1d3fbdc0968e731164) | siyuanfoundation |
| 2026-12-04 | [examples: raise WorkerPool limits to 2 CPU / 6Gi (#839)](https://github.com/google/ax/commit/6613400f657c5ae33aa6b3dd9a3f94455e6dc0c0) | Jefftree |
| 2026-12-04 | [ci: run verification workflows on release-* branches (#834)](https://github.com/google/ax/commit/d6986ab3cead700b0db52705b89cbfa9839b5479) | MushuEE |
| 2026-12-04 | [docs: document cluster-admin prerequisite for ax install (#827)](https://github.com/google/ax/commit/ff9cf28e3d7ff3e85f0ef08303e50e9bb20dbb6d) | Jefftree |
| 2026-12-04 | [fix(install): make ax local start work after ax local stop (#830)](https://github.com/google/ax/commit/183d953655996b4287168a5d24e023f09b278a8f) | yongruilin |
| 2026-12-04 | [fix(README): make the intro example work and correct the resume claim…](https://github.com/google/ax/commit/442ac84b68313411fe172103a7b9dca6d0c48529) | yongruilin |
| 2026-12-04 | [fix(build): use Go 1.27.4 and run govulncheck in CI (#828)](https://github.com/google/ax/commit/9a59797c23ba3c05b48af401508cc9804b7618a0) | yongruilin |
| 2026-12-03 | [cli, docs: support HTTP and HTTPS URLs in ax apply (#821)](https://github.com/google/ax/commit/72362774bfc3e19d45bfe28cbbd29b37bd6e939c) | Jefftree |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
