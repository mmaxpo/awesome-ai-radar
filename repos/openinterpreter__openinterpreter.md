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
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.5 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 4d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 6d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 22d ago</sub>

> **Open Interpreter 0.0.61**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Attest Linux Open Interpreter archives and their checksum manifest in the
> …

### [rust-v0.0.60](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.60) — Open Interpreter 0.0.60
<sub>2026-11-09 · 24d ago</sub>

> **Open Interpreter 0.0.60**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **App server**
> - Add one canonical file-backed managed Goal creation contract for an explicit
> …

### [rust-v0.0.59](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.59) — Open Interpreter 0.0.59
<sub>2026-11-04 · 29d ago</sub>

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
| 2026-12-03 | [Prepare Open Interpreter 0.0.69 release (#2024)](https://github.com/openinterpreter/openinterpreter/commit/f2974523e5b37dadcb98ea22fcf1c9b06cc06eb6) | interpreterwork-automation[bot] |
| 2026-12-02 | [fix(rollout): fail closed when state DB-only listing fails (#2023)](https://github.com/openinterpreter/openinterpreter/commit/8a5ddc41e6462c6bd9735f4e7730e22ff4a31bf7) | interpreterwork-automation[bot] |
| 2026-12-02 | [Prepare Open Interpreter 0.0.68 (#2022)](https://github.com/openinterpreter/openinterpreter/commit/42b0a374059242bf24f4902fcc27c89871e7acbb) | interpreterwork-automation[bot] |
| 2026-12-02 | [Fix caller-policy repair schema exports (#2021)](https://github.com/openinterpreter/openinterpreter/commit/83db5df909004a5322cbd808546bfc25fa55d6c0) | interpreterwork-automation[bot] |
| 2026-12-02 | [Prepare Open Interpreter 0.0.67 release (#2020)](https://github.com/openinterpreter/openinterpreter/commit/43fc9e108fdd3414522afdffb5a7af9e58a5edcc) | interpreterwork-automation[bot] |
| 2026-12-01 | [Merge pull request #2019 from openinterpreter/interpreterwork/oix-goa…](https://github.com/openinterpreter/openinterpreter/commit/6451a423923bd841800d27bdcad3d6025b638144) | interpreterwork-automation[bot] |
| 2026-12-01 | [Retry exact active Goals after transient server overload](https://github.com/openinterpreter/openinterpreter/commit/7a90e266beb1033dbff8cad8714de55290302820) | interpreterwork |
| 2026-12-01 | [Merge pull request #2018 from Dev-next-gen/fix/harness-edit-empty-old…](https://github.com/openinterpreter/openinterpreter/commit/1a82c138e1a1ae4756f8873d5bff5d14be307726) | interpreterwork-automation[bot] |
| 2026-11-30 | [fix(harness): reject an empty old_string on a non-empty file](https://github.com/openinterpreter/openinterpreter/commit/3a30c1068b52b3b878c8122bd58de32aa4cc47f0) | Dev-next-gen |
| 2026-11-28 | [Prepare Open Interpreter 0.0.66 release (#2016)](https://github.com/openinterpreter/openinterpreter/commit/c1723324cfd000481e3746b72d2d0143fab7ed25) | interpreterwork-automation[bot] |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
