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
| ⭐ **Stars** | 21.3k |
| 🍴 **Forks** | 343 |
| 🐞 **Open issues + PRs** | [211](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 85% · Rust 12% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-v0.1.15](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.15) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.3 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [exp-code-v0.1.15](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.15) — exp-code 0.1.15
<sub>2026-12-04 · today</sub>

> exp-code 0.1.15: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [exp-code-v0.1.14](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.14) — exp-code 0.1.14
<sub>2026-12-02 · 3d ago</sub>

> exp-code 0.1.14: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.269](https://github.com/experientiallabs/experiential/releases/tag/v0.7.269) — experiential 0.7.269
<sub>2026-11-30 · 4d ago</sub>

> Consented guardrail-blocked requests can now retain input-only capture evidence. Withheld provider responses, reasoning, tool calls, logprobs and relay output remain sealed after a refusal commits.
> Classifier records preserve every question score, threshold, aggregation rule, configuration digest and committed decision. Hosts continue to own storage through the classification callback.
> This release pairs `experiential==0.7.269` with `exp-gateway-native==0.3.212`, preserves per-model prompt defaults, and includes the dependency audit fixes.
> Changes: https://github.com/experientiallabs/experiential/pull/1435

### [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — exp-code 0.1.13
<sub>2026-11-28 · 6d ago</sub>

> exp-code 0.1.13: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.265](https://github.com/experientiallabs/experiential/releases/tag/v0.7.265) — experiential 0.7.265
<sub>2026-11-28 · 6d ago</sub>

> User-only conversation context for moderation, with deterministic heuristic packing, context-aware cache identity, and consent-gated continuation of denied Responses turns. Existing timeouts and fail-open behavior remain unchanged.
> Includes exp-gateway-native 0.3.209. Denial/refusal retention failures preserve the original response and do not advertise an unavailable continuation receipt.
> Validation: all final-head CI passed, including gateway tests, latency checks, dependency audit, and Linux/macOS/Windows packaging. Codex and Cursor reviewed commit 800acac579077c7b1c86c61a1e33c5698035e562 with no unresolved findings. Merged in #1455.
> Dependency note: exp-mitmproxy 12.2.3.post5 updates Tornado. Two existing Transformers advisory exceptions in the optional SFT dependency are temporarily accepted by the owner through 2026-12-05; those vulnerabilities are not remediated by this release.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [release: 0.7.275 (native 0.3.215 unchanged) (#1531)](https://github.com/experientiallabs/experiential/commit/678df5daf21ed89a3892549145a81e050f09c26d) | SilenNaihin |
| 2026-12-05 | [Gateway: strict per-organization lane share (default off) (#1526)](https://github.com/experientiallabs/experiential/commit/ab74c3c8906b70d50e81fe486ce89724c5d409e2) | SilenNaihin |
| 2026-12-04 | [exp-code 0.1.15: media tools (image, speech, transcription, video) fo…](https://github.com/experientiallabs/experiential/commit/0e96109d77e6096f5af6e2e276ed33cbdf9790fb) | SilenNaihin |
| 2026-12-04 | [exp-code: media tools (image, edit, speech, transcription, video) ren…](https://github.com/experientiallabs/experiential/commit/78401a32a6d6c9112b7e2edc27ead37221069170) | SilenNaihin |
| 2026-12-04 | [release: 0.7.274 (native 0.3.215 unchanged) (#1527)](https://github.com/experientiallabs/experiential/commit/092d29b97e53c305d36272ff7664ea66fa030120) | SilenNaihin |
| 2026-12-04 | [Capture segments: shutdown drain covers sealing, budget the expiry co…](https://github.com/experientiallabs/experiential/commit/cabb7625ae841188dd1ce7080c9be7b70215e1b9) | SilenNaihin |
| 2026-12-04 | [Add gateway capture segments written to S3-compatible object storage …](https://github.com/experientiallabs/experiential/commit/b3bbaee9544a5b809952e57e73b8a423f422e6aa) | SilenNaihin |
| 2026-12-03 | [release: 0.7.273 (native 0.3.215) (#1519)](https://github.com/experientiallabs/experiential/commit/aa5b8a617e4b7f7a91b6665f38b9419f14b1e2d6) | SilenNaihin |
| 2026-12-03 | [gateway: hand capture destinations content-free record facts beside t…](https://github.com/experientiallabs/experiential/commit/e95a9799ab2692dd8e6a6dfb8a59915efeae8ba1) | SilenNaihin |
| 2026-12-03 | [gateway: host provider labels on x-gateway-provider, opt-out for x-ga…](https://github.com/experientiallabs/experiential/commit/f5eb93177bfb1c89e629e67bf22f4646e6164ddd) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
