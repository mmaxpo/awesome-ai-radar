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
| ⭐ **Stars** | 21.0k |
| 🍴 **Forks** | 340 |
| 🐞 **Open issues + PRs** | [209](https://github.com/experientiallabs/experiential/issues) |
| 💻 **Languages** | Python 85% · Rust 12% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-06-24 |
| 📦 **Latest release** | [exp-code-v0.1.14](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.14) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 118.2 MB |
| 🌐 **Website** | https://experientiallabs.ai |

## 📦 Recent releases

### [exp-code-v0.1.14](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.14) — exp-code 0.1.14
<sub>2026-12-02 · 2d ago</sub>

> exp-code 0.1.14: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.269](https://github.com/experientiallabs/experiential/releases/tag/v0.7.269) — experiential 0.7.269
<sub>2026-11-30 · 3d ago</sub>

> Consented guardrail-blocked requests can now retain input-only capture evidence. Withheld provider responses, reasoning, tool calls, logprobs and relay output remain sealed after a refusal commits.
> Classifier records preserve every question score, threshold, aggregation rule, configuration digest and committed decision. Hosts continue to own storage through the classification callback.
> This release pairs `experiential==0.7.269` with `exp-gateway-native==0.3.212`, preserves per-model prompt defaults, and includes the dependency audit fixes.
> Changes: https://github.com/experientiallabs/experiential/pull/1435

### [exp-code-v0.1.13](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.13) — exp-code 0.1.13
<sub>2026-11-28 · 5d ago</sub>

> exp-code 0.1.13: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

### [v0.7.265](https://github.com/experientiallabs/experiential/releases/tag/v0.7.265) — experiential 0.7.265
<sub>2026-11-28 · 5d ago</sub>

> User-only conversation context for moderation, with deterministic heuristic packing, context-aware cache identity, and consent-gated continuation of denied Responses turns. Existing timeouts and fail-open behavior remain unchanged.
> Includes exp-gateway-native 0.3.209. Denial/refusal retention failures preserve the original response and do not advertise an unavailable continuation receipt.
> Validation: all final-head CI passed, including gateway tests, latency checks, dependency audit, and Linux/macOS/Windows packaging. Codex and Cursor reviewed commit 800acac579077c7b1c86c61a1e33c5698035e562 with no unresolved findings. Merged in #1455.
> Dependency note: exp-mitmproxy 12.2.3.post5 updates Tornado. Two existing Transformers advisory exceptions in the optional SFT dependency are temporarily accepted by the owner through 2026-12-05; those vulnerabilities are not remediated by this release.

### [exp-code-v0.1.12](https://github.com/experientiallabs/experiential/releases/tag/exp-code-v0.1.12) — exp-code 0.1.12
<sub>2026-11-28 · 6d ago</sub>

> exp-code 0.1.12: the open-source coding and cowork agent (agent/). The sandbox runner is attached as one self-contained file with its sha256.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [release: 0.7.273 (native 0.3.215) (#1519)](https://github.com/experientiallabs/experiential/commit/aa5b8a617e4b7f7a91b6665f38b9419f14b1e2d6) | SilenNaihin |
| 2026-12-03 | [gateway: hand capture destinations content-free record facts beside t…](https://github.com/experientiallabs/experiential/commit/e95a9799ab2692dd8e6a6dfb8a59915efeae8ba1) | SilenNaihin |
| 2026-12-03 | [gateway: host provider labels on x-gateway-provider, opt-out for x-ga…](https://github.com/experientiallabs/experiential/commit/f5eb93177bfb1c89e629e67bf22f4646e6164ddd) | SilenNaihin |
| 2026-12-03 | [gateway: stamp host response extensions natively on finished completi…](https://github.com/experientiallabs/experiential/commit/4a26b7ff1c70565c7ad7ba3497e3d2d5cc6c5edb) | SilenNaihin |
| 2026-12-03 | [gateway: say why session recovery kept a warm fallback over a preferr…](https://github.com/experientiallabs/experiential/commit/3a304010e01393b6c5d3140bd243f8c9f52a184a) | SilenNaihin |
| 2026-12-02 | [providers: let a Bedrock rung declare where it accepts cachePoint blo…](https://github.com/experientiallabs/experiential/commit/975ad5d162c16f0023e5eaaad82c39364ec98e1d) | SilenNaihin |
| 2026-12-02 | [release: 0.7.272 (native 0.3.214 unchanged) (#1516)](https://github.com/experientiallabs/experiential/commit/811bd78af65a0e909d5b3eece293a13adadd2f5b) | SilenNaihin |
| 2026-12-02 | [providers: replay Bedrock tool history as text when the request sends…](https://github.com/experientiallabs/experiential/commit/285a3fe06ebf048e8a08ceb8c914c90d9bf8a598) | SilenNaihin |
| 2026-12-02 | [exp-code 0.1.14: harness User-Agent, free :free models in /model, fre…](https://github.com/experientiallabs/experiential/commit/adb506eeb6886ad6ac0b21cb3b48cc06bbeda657) | SilenNaihin |
| 2026-12-02 | [exp-code: mark <slug>:free models free in /model and show free value …](https://github.com/experientiallabs/experiential/commit/7a2a7ad98c0363733d7c851766fd98191e469fe1) | SilenNaihin |

[See all commits ↗](https://github.com/experientiallabs/experiential/commits)

## ⬇️ Get it

```bash
git clone https://github.com/experientiallabs/experiential.git
```
