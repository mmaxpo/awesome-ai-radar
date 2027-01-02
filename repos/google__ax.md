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
| ⭐ **Stars** | 15.5k |
| 🍴 **Forks** | 872 |
| 🐞 **Open issues + PRs** | [106](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 89% · Shell 10% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-31 (yesterday) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.8 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0)
<sub>2026-12-07 · 25d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0/postgres.yaml
> …

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 28d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.3/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.3/postgres.yaml
> …

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 1mo ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 1mo ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.1/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.1/postgres.yaml
> …

### [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1)
<sub>2026-09-25 · 3mo ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [fix(cli): show terminal escape codes as text in ax describe gateway (…](https://github.com/google/ax/commit/d85f9e581f201eacea8eab8e67cfd55f0cf46f21) | yongruilin |
| 2026-12-31 | [cli: give each created document its own 30s timeout (#933)](https://github.com/google/ax/commit/8863557117f31e94c3d68f97a579ac2ba1884d07) | Jefftree |
| 2026-12-31 | [fix(cli): show terminal escape codes as text (#931)](https://github.com/google/ax/commit/fe59ed13f2990b3a1d2df363828a94d5b67635d5) | yongruilin |
| 2026-12-30 | [ci: enable Go race detector on unit tests (#932)](https://github.com/google/ax/commit/d4d7eb09714ffb6e2e95037521ef7d9c88d48bf8) | Jefftree |
| 2026-12-30 | [fix(workspace): do not rerun setup after the agent runs git init (#928)](https://github.com/google/ax/commit/024c300636575df7ff876677930c79aab9d0e009) | yongruilin |
| 2026-12-30 | [fix(tunnel): start one port-forward when ax commands start together (…](https://github.com/google/ax/commit/8d2ad619819ec61ade94fce760a6fcbaf560bff7) | yongruilin |
| 2026-12-30 | [cli: print ax get as a table by default, add -o json/yaml (#927)](https://github.com/google/ax/commit/9fa5b490d6b2257ef8ab9e499d5ca4ba00ad830e) | yongruilin |
| 2026-12-30 | [chore(otel): bump to v1.48.0 (#925)](https://github.com/google/ax/commit/ebca1293f3c9098e8c22834fc57c90abdedc51da) | yongruilin |
| 2026-12-29 | [runner: skip redundant recursive chown on initialized workspaces (#909)](https://github.com/google/ax/commit/093f9a74f0c797fe5c238e20c90b88a3de77e3d9) | Jefftree |
| 2026-12-29 | [Add ax logs -f and a Go client helper for live task logs (#892)](https://github.com/google/ax/commit/5cd7bedf514587ad14c00cbd50e0aeefb95412bc) | erain |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
