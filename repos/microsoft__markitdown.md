# microsoft/markitdown

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/microsoft/markitdown)

> Python tool for converting files and office documents to Markdown.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Convert files and web pages to Markdown for LLMs |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 199.7k |
| 🍴 **Forks** | 15.2k |
| 🐞 **Open issues + PRs** | [862](https://github.com/microsoft/markitdown/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `langchain` `openai` `autogen-extension` `autogen` `markdown` `microsoft-office` `pdf` |
| 🕒 **Last activity** | 2026-12-03 (yesterday) |
| 📅 **Created** | 2024-11-13 |
| 📦 **Latest release** | [v0.1.10](https://github.com/microsoft/markitdown/releases/tag/v0.1.10) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.0 MB |

## 📦 Recent releases

### [v0.1.10](https://github.com/microsoft/markitdown/releases/tag/v0.1.10) — Version 0.1.10
<sub>2026-12-03 · yesterday</sub>

> **What's Changed**
> * feat(doc-intel): expose models, features, query fields, and structured output by @chienyuanchang in https://github.com/microsoft/markitdown/pull/1913
> * Clarify hosted service requirements in README by @afourney in https://github.com/microsoft/markitdown/pull/2845
> * Explicitly set default SpeechRecognition endpoint by @afourney in https://github.com/microsoft/markitdown/pull/2846
> * fix: match ExifTool directories case-insensitively on Windows by @Yasser-Ameur in https://github.com/microsoft/markitdown/pull/2837
> * Add configurable archive expansion limits by @afourney in https://github.com/microsoft/markitdown/pull/2947
> …

### [v0.1.9](https://github.com/microsoft/markitdown/releases/tag/v0.1.9) — Version 0.1.9
<sub>2026-10-21 · 1mo ago</sub>

> **What's Changed**
> * increase chunk size from 512 bytes to 64 KB for HTTP response reading by @YasirAlibrahem in https://github.com/microsoft/markitdown/pull/1511
> * fix(wikipedia): accept mobile (m.wikipedia.org) URLs by @GopalGB in https://github.com/microsoft/markitdown/pull/1850
> * fix: handle None sys.stdout.encoding in CLI output by @octo-patch in https://github.com/microsoft/markitdown/pull/1656
> * Add language parameter for the audio transcription by @hchmch in https://github.com/microsoft/markitdown/pull/1295
> * Perf: Optimize non-seekable stream buffering using shutil.copyfileobj by @YasirAlibrahem in https://github.com/microsoft/markitdown/pull/1510
> …

### [v0.1.8](https://github.com/microsoft/markitdown/releases/tag/v0.1.8) — Version 0.1.8
<sub>2026-09-21 · 2mo ago</sub>

> This release rolls up dozens of small patches and bug fixes. For typical inputs and use cases, we expect outputs and behavior to remain largely unchanged from version 0.1.7.
> The markitdown-ocr plugin has also been refactored to simplify future maintenance.
> -----
> **What's Changed**
> * Mitigate UnicodeDecodeError due to wrong ASCII charset guess for long files by @fcatalan92 in https://github.com/microsoft/markitdown/pull/2360
> * fix: support extended content-disposition filenames by @cat0825 in https://github.com/microsoft/markitdown/pull/2045
> …

### [v0.1.8b2](https://github.com/microsoft/markitdown/releases/tag/v0.1.8b2) — Version 0.1.8b2 _(pre-release)_
<sub>2026-09-14 · 2mo ago</sub>

> **What's Changed**
> * Pin GitHub Actions to full-length commit SHAs by @danfiedler-msft in https://github.com/microsoft/markitdown/pull/2316
> * Mitigate UnicodeDecodeError due to wrong ASCII charset guess for long files by @fcatalan92 in https://github.com/microsoft/markitdown/pull/2360
> * fix: support extended content-disposition filenames by @cat0825 in https://github.com/microsoft/markitdown/pull/2045
> * fix: fall back to plain text when RSS item content triggers RecursionError by @shoemoney in https://github.com/microsoft/markitdown/pull/2333
> * fix(cli): allow Content Understanding conversion from stdin by @uczltw6 in https://github.com/microsoft/markitdown/pull/2318
> …

### [v0.1.8b1](https://github.com/microsoft/markitdown/releases/tag/v0.1.8b1) — Version 0.1.8b1 _(pre-release)_
<sub>2026-09-04 · 3mo ago</sub>

> This prerelease includes numerous small bug fixes. None adds new features or is expected to change output in typical cases. Nevertheless, the volume of changes warrants a cautious rollout.
> Please report any issues or regressions.
> **What's Changed**
> * Pin GitHub Actions to full-length commit SHAs by @danfiedler-msft in https://github.com/microsoft/markitdown/pull/2316
> * Mitigate UnicodeDecodeError due to wrong ASCII charset guess for long files by @fcatalan92 in https://github.com/microsoft/markitdown/pull/2360
> * fix: support extended content-disposition filenames by @cat0825 in https://github.com/microsoft/markitdown/pull/2045
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Bumped the mcp version. (#2958)](https://github.com/microsoft/markitdown/commit/06dd724d5ea980f03a25de87a02f5d25c68addd3) | afourney |
| 2026-12-02 | [Update the CU dep to >= 1.2.0b3 for YAML frontmatter (#2957)](https://github.com/microsoft/markitdown/commit/71e81487f3ee23ac68026153e58ee102cc9d1ab7) | afourney |
| 2026-12-02 | [Add configurable resource limits to PDF conversion (#2951)](https://github.com/microsoft/markitdown/commit/946451657e8d93bb1fa6dacea90cae47e6a083d3) | afourney |
| 2026-12-02 | [Cleanup and consolidate tests. (#2950)](https://github.com/microsoft/markitdown/commit/2b754d73edee2a26cca28f8cd2b7e6aef8da5e92) | afourney |
| 2026-12-02 | [Add configurable OCR image and PDF rendering limits (#2948)](https://github.com/microsoft/markitdown/commit/0e2273166dde97046edaa7e3226e1e967938dbef) | afourney |
| 2026-12-01 | [Add configurable archive expansion limits (#2947)](https://github.com/microsoft/markitdown/commit/34539c81911751f5118891b4b7958411f7ff2b9a) | afourney |
| 2026-11-07 | [fix: match ExifTool directories case-insensitively on Windows (#2837)](https://github.com/microsoft/markitdown/commit/ed178952a6672abdfd35b5f9e76a80b6cefc086e) | Yasser-Ameur |
| 2026-11-06 | [Override default SpeechRecognition endpoint (#2846)](https://github.com/microsoft/markitdown/commit/3ae4f03dd6a7fbf0420e0f29393f175e72f123fd) | afourney |
| 2026-11-06 | [Clarify hosted service requirements in README (#2845)](https://github.com/microsoft/markitdown/commit/1dccd8318c87c4ac9f1595102b3c11e53f6f8105) | afourney |
| 2026-10-22 | [feat(doc-intel): expose models, features, query fields, and structure…](https://github.com/microsoft/markitdown/commit/7482c092d9c0074a89803c9fdb63a969e7fe17fc) | chienyuanchang |

[See all commits ↗](https://github.com/microsoft/markitdown/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/markitdown.git
```
