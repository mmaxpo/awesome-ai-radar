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
| ⭐ **Stars** | 60.2k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [303](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 70% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.1](https://github.com/alibaba/open-code-review/releases/tag/v1.15.1) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.4 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.1](https://github.com/alibaba/open-code-review/releases/tag/v1.15.1)
<sub>2026-12-23 · today</sub>

> **🚀 Features**
> - feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)
> **🐛 Bug Fixes**
> - fix(scan): release the session after setup errors (#2238)
> - fix(ci): select Go jobs by path for Markdown and skill changes (#2418)
> - fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr review (#2329)
> …

### [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)
<sub>2026-12-22 · today</sub>

> **🐛 Bug Fixes**
> - fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)
> - fix(examples): pin Node 24 on Debian Trixie to meet the Git version requirement (#2220)
> **📖 Documentation**
> - docs(cli): clarify how --background-file resolves relative paths (#2261)
> - docs(npm): clarify cached hints when updates are disabled (#2262)
> …

### [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17)
<sub>2026-12-21 · 2d ago</sub>

> **🐛 Bug Fixes**
> - fix(pages): restore homepage rendering and catch blank production builds (#2380)
> **📖 Documentation**
> - docs(review): correct the default exclude list and test it against the json (#1541)
> - docs(i18n): add Indonesian integrations and troubleshooting guides (#2323)
> **Other Changes**
> …

### [v1.14.16](https://github.com/alibaba/open-code-review/releases/tag/v1.14.16)
<sub>2026-12-19 · 3d ago</sub>

> **🚀 Features**
> - feat(agent): group review files using diff evidence and file relationships (#2316)
> **🐛 Bug Fixes**
> - fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.15...v1.14.16

### [v1.14.15](https://github.com/alibaba/open-code-review/releases/tag/v1.14.15)
<sub>2026-12-17 · 5d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): coerce string-typed line arguments in file_read (#1900)
> **📖 Documentation**
> - docs(readme): refresh and localize highlights screenshots (#2321)
> - docs(cli): clarify how to check for rejected comment submissions (#2320)
> - docs(i18n): add Indonesian review and diagnostics guides (#2315)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(scan): record the git branch in saved sessions (#2239)](https://github.com/alibaba/open-code-review/commit/a5f10efa1469f3e59fde8b6326e674a8eafb448c) | OUAO-FRANK |
| 2026-12-23 | [perf(review): discourage unnecessary searches after the evidence chec…](https://github.com/alibaba/open-code-review/commit/a4057fb8d401866eeb54b7317802fcff27d78b5c) | lizhengfeng101 |
| 2026-12-23 | [fix(scan): release the session after setup errors (#2238)](https://github.com/alibaba/open-code-review/commit/e4233f0b62d6431558215530eebea8d4f1f16a05) | OUAO-FRANK |
| 2026-12-23 | [fix(ci): select Go jobs by path for Markdown and skill changes (#2418)](https://github.com/alibaba/open-code-review/commit/873bf21a776122a541f01a6cd0df4156225b99f0) | lizhengfeng101 |
| 2026-12-23 | [docs(benchmark): disclose judge models and settings by AACR-Bench edi…](https://github.com/alibaba/open-code-review/commit/0b47afac16f34fa70618dcedde39d0a92c4f1557) | lizhengfeng101 |
| 2026-12-23 | [docs(skill): add GitHub PR range-mode steps to open-code-review-deleg…](https://github.com/alibaba/open-code-review/commit/6cce52f5a2905cf697864aef80c86d2c0986faf9) | iannini25 |
| 2026-12-23 | [fix(skill): report OCR_HOME PR refusal instead of redirecting to ocr …](https://github.com/alibaba/open-code-review/commit/9407844d4702e035f59ae0d53e9cb9373cdbbe4f) | LuckVd |
| 2026-12-23 | [fix(review): make --max-tools a cap instead of a floor (#1687)](https://github.com/alibaba/open-code-review/commit/36bd495610f2a196188eea45d58379fecfb32025) | abhisheksharma2411 |
| 2026-12-23 | [feat(telemetry): honour OTEL_METRICS_EXPORTER=none (#2121)](https://github.com/alibaba/open-code-review/commit/255ba08a5091323da534191758cea8881d8a4dc5) | Moep90 |
| 2026-12-22 | [perf(review): reassess evidence after three code search rounds (#2398)](https://github.com/alibaba/open-code-review/commit/b4f617a60f22ba6f158e41b7a3884681cac18ce0) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
