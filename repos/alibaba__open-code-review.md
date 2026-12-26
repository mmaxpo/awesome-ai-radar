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
| ⭐ **Stars** | 61.5k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [348](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.9 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.2](https://github.com/alibaba/open-code-review/releases/tag/v1.15.2)
<sub>2026-12-25 · today</sub>

> **🚀 Features**
> - feat(config): allow unsetting LLM and provider request overrides (#2459)
> - feat(dsh): add a DeepSeek Harness bundle with OCR health checks (#2218)
> - feat(llm): make SDK retry limit configurable (#1120)
> - feat(llm): add Claude Opus 5.6 and Sonnet 5.6 to model suggestions (#2437)
> **🐛 Bug Fixes**
> …

### [v1.15.1](https://github.com/alibaba/open-code-review/releases/tag/v1.15.1)
<sub>2026-12-23 · 2d ago</sub>

> **🚀 Features**
> - feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)
> **🐛 Bug Fixes**
> - fix(scan): release the session after setup errors (#2238)
> - fix(ci): select Go jobs by path for Markdown and skill changes (#2418)
> - fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr review (#2329)
> …

### [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)
<sub>2026-12-22 · 3d ago</sub>

> **🐛 Bug Fixes**
> - fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)
> - fix(examples): pin Node 24 on Debian Trixie to meet the Git version requirement (#2220)
> **📖 Documentation**
> - docs(cli): clarify how --background-file resolves relative paths (#2261)
> - docs(npm): clarify cached hints when updates are disabled (#2262)
> …

### [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17)
<sub>2026-12-21 · 5d ago</sub>

> **🐛 Bug Fixes**
> - fix(pages): restore homepage rendering and catch blank production builds (#2380)
> **📖 Documentation**
> - docs(review): correct the default exclude list and test it against the json (#1541)
> - docs(i18n): add Indonesian integrations and troubleshooting guides (#2323)
> **Other Changes**
> …

### [v1.14.16](https://github.com/alibaba/open-code-review/releases/tag/v1.14.16)
<sub>2026-12-19 · 6d ago</sub>

> **🚀 Features**
> - feat(agent): group review files using diff evidence and file relationships (#2316)
> **🐛 Bug Fixes**
> - fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.15...v1.14.16

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(session): avoid resolving findings during running reviews (#2430)](https://github.com/alibaba/open-code-review/commit/428089487c36fb6a6212076958ef53b389d25ff9) | RIYA1001 |
| 2026-12-25 | [fix(session): align the Windows file information buffer for summary c…](https://github.com/alibaba/open-code-review/commit/34ec8f6de71538073f11cd65c97cc8081ec9ccf7) | zsan425 |
| 2026-12-25 | [fix(review): recheck the token budget after waiting for a worker slot…](https://github.com/alibaba/open-code-review/commit/e5fa828b46402260be812065b284e84211358f4e) | zsan425 |
| 2026-12-25 | [feat(config): allow unsetting LLM and provider request overrides (#2459)](https://github.com/alibaba/open-code-review/commit/34f6eda725bd3eb32a703e9f43a393cd2affd764) | lizhengfeng101 |
| 2026-12-24 | [feat(dsh): add a DeepSeek Harness bundle with OCR health checks (#2218)](https://github.com/alibaba/open-code-review/commit/c11be7a982bf241a14957c265e4fdeb242b280e6) | iluv7 |
| 2026-12-24 | [feat(llm): make SDK retry limit configurable (#1120)](https://github.com/alibaba/open-code-review/commit/f9f7e1143c04e687d55e067c9219589834907d80) | gorquan |
| 2026-12-24 | [fix(ci): cancel outstanding checks when a PR is closed or merged (#2441)](https://github.com/alibaba/open-code-review/commit/49033af08d487c45ebbfeebf0566df84146e4b99) | lizhengfeng101 |
| 2026-12-24 | [ci(build): limit cross-compilation to two parallel jobs (#2439)](https://github.com/alibaba/open-code-review/commit/c46e4de3d729b4ae30c4d49db3f8234fe34876bc) | lizhengfeng101 |
| 2026-12-24 | [feat(llm): add Claude Opus 5.6 and Sonnet 5.6 to model suggestions (#…](https://github.com/alibaba/open-code-review/commit/b43abae4bd8be5fdf39858b191e3a17a6ec08a11) | Trainingcqy |
| 2026-12-24 | [fix(ci): cancel OCR reviews when a PR is closed or merged (#2435)](https://github.com/alibaba/open-code-review/commit/647728e4db12ec7b74e60d0a04622d416e5c8024) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
