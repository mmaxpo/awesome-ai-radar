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
| 🍴 **Forks** | 872 |
| 🐞 **Open issues + PRs** | [111](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 89% · Shell 10% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.7 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0)
<sub>2026-12-07 · 21d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0/postgres.yaml
> …

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 24d ago</sub>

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
| 2026-12-28 | [install: make the local node image publishable and check it in CI (#913)](https://github.com/google/ax/commit/8f8cf240ed0a6fa4e5e867bc71ed5f3e35ba30ae) | michaelasp |
| 2026-12-28 | [workspace: reject git repositories that share a checkout directory (#…](https://github.com/google/ax/commit/e1d5624bdf89220af497283d0b05180c10f744d7) | yongruilin |
| 2026-12-28 | [workspace: raise setup command timeout to 30m and fix stale git comme…](https://github.com/google/ax/commit/0b14076480523cf7beab25d8896a09ea24b5014a) | Jefftree |
| 2026-12-22 | [examples: add research loop example (#904)](https://github.com/google/ax/commit/f372704ee53298a5f3bc32b3176f226c85f2ea0f) | janetkuo |
| 2026-12-18 | [example: pin the verify example model to flash model (#900)](https://github.com/google/ax/commit/430781a0b5a250dbeddebfead15389e7cef4eadb) | siyuanfoundation |
| 2026-12-18 | [api: rename AgentService.Send to SendEvents and Cancel to CancelSessi…](https://github.com/google/ax/commit/3b31824f0642551f2ce4a31c43bad3fa46d859e0) | rakyll |
| 2026-12-18 | [install: add a preloaded Kind node image for ax local (#880)](https://github.com/google/ax/commit/5655ee5fea8e12d227c881d81e20a977b4c40491) | michaelasp |
| 2026-12-18 | [fix: substitute AX_UNIHARNESS_IMAGE in deploy commands (#898)](https://github.com/google/ax/commit/49aa3115e46b02c75eacb6271adb254e5c44bc1d) | Jefftree |
| 2026-12-18 | [build: migrate from gopkg.in/yaml.v3 to go.yaml.in/yaml/v4 (#895)](https://github.com/google/ax/commit/bd565358fa30ce0371e7c59b07b29877c1bf53b8) | Jefftree |
| 2026-12-18 | [fix(ci, docs): account for ax apply in v0.4.0 (#893)](https://github.com/google/ax/commit/ac1dc355272ac26a464681831204622fd56f0dad) | yongruilin |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
