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
| ⭐ **Stars** | 62.4k |
| 🍴 **Forks** | 4.9k |
| 🐞 **Open issues + PRs** | [347](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.6](https://github.com/alibaba/open-code-review/releases/tag/v1.15.6) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.3 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.6](https://github.com/alibaba/open-code-review/releases/tag/v1.15.6)
<sub>2026-12-30 · yesterday</sub>

> **🚀 Features**
> - feat(agent): show rename paths and mode changes in review summaries (#2538)
> **🐛 Bug Fixes**
> - fix(scan): reject rooted paths before selecting files (#2492)
> - fix(scan): skip empty files instead of reviewing them (#2455)
> - fix(session): retain elapsed time for successful synchronous tool calls (#2531)
> …

### [v1.15.5](https://github.com/alibaba/open-code-review/releases/tag/v1.15.5)
<sub>2026-12-29 · 2d ago</sub>

> **🐛 Bug Fixes**
> - fix(pages): improve docs navigation and search focus (#2528)
> - fix(analysis): trace analysis tool calls and the analysis run (#2524)
> - fix(pages): clamp search selection index when results are empty (#2433)
> - fix(tool): bound oversized lines in file_read_diff output (#1607)
> - fix(cli): preserve commit background when a ref also names a path (#2493)
> …

### [v1.15.4](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4)
<sub>2026-12-28 · 3d ago</sub>

> **🚀 Features**
> - feat(agent): resolve review groups locally from file relationships and model suggestions (#2468)
> **🐛 Bug Fixes**
> - fix(tool): recover unwrapped code_comment submissions (#2471)
> - fix(plugins): resolve Cursor skills path from the plugin root (#2456)
> - fix(ci): cancel DSH checks and watch all workflow changes (#2473)
> …

### [v1.15.3](https://github.com/alibaba/open-code-review/releases/tag/v1.15.3)
<sub>2026-12-27 · 4d ago</sub>

> **🚀 Features**
> - feat(dsh): add OCR reviews and previews to DeepSeek Harness (#2466)
> **🐛 Bug Fixes**
> - fix(gitlab): support inclusive IoU for incremental comments (#2502)
> - fix(acp): accept review object encoded as a JSON string (#2504)
> - fix(session): match overlapping LLM responses to their requests (#2377)
> …

### [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2)
<sub>2026-12-25 · 5d ago</sub>

> **🚀 Features**
> - feat(config): allow unsetting LLM and provider request overrides (#2459)
> - feat(dsh): add a DeepSeek Harness bundle with OCR health checks (#2218)
> - feat(llm): make SDK retry limit configurable (#1120)
> - feat(llm): add Claude Opus 5.6 and Sonnet 5.6 to model suggestions (#2437)
> **🐛 Bug Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [perf(viewer): reuse completed session summaries across listings (#2408)](https://github.com/alibaba/open-code-review/commit/1781368811e4f3f99ba2af81f01c6e144da7007b) | Hanaroku152 |
| 2026-12-31 | [perf(preview): skip per-file content reads during diff previews (#2555)](https://github.com/alibaba/open-code-review/commit/ee1d7acd1db8d7e7b98068d152a8d157281b1eba) | xiaochen-zhou |
| 2026-12-30 | [feat(pages): generate a shared provider catalog for all documentation…](https://github.com/alibaba/open-code-review/commit/34d4de49d02571a686dc661277767a4ca101bad4) | foolcz |
| 2026-12-30 | [fix(gerrit_ci): don't post LGTM summary on failed or partial review (…](https://github.com/alibaba/open-code-review/commit/7825c167a20482c38c2f16f8383a8ff1b9f84bee) | tanlei888 |
| 2026-12-30 | [fix(agent): skip diffs without a hunk instead of reviewing them (#2101)](https://github.com/alibaba/open-code-review/commit/9f43761505492093221db9496ea268b653d30165) | alex09x |
| 2026-12-29 | [refactor(review): share planning and streamline review and scan execu…](https://github.com/alibaba/open-code-review/commit/6b811e1eb01efb9dc5512e2c879af69ae5db1af3) | lizhengfeng101 |
| 2026-12-29 | [feat(agent): show rename paths and mode changes in review summaries (…](https://github.com/alibaba/open-code-review/commit/0bea475536b8252c37c8e5c0b96d7d0c98b4812d) | lizhengfeng101 |
| 2026-12-29 | [fix(scan): reject rooted paths before selecting files (#2492)](https://github.com/alibaba/open-code-review/commit/16ca10430d0ea2a283326e67af4ff7ee0ba1c718) | Renakoni |
| 2026-12-29 | [fix(scan): skip empty files instead of reviewing them (#2455)](https://github.com/alibaba/open-code-review/commit/3f4aa811ee5e45f544d6c6e2ebda48d7f0212947) | yan-debuger |
| 2026-12-29 | [docs(pages): streamline the developer guide and update localized setu…](https://github.com/alibaba/open-code-review/commit/2489bc07f5bf5055f0497f09187f6d306f07f94b) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
