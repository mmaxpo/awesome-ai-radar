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
| 🍴 **Forks** | 832 |
| 🐞 **Open issues + PRs** | [86](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 90% · Shell 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1) — 2026-09-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.2 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 8d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 13d ago</sub>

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

### [v0.2.3](https://github.com/google/ax/releases/tag/v0.2.3)
<sub>2026-08-13 · 3mo ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(build): use Go 1.27.4 and run govulncheck in CI (#828)](https://github.com/google/ax/commit/9a59797c23ba3c05b48af401508cc9804b7618a0) | yongruilin |
| 2026-12-03 | [cli, docs: support HTTP and HTTPS URLs in ax apply (#821)](https://github.com/google/ax/commit/72362774bfc3e19d45bfe28cbbd29b37bd6e939c) | Jefftree |
| 2026-12-03 | [api: allow credential injection on http gateway rules (#825)](https://github.com/google/ax/commit/1bd6bba5065d506acf2e70fe586d00d6916950ba) | yongruilin |
| 2026-12-02 | [ci, release: verify install.sh and published release installs (#807)](https://github.com/google/ax/commit/912e6905b3bb3dd69f2ec4a7260d988cba400f0c) | Jefftree |
| 2026-12-02 | [api: move the remaining hand-written checks to k8s declarative valida…](https://github.com/google/ax/commit/50bc1d45b31e161a57465e62c217cb15b4d6a3f1) | yongruilin |
| 2026-12-02 | [fix(server): fail suspend and resume when a task's actor is gone (#817)](https://github.com/google/ax/commit/e5395b825bd9a3f2a5530784236e8ee576b91214) | yongruilin |
| 2026-12-01 | [ci: run hero demo daily on main (#819)](https://github.com/google/ax/commit/7fc39f7bf8fd86ae944550984b1f8bbbd970cdf5) | Jefftree |
| 2026-12-01 | [hack/hero-demo: drop Studio check, verify starter tests, and fail on …](https://github.com/google/ax/commit/eeb6e7088db08ff9ce8141ff691102f6457f2d20) | Jefftree |
| 2026-12-01 | [ci: bump actions/checkout and actions/setup-go to Node 24 releases (#…](https://github.com/google/ax/commit/c11e5317bfe24528d55eec923b23776c4b221b3a) | Jefftree |
| 2026-12-01 | [hack/hero-demo: bump starter image to agy-cli v0.0.0-rc.5 (#813)](https://github.com/google/ax/commit/eecc5611f6e4dd171d93f2ef10afad3b51c24512) | Jefftree |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
