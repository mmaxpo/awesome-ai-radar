# openinterpreter/openinterpreter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openinterpreter/openinterpreter)

> A coding agent for open models like Kimi K3.1 and GLM 5.3

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | LLM that runs code on your computer to do tasks |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 69.0k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [32](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 97% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 304.6 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 3d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 5d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 20d ago</sub>

> **Open Interpreter 0.0.61**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Attest Linux Open Interpreter archives and their checksum manifest in the
> …

### [rust-v0.0.60](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.60) — Open Interpreter 0.0.60
<sub>2026-11-09 · 22d ago</sub>

> **Open Interpreter 0.0.60**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **App server**
> - Add one canonical file-backed managed Goal creation contract for an explicit
> …

### [rust-v0.0.59](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.59) — Open Interpreter 0.0.59
<sub>2026-11-04 · 27d ago</sub>

> **Open Interpreter 0.0.59**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **App server**
> - Add owner-bound, read-only background-terminal status with bounded terminal
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Merge pull request #2019 from openinterpreter/interpreterwork/oix-goa…](https://github.com/openinterpreter/openinterpreter/commit/6451a423923bd841800d27bdcad3d6025b638144) | interpreterwork-automation[bot] |
| 2026-12-01 | [Retry exact active Goals after transient server overload](https://github.com/openinterpreter/openinterpreter/commit/7a90e266beb1033dbff8cad8714de55290302820) | interpreterwork |
| 2026-12-01 | [Merge pull request #2018 from Dev-next-gen/fix/harness-edit-empty-old…](https://github.com/openinterpreter/openinterpreter/commit/1a82c138e1a1ae4756f8873d5bff5d14be307726) | interpreterwork-automation[bot] |
| 2026-11-30 | [fix(harness): reject an empty old_string on a non-empty file](https://github.com/openinterpreter/openinterpreter/commit/3a30c1068b52b3b878c8122bd58de32aa4cc47f0) | Dev-next-gen |
| 2026-11-28 | [Prepare Open Interpreter 0.0.66 release (#2016)](https://github.com/openinterpreter/openinterpreter/commit/c1723324cfd000481e3746b72d2d0143fab7ed25) | interpreterwork-automation[bot] |
| 2026-11-28 | [Merge pull request #2009 from openinterpreter/interpreterwork/oix-gem…](https://github.com/openinterpreter/openinterpreter/commit/f56d70985470ddddbd194c73d69c1c7a81e95218) | interpreterwork-automation[bot] |
| 2026-11-28 | [Merge protected main into Gemini compatibility candidate](https://github.com/openinterpreter/openinterpreter/commit/8eac39c15d52e857ee7b36f5edc5c9b0fbf4d393) | interpreterwork |
| 2026-11-28 | [Merge pull request #2013 from openinterpreter/interpreterwork/oix-rel…](https://github.com/openinterpreter/openinterpreter/commit/83ed9d14c2f661707f1e063db68cbce0e2c4d62a) | interpreterwork-automation[bot] |
| 2026-11-28 | [Allow release builds more time to finish](https://github.com/openinterpreter/openinterpreter/commit/3b8177d200ed963c0cb61ba402e1006dfb2e2967) | interpreterwork |
| 2026-11-28 | [Merge pull request #2012 from openinterpreter/interpreterwork/oix-rel…](https://github.com/openinterpreter/openinterpreter/commit/a2b16df266634ad326d8acb453effbc0a1f37e12) | interpreterwork-automation[bot] |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
