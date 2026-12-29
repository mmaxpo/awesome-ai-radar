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
| ⭐ **Stars** | 62.3k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [336](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.5](https://github.com/alibaba/open-code-review/releases/tag/v1.15.5) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.5 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.5](https://github.com/alibaba/open-code-review/releases/tag/v1.15.5)
<sub>2026-12-29 · today</sub>

> **🐛 Bug Fixes**
> - fix(pages): improve docs navigation and search focus (#2528)
> - fix(analysis): trace analysis tool calls and the analysis run (#2524)
> - fix(pages): clamp search selection index when results are empty (#2433)
> - fix(tool): bound oversized lines in file_read_diff output (#1607)
> - fix(cli): preserve commit background when a ref also names a path (#2493)
> …

### [v1.15.4](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4)
<sub>2026-12-28 · yesterday</sub>

> **🚀 Features**
> - feat(agent): resolve review groups locally from file relationships and model suggestions (#2468)
> **🐛 Bug Fixes**
> - fix(tool): recover unwrapped code_comment submissions (#2471)
> - fix(plugins): resolve Cursor skills path from the plugin root (#2456)
> - fix(ci): cancel DSH checks and watch all workflow changes (#2473)
> …

### [v1.15.3](https://github.com/alibaba/open-code-review/releases/tag/v1.15.3)
<sub>2026-12-27 · 2d ago</sub>

> **🚀 Features**
> - feat(dsh): add OCR reviews and previews to DeepSeek Harness (#2466)
> **🐛 Bug Fixes**
> - fix(gitlab): support inclusive IoU for incremental comments (#2502)
> - fix(acp): accept review object encoded as a JSON string (#2504)
> - fix(session): match overlapping LLM responses to their requests (#2377)
> …

### [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2)
<sub>2026-12-25 · 3d ago</sub>

> **🚀 Features**
> - feat(config): allow unsetting LLM and provider request overrides (#2459)
> - feat(dsh): add a DeepSeek Harness bundle with OCR health checks (#2218)
> - feat(llm): make SDK retry limit configurable (#1120)
> - feat(llm): add Claude Opus 5.6 and Sonnet 5.6 to model suggestions (#2437)
> **🐛 Bug Fixes**
> …

### [v1.15.1](https://github.com/alibaba/open-code-review/releases/tag/v1.15.1)
<sub>2026-12-23 · 6d ago</sub>

> **🚀 Features**
> - feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)
> **🐛 Bug Fixes**
> - fix(scan): release the session after setup errors (#2238)
> - fix(ci): select Go jobs by path for Markdown and skill changes (#2418)
> - fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr review (#2329)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [refactor(review): share planning and streamline review and scan execu…](https://github.com/alibaba/open-code-review/commit/6b811e1eb01efb9dc5512e2c879af69ae5db1af3) | lizhengfeng101 |
| 2026-12-29 | [feat(agent): show rename paths and mode changes in review summaries (…](https://github.com/alibaba/open-code-review/commit/0bea475536b8252c37c8e5c0b96d7d0c98b4812d) | lizhengfeng101 |
| 2026-12-29 | [fix(scan): reject rooted paths before selecting files (#2492)](https://github.com/alibaba/open-code-review/commit/16ca10430d0ea2a283326e67af4ff7ee0ba1c718) | Renakoni |
| 2026-12-29 | [fix(scan): skip empty files instead of reviewing them (#2455)](https://github.com/alibaba/open-code-review/commit/3f4aa811ee5e45f544d6c6e2ebda48d7f0212947) | yan-debuger |
| 2026-12-29 | [docs(pages): streamline the developer guide and update localized setu…](https://github.com/alibaba/open-code-review/commit/2489bc07f5bf5055f0497f09187f6d306f07f94b) | lizhengfeng101 |
| 2026-12-29 | [test(session): cover successful tool duration recording (#2532)](https://github.com/alibaba/open-code-review/commit/7d2d83126aeaca2fab64444148f0331bc76cd9fe) | zyiyi-dev |
| 2026-12-29 | [fix(session): retain elapsed time for successful synchronous tool cal…](https://github.com/alibaba/open-code-review/commit/ddb9ff6b536a27c0f121ff3e9a82cb048b734aee) | foolcz |
| 2026-12-29 | [fix(pages): improve docs navigation and search focus (#2528)](https://github.com/alibaba/open-code-review/commit/fcc59d0f86d7ea7249d9678eb3efa71327c42576) | lizhengfeng101 |
| 2026-12-28 | [docs(pages): redesign documentation around user workflows (#2527)](https://github.com/alibaba/open-code-review/commit/e4d87a0e40fe40fe2eb636997ea238ca68c2fadc) | lizhengfeng101 |
| 2026-12-28 | [fix(analysis): trace analysis tool calls and the analysis run (#2524)](https://github.com/alibaba/open-code-review/commit/7fb0ca8c2b14008e3dc7c7ee7cd455ad980f206e) | sisantaChhatoi |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
