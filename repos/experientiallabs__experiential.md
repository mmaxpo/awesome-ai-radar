# experientiallabs/experiential

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/experientiallabs/experiential)

> Experiential is the open source, zero markup gateway for BYOK, self-hosted and 1000+ marketplace models. It learns from your traffic to cut costs, recommend better models, and train a specialized model you own.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Gateway and router for agent workflows |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 19.9k |
| 🍴 **Forks** | 335 |
| 🐞 **Open issues + PRs** | [207](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 85% · Rust 12% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.4 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — exp-code 0.1.13
<sub>2026-11-28 · today</sub>

> exp-code 0.1.13: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.265](https://github.com/experientiallabs/experiential/releases/tag/v0.7.265) — experiential 0.7.265
<sub>2026-11-28 · today</sub>

> User-only conversation context for moderation, with deterministic heuristic packing, context-aware cache identity, and consent-gated continuation of denied Responses turns. Existing timeouts and fail-open behavior remain unchanged.
> Includes exp-gateway-native 0.3.209. Denial/refusal retention failures preserve the original response and do not advertise an unavailable continuation receipt.
> Validation: all final-head CI passed, including gateway tests, latency checks, dependency audit, and Linux/macOS/Windows packaging. Codex and Cursor reviewed commit 800acac579077c7b1c86c61a1e33c5698035e562 with no unresolved findings. Merged in #1455.
> Dependency note: exp-mitmproxy 12.2.3.post5 updates Tornado. Two existing Transformers advisory exceptions in the optional SFT dependency are temporarily accepted by the owner through 2026-12-05; those vulnerabilities are not remediated by this release.

### [exp-code-v0.1.12](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.12) — exp-code 0.1.12
<sub>2026-11-28 · yesterday</sub>

> exp-code 0.1.12: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.11](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.11) — exp-code 0.1.11
<sub>2026-11-28 · yesterday</sub>

> exp-code 0.1.11: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.10](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.10) — exp-code 0.1.10
<sub>2026-11-28 · yesterday</sub>

> exp-code 0.1.10: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [release: 0.7.266 (native 0.3.210) (#1500)](https://github.com/experientiallabs/experiential/commit/97e7e9d90428f72d64557b694d05596b0bb65351) | SilenNaihin |
| 2026-11-29 | [Serve a Chat-spelled reasoning_effort on Responses as reasoning.effor…](https://github.com/experientiallabs/experiential/commit/ffd2eb62a00b91055f14f37d3939c68ecb650ad9) | SilenNaihin |
| 2026-11-29 | [Let an explicit reasoning effort decide over a contradicting thinking…](https://github.com/experientiallabs/experiential/commit/6dadba435f87d6a99030057af4699c4a4b6b7a22) | SilenNaihin |
| 2026-11-28 | [exp-code 0.1.13: QA round fixes on top of 0.1.12 (#1483)](https://github.com/experientiallabs/experiential/commit/934d654a394005ddf3711500b8d1db160643547e) | SilenNaihin |
| 2026-11-28 | [exp-code: refuse what can only fail before any call: an unlisted EXP_…](https://github.com/experientiallabs/experiential/commit/f64e5eb6925e4e99d3e4362a7dd856dd36ee5917) | SilenNaihin |
| 2026-11-28 | [exp-code: never resend a reply that already streamed, and honor Retry…](https://github.com/experientiallabs/experiential/commit/9c8cde9489b6bd10b74bedb60b4ceb06ce048ec0) | SilenNaihin |
| 2026-11-28 | [gateway: a reasonless 4xx sentence fails over and is not relayed (nat…](https://github.com/experientiallabs/experiential/commit/2e0118298c6993b24cbd32e6f314e47b630a37bc) | SilenNaihin |
| 2026-11-28 | [Preserve user history for moderation and denied Responses continuatio…](https://github.com/experientiallabs/experiential/commit/dbd69766de4b44ac24cefd0fb2949256582ad53a) | kfallah |
| 2026-11-28 | [exp-code: one process per session, terminal restore on external SIGIN…](https://github.com/experientiallabs/experiential/commit/e5f7d56274d288b91e05e65ce903809565445676) | SilenNaihin |
| 2026-11-28 | [exp-code: say why a saved login cannot be used, and report login/logo…](https://github.com/experientiallabs/experiential/commit/064862fba8c3e1c3e805a85eb567a14e3140a056) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
