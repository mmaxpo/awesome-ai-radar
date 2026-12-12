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
| ⭐ **Stars** | 15.3k |
| 🍴 **Forks** | 854 |
| 🐞 **Open issues + PRs** | [95](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 88% · Shell 11% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.6 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0](https://github.com/google/ax/releases/tag/v0.4.0)
<sub>2026-12-07 · 5d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0/postgres.yaml
> …

### [v0.4.0-rc.3](https://github.com/google/ax/releases/tag/v0.4.0-rc.3) _(pre-release)_
<sub>2026-12-04 · 7d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.3/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.3/postgres.yaml
> …

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 17d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 22d ago</sub>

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
| 2026-12-11 | [fix(build): use Go 1.27.5 and golang.org/x/net v0.64.0 (#861)](https://github.com/google/ax/commit/66849e5d2a5c250d1260f0d133e64d2684be3d3e) | yongruilin |
| 2026-12-11 | [chore(substrate): bump to v1.1.0-rc.1 (#852)](https://github.com/google/ax/commit/2bbed8c129035fb7d4c1e1a1f25642714e28d2d9) | yongruilin |
| 2026-12-11 | [Add AgentService preview and built-in default agent (#851)](https://github.com/google/ax/commit/15616a8ecb7632547c9ff9975e32dbbf45892e31) | rakyll |
| 2026-12-09 | [install(cluster): warn and hint when Linux inotify limit is low (#849)](https://github.com/google/ax/commit/532be543bc4ad665b59aab5b0b292d5e5779b17c) | janetkuo |
| 2026-12-08 | [docs,examples: add an Antigravity quickstart (#843)](https://github.com/google/ax/commit/1356126d3b1050f4ecf594c8c8e9856ed487def2) | inardini |
| 2026-12-07 | [docs: unpin the install command and update for v0.4.0 (#840)](https://github.com/google/ax/commit/10cf9b0c675686b8af5061f0d9545a32b2648e23) | yongruilin |
| 2026-12-07 | [release: add cut-release.sh to vet and tag release branches (#836)](https://github.com/google/ax/commit/b3cb1cce3856b71025cc2212802bcd538ed865f2) | MushuEE |
| 2026-12-05 | [deploy: remove unused secrets ClusterRole for ax-server (#838)](https://github.com/google/ax/commit/7b734036acefdc844e6e7b49531ada52fb89e09a) | Jefftree |
| 2026-12-04 | [ci: add protect-release-branches and protect-tags rulesets (#835)](https://github.com/google/ax/commit/c9d92e242100551bb0464ef0ba66fe16d3cfc43b) | MushuEE |
| 2026-12-04 | [store, server: index tasks by Workspace and Gateway for delete checks…](https://github.com/google/ax/commit/ee3f5370a772da930d8d3a1d3fbdc0968e731164) | siyuanfoundation |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
