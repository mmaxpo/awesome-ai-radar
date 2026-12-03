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
| ⭐ **Stars** | 15.0k |
| 🍴 **Forks** | 829 |
| 🐞 **Open issues + PRs** | [86](https://github.com/google/ax/issues) |
| 💻 **Languages** | Go 90% · Shell 9% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-03-30 |
| 📦 **Latest release** | [v0.3.1](https://github.com/google/ax/releases/tag/v0.3.1) — 2026-09-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.2 MB |
| 🌐 **Website** | https://agentexecutor.io |

## 📦 Recent releases

### [v0.4.0-rc.2](https://github.com/google/ax/releases/tag/v0.4.0-rc.2) _(pre-release)_
<sub>2026-11-25 · 7d ago</sub>

> **Install**
> Requires [Agent Substrate](https://github.com/agent-substrate/substrate) `v1.0.0`; see [docs/installation.md](https://github.com/google/ax/blob/v0.4.0-rc.2/docs/installation.md).
> ```sh
> kubectl create namespace ax-system --dry-run=client -o yaml | kubectl apply -f -
> kubectl -n ax-system create secret generic ax-postgres --from-literal=password="$(openssl rand -hex 24)"
> kubectl apply -f https://github.com/google/ax/releases/download/v0.4.0-rc.2/postgres.yaml
> …

### [v0.4.0-rc.1](https://github.com/google/ax/releases/tag/v0.4.0-rc.1) _(pre-release)_
<sub>2026-11-20 · 12d ago</sub>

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
| 2026-12-02 | [ci, release: verify install.sh and published release installs (#807)](https://github.com/google/ax/commit/912e6905b3bb3dd69f2ec4a7260d988cba400f0c) | Jefftree |
| 2026-12-02 | [api: move the remaining hand-written checks to k8s declarative valida…](https://github.com/google/ax/commit/50bc1d45b31e161a57465e62c217cb15b4d6a3f1) | yongruilin |
| 2026-12-02 | [fix(server): fail suspend and resume when a task's actor is gone (#817)](https://github.com/google/ax/commit/e5395b825bd9a3f2a5530784236e8ee576b91214) | yongruilin |
| 2026-12-01 | [ci: run hero demo daily on main (#819)](https://github.com/google/ax/commit/7fc39f7bf8fd86ae944550984b1f8bbbd970cdf5) | Jefftree |
| 2026-12-01 | [hack/hero-demo: drop Studio check, verify starter tests, and fail on …](https://github.com/google/ax/commit/eeb6e7088db08ff9ce8141ff691102f6457f2d20) | Jefftree |
| 2026-12-01 | [ci: bump actions/checkout and actions/setup-go to Node 24 releases (#…](https://github.com/google/ax/commit/c11e5317bfe24528d55eec923b23776c4b221b3a) | Jefftree |
| 2026-12-01 | [hack/hero-demo: bump starter image to agy-cli v0.0.0-rc.5 (#813)](https://github.com/google/ax/commit/eecc5611f6e4dd171d93f2ef10afad3b51c24512) | Jefftree |
| 2026-12-01 | [runner: record launcher-done in a workspace owned by the task's user …](https://github.com/google/ax/commit/d8bda7948504ab6eda9a90526eebad70d28496d9) | siyuanfoundation |
| 2026-11-30 | [hack/hero-demo: run on stock macOS bash 3.2 (#810)](https://github.com/google/ax/commit/938dc1e8982ff2aa349db88033a9ff9bad6e91fe) | Jefftree |
| 2026-11-30 | [Remove AX_SESSION_FILE, introduce AX_SESSION_ID (#800)](https://github.com/google/ax/commit/8a2d50f55f43045d0eb0c6fbb5d5d34b91c38270) | rakyll |

[See all commits ↗](https://github.com/google/ax/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google/ax.git
```
