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
| ⭐ **Stars** | 21.4k |
| 🍴 **Forks** | 346 |
| 🐞 **Open issues + PRs** | [209](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 84% · Rust 12% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-v0.1.15](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.15) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.6 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [exp-code-v0.1.15](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.15) — exp-code 0.1.15
<sub>2026-12-04 · yesterday</sub>

> exp-code 0.1.15: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.14](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.14) — exp-code 0.1.14
<sub>2026-12-02 · 4d ago</sub>

> exp-code 0.1.14: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.269](https://github.com/experientiallabs/experiential/releases/tag/v0.7.269) — experiential 0.7.269
<sub>2026-11-30 · 5d ago</sub>

> Consented guardrail-blocked requests can now retain input-only capture evidence. Withheld provider responses, reasoning, tool calls, logprobs and relay output remain sealed after a refusal commits.
> Classifier records preserve every question score, threshold, aggregation rule, configuration digest and committed decision. Hosts continue to own storage through the classification callback.
> This release pairs `experiential==0.7.269` with `exp-gateway-native==0.3.212`, preserves per-model prompt defaults, and includes the dependency audit fixes.
> Changes: https://github.com/experientiallabs/experiential/pull/1435

### [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — exp-code 0.1.13
<sub>2026-11-28 · 7d ago</sub>

> exp-code 0.1.13: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.265](https://github.com/experientiallabs/experiential/releases/tag/v0.7.265) — experiential 0.7.265
<sub>2026-11-28 · 7d ago</sub>

> User-only conversation context for moderation, with deterministic heuristic packing, context-aware cache identity, and consent-gated continuation of denied Responses turns. Existing timeouts and fail-open behavior remain unchanged.
> Includes exp-gateway-native 0.3.209. Denial/refusal retention failures preserve the original response and do not advertise an unavailable continuation receipt.
> Validation: all final-head CI passed, including gateway tests, latency checks, dependency audit, and Linux/macOS/Windows packaging. Codex and Cursor reviewed commit 800acac579077c7b1c86c61a1e33c5698035e562 with no unresolved findings. Merged in #1455.
> Dependency note: exp-mitmproxy 12.2.3.post5 updates Tornado. Two existing Transformers advisory exceptions in the optional SFT dependency are temporarily accepted by the owner through 2026-12-05; those vulnerabilities are not remediated by this release.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Merge pull request #1533 from experientiallabs/codex/fix-dependency-a…](https://github.com/experientiallabs/experiential/commit/e6c925b975e0f783571307c7d57489110b004bdc) | kfallah |
| 2026-12-06 | [Keep dependency regression imports at module scope](https://github.com/experientiallabs/experiential/commit/f4b5a5c935cef9ab812772f094334bab62783b83) | kfallah |
| 2026-12-06 | [Merge pull request #1534 from experientiallabs/codex/exp-code-security](https://github.com/experientiallabs/experiential/commit/3abe3a5afdc702908d293d2a056ef8a4c39523f8) | kfallah |
| 2026-12-06 | [Pin the source-verified custom-generation security fix](https://github.com/experientiallabs/experiential/commit/29dca486bf9276917f908df0aafe6472ae00b5ab) | kfallah |
| 2026-12-06 | [Limit desktop model links to copy-only action](https://github.com/experientiallabs/experiential/commit/18b7289c81ef347a05274941e4cd99aaceb0816d) | kfallah |
| 2026-12-06 | [Isolate portable SFT dependency coverage from Unix-only imports](https://github.com/experientiallabs/experiential/commit/3cb9f149009400cd799fbb52f6c60785c63227ce) | kfallah |
| 2026-12-06 | [Merge pull request #1512 from experientiallabs/codex/exp-code-desktop…](https://github.com/experientiallabs/experiential/commit/cd377b7546121bba68c094abe02f73a9fa35b16a) | kfallah |
| 2026-12-06 | [Merge pull request #1510 from experientiallabs/codex/exp-code-desktop…](https://github.com/experientiallabs/experiential/commit/0d003f8959075d715987fa45d9355532cfa03c59) | kfallah |
| 2026-12-06 | [Fix audited dependencies and retain native lease ownership](https://github.com/experientiallabs/experiential/commit/c00d3ad8f201d264dd42d5920f4bef903564884c) | kfallah |
| 2026-12-06 | [Move EXP Code desktop below Getting Started](https://github.com/experientiallabs/experiential/commit/ed588c1df16d6f3020bf05ad2332c1642c5b100f) | kfallah |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
