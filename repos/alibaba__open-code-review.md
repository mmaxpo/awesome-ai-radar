# alibaba/open-code-review

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Alibaba's AI code-review CLI: LLM agent + deterministic checks, line-level comments, CI-ready |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 62.1k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [348](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.3](https://github.com/alibaba/open-code-review/releases/tag/v1.15.3) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.7 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.3](https://github.com/alibaba/open-code-review/releases/tag/v1.15.3)
<sub>2026-12-27 · today</sub>

> **🚀 Features**
> - feat(dsh): add OCR reviews and previews to DeepSeek Harness (#2466)
> **🐛 Bug Fixes**
> - fix(gitlab): support inclusive IoU for incremental comments (#2502)
> - fix(acp): accept review object encoded as a JSON string (#2504)
> - fix(session): match overlapping LLM responses to their requests (#2377)
> …

### [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2)
<sub>2026-12-25 · yesterday</sub>

> **🚀 Features**
> - feat(config): allow unsetting LLM and provider request overrides (#2459)
> - feat(dsh): add a DeepSeek Harness bundle with OCR health checks (#2218)
> - feat(llm): make SDK retry limit configurable (#1120)
> - feat(llm): add Claude Opus 5.6 and Sonnet 5.6 to model suggestions (#2437)
> **🐛 Bug Fixes**
> …

### [v1.15.1](https://github.com/alibaba/open-code-review/releases/tag/v1.15.1)
<sub>2026-12-23 · 3d ago</sub>

> **🚀 Features**
> - feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)
> **🐛 Bug Fixes**
> - fix(scan): release the session after setup errors (#2238)
> - fix(ci): select Go jobs by path for Markdown and skill changes (#2418)
> - fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr review (#2329)
> …

### [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)
<sub>2026-12-22 · 4d ago</sub>

> **🐛 Bug Fixes**
> - fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)
> - fix(examples): pin Node 24 on Debian Trixie to meet the Git version requirement (#2220)
> **📖 Documentation**
> - docs(cli): clarify how --background-file resolves relative paths (#2261)
> - docs(npm): clarify cached hints when updates are disabled (#2262)
> …

### [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17)
<sub>2026-12-21 · 6d ago</sub>

> **🐛 Bug Fixes**
> - fix(pages): restore homepage rendering and catch blank production builds (#2380)
> **📖 Documentation**
> - docs(review): correct the default exclude list and test it against the json (#1541)
> - docs(i18n): add Indonesian integrations and troubleshooting guides (#2323)
> **Other Changes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(scan): pass caller context to session branch lookup (#2425)](https://github.com/alibaba/open-code-review/commit/a2341f696a816c08ad55c31fec07fe29a4d3286f) | beiryu |
| 2026-12-27 | [fix(gitlab): support inclusive IoU for incremental comments (#2502)](https://github.com/alibaba/open-code-review/commit/6678704e617c22fdfd339dddf45b8a8d2fe8e99e) | ff66ccff |
| 2026-12-27 | [chore(pages): remove the unused WhySection and Font Awesome (#2496)](https://github.com/alibaba/open-code-review/commit/8cea9731111f005290ac47fd44c8f06951d51dc4) | sisantaChhatoi |
| 2026-12-27 | [fix(acp): accept review object encoded as a JSON string (#2504)](https://github.com/alibaba/open-code-review/commit/58ae94458b1e1587c64f32c68f269b867dc8aee7) | Beehtrix |
| 2026-12-27 | [feat(dsh): add OCR reviews and previews to DeepSeek Harness (#2466)](https://github.com/alibaba/open-code-review/commit/09d4261b9b9dd281754b5788e87b668e3f3749a7) | iluv7 |
| 2026-12-27 | [docs: add blank line around fenced code block in AGENTS.md (#2423)](https://github.com/alibaba/open-code-review/commit/28234b3646da3c9176e197c66e18c485e344ab1e) | GhaziTrueAlpha |
| 2026-12-27 | [fix(session): match overlapping LLM responses to their requests (#2377)](https://github.com/alibaba/open-code-review/commit/c5534e745c3a272d9578fcd5c276f85455949941) | Hanaroku152 |
| 2026-12-25 | [fix(session): avoid resolving findings during running reviews (#2430)](https://github.com/alibaba/open-code-review/commit/428089487c36fb6a6212076958ef53b389d25ff9) | RIYA1001 |
| 2026-12-25 | [fix(session): align the Windows file information buffer for summary c…](https://github.com/alibaba/open-code-review/commit/34ec8f6de71538073f11cd65c97cc8081ec9ccf7) | byzsan |
| 2026-12-25 | [fix(review): recheck the token budget after waiting for a worker slot…](https://github.com/alibaba/open-code-review/commit/e5fa828b46402260be812065b284e84211358f4e) | byzsan |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
