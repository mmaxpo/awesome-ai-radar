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
| ⭐ **Stars** | 62.2k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [345](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.4](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.3 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.4](https://github.com/alibaba/open-code-review/releases/tag/v1.15.4)
<sub>2026-12-28 · today</sub>

> **🚀 Features**
> - feat(agent): resolve review groups locally from file relationships and model suggestions (#2468)
> **🐛 Bug Fixes**
> - fix(tool): recover unwrapped code_comment submissions (#2471)
> - fix(plugins): resolve Cursor skills path from the plugin root (#2456)
> - fix(ci): cancel DSH checks and watch all workflow changes (#2473)
> …

### [v1.15.3](https://github.com/alibaba/open-code-review/releases/tag/v1.15.3)
<sub>2026-12-27 · yesterday</sub>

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
<sub>2026-12-23 · 5d ago</sub>

> **🚀 Features**
> - feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)
> **🐛 Bug Fixes**
> - fix(scan): release the session after setup errors (#2238)
> - fix(ci): select Go jobs by path for Markdown and skill changes (#2418)
> - fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr review (#2329)
> …

### [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)
<sub>2026-12-22 · 6d ago</sub>

> **🐛 Bug Fixes**
> - fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)
> - fix(examples): pin Node 24 on Debian Trixie to meet the Git version requirement (#2220)
> **📖 Documentation**
> - docs(cli): clarify how --background-file resolves relative paths (#2261)
> - docs(npm): clarify cached hints when updates are disabled (#2262)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [docs(pages): redesign documentation around user workflows (#2527)](https://github.com/alibaba/open-code-review/commit/e4d87a0e40fe40fe2eb636997ea238ca68c2fadc) | lizhengfeng101 |
| 2026-12-28 | [fix(analysis): trace analysis tool calls and the analysis run (#2524)](https://github.com/alibaba/open-code-review/commit/7fb0ca8c2b14008e3dc7c7ee7cd455ad980f206e) | sisantaChhatoi |
| 2026-12-28 | [fix(pages): clamp search selection index when results are empty (#2433)](https://github.com/alibaba/open-code-review/commit/587982a2e1cca084bc5ce8204335990e73606359) | anshpratapsinghtomar02 |
| 2026-12-28 | [fix(tool): bound oversized lines in file_read_diff output (#1607)](https://github.com/alibaba/open-code-review/commit/45f33d918bc784f00020187563d830871895f5c1) | RerankerGuo |
| 2026-12-28 | [docs(pages): fix FAQ links to filtering rules in five locales (#2509)](https://github.com/alibaba/open-code-review/commit/4e30678ac36c7c238cea70d741470dc761f62a79) | wycoding |
| 2026-12-28 | [fix(cli): preserve commit background when a ref also names a path (#2…](https://github.com/alibaba/open-code-review/commit/bca2d784f99e7f96acaca8d09658d9112dd6fd6b) | Renakoni |
| 2026-12-28 | [docs(integration): link Copilot CLI (#2129)](https://github.com/alibaba/open-code-review/commit/594043f26c1066f29430c7cd3e9062fd016a70f3) | wu21-web |
| 2026-12-28 | [fix(acp): preserve tool calls in extra choices (#2052)](https://github.com/alibaba/open-code-review/commit/370ae395717a6984fe8d1e7754afd1d6188054a6) | chaojixinren |
| 2026-12-28 | [fix(tool): recover unwrapped code_comment submissions (#2471)](https://github.com/alibaba/open-code-review/commit/9339d320c27ba6713f70c3f220d14d8e9edb21fe) | lizhengfeng101 |
| 2026-12-28 | [fix(plugins): resolve Cursor skills path from the plugin root (#2456)](https://github.com/alibaba/open-code-review/commit/cdee9a7acaf3991fa5a8fda0e719509e39185bf5) | thejesh23 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
