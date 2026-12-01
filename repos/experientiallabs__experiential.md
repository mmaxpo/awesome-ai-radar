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
| ⭐ **Stars** | 20.3k |
| 🍴 **Forks** | 336 |
| 🐞 **Open issues + PRs** | [209](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 85% · Rust 12% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [v0.7.269](https://github.com/experientiallabs/experiential/releases/tag/v0.7.269) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.8 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [v0.7.269](https://github.com/experientiallabs/experiential/releases/tag/v0.7.269) — experiential 0.7.269
<sub>2026-11-30 · yesterday</sub>

> Consented guardrail-blocked requests can now retain input-only capture evidence. Withheld provider responses, reasoning, tool calls, logprobs and relay output remain sealed after a refusal commits.
> Classifier records preserve every question score, threshold, aggregation rule, configuration digest and committed decision. Hosts continue to own storage through the classification callback.
> This release pairs `experiential==0.7.269` with `exp-gateway-native==0.3.212`, preserves per-model prompt defaults, and includes the dependency audit fixes.
> Changes: https://github.com/experientiallabs/experiential/pull/1435

### [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — exp-code 0.1.13
<sub>2026-11-28 · 3d ago</sub>

> exp-code 0.1.13: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.265](https://github.com/experientiallabs/experiential/releases/tag/v0.7.265) — experiential 0.7.265
<sub>2026-11-28 · 3d ago</sub>

> User-only conversation context for moderation, with deterministic heuristic packing, context-aware cache identity, and consent-gated continuation of denied Responses turns. Existing timeouts and fail-open behavior remain unchanged.
> Includes exp-gateway-native 0.3.209. Denial/refusal retention failures preserve the original response and do not advertise an unavailable continuation receipt.
> Validation: all final-head CI passed, including gateway tests, latency checks, dependency audit, and Linux/macOS/Windows packaging. Codex and Cursor reviewed commit 800acac579077c7b1c86c61a1e33c5698035e562 with no unresolved findings. Merged in #1455.
> Dependency note: exp-mitmproxy 12.2.3.post5 updates Tornado. Two existing Transformers advisory exceptions in the optional SFT dependency are temporarily accepted by the owner through 2026-12-05; those vulnerabilities are not remediated by this release.

### [exp-code-v0.1.12](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.12) — exp-code 0.1.12
<sub>2026-11-28 · 3d ago</sub>

> exp-code 0.1.12: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.11](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.11) — exp-code 0.1.11
<sub>2026-11-28 · 3d ago</sub>

> exp-code 0.1.11: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [release: 0.7.271 (native 0.3.214) (#1509)](https://github.com/experientiallabs/experiential/commit/423faa80f54b8ac7809906fbd2293a04f7828492) | SilenNaihin |
| 2026-12-01 | [gateway: close strict schemas in the OpenAI Responses payload only (#…](https://github.com/experientiallabs/experiential/commit/db2336a18c0a35a87398f7628daef51df3d12fbc) | SilenNaihin |
| 2026-12-01 | [gateway: an unknown-argument 400 on a path the gateway never sent fai…](https://github.com/experientiallabs/experiential/commit/812281c5218c2849632ad4c3206748083ae24d96) | SilenNaihin |
| 2026-12-01 | [exp-code identifies as exp-code: its own User-Agent, classified as ex…](https://github.com/experientiallabs/experiential/commit/45c4ab43c66cddaa28925f06675b7e2c29ca4177) | SilenNaihin |
| 2026-12-01 | [gateway: Deepgram audio provider for /v1/audio/speech and /v1/audio/t…](https://github.com/experientiallabs/experiential/commit/0c1f1c257e9b5b27d8eb3ec6bc4c204f88a4737c) | SilenNaihin |
| 2026-11-30 | [Capture consented blocked input and preserve exact classification evi…](https://github.com/experientiallabs/experiential/commit/d705662f1e44b0db624f97d472d25d947e2494a2) | kfallah |
| 2026-11-30 | [Apply per-model default system prompts before inference and token cou…](https://github.com/experientiallabs/experiential/commit/1c5927419193e7b9c6ea79e7610d9fa4709d422c) | kfallah |
| 2026-11-29 | [release: 0.7.267 (native 0.3.211) (#1502)](https://github.com/experientiallabs/experiential/commit/e16c155ccb1e28f5f535cb9de86f59195721a9fd) | SilenNaihin |
| 2026-11-29 | [gateway: DSML markup cut by the output budget settles Incomplete, not…](https://github.com/experientiallabs/experiential/commit/1a9966ddc2ebf506e142562611ae2536f0cd9536) | SilenNaihin |
| 2026-11-29 | [release: 0.7.266 (native 0.3.210) (#1500)](https://github.com/experientiallabs/experiential/commit/97e7e9d90428f72d64557b694d05596b0bb65351) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
