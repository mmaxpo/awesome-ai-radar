# oomol-lab/pdf-craft

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/oomol-lab/pdf-craft)

> PDF craft can convert PDF files into various other formats. This project will focus on processing PDF files of scanned books.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Scanned PDFs to Markdown or EPUB |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 7.0k |
| 🍴 **Forks** | 518 |
| 🐞 **Open issues + PRs** | [9](https://github.com/oomol-lab/pdf-craft/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `document` `ocr` `pdf` `deepseek-ocr` `book-digitization` `deepseek-ocr-2` `document-processing` `ebook` `epub` `epub-translation` `markdown` `pdf-converter` `pdf-parser` `pdf-to-epub` `pdf-to-markdown` `pdf-translation` `python` `scanned-pdf` `text-extraction` `translation` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2025-02-12 |
| 📦 **Latest release** | [v2.7.1](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.7.1) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.2 MB |
| 🌐 **Website** | https://pdfcraft.ai |

## 📦 Recent releases

### [v2.7.1](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.7.1)
<sub>2026-12-12 · 19d ago</sub>

> **PDF Craft v2.7.1**
> PDF Craft 2.7.1 fixes a security issue in PDF write-back by removing local
> LaTeX compilation of untrusted inline formula text ([#677]).
> For vector inline formulas, install Node.js and configure the optional local
> MathJax backend. MathJax can render matrices and piecewise functions as vector
> PDF content. If the backend is unavailable or a formula fails to render,
> …

### [v2.7.0](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.7.0)
<sub>2026-12-01 · 1mo ago</sub>

> **PDF Craft v2.7.0**
> PDF Craft 2.7.0 adds two remote OCR backends for scanned PDFs, contributed by
> **[Caldalis](https://github.com/Caldalis)** and
> **[guo (@jadehare)](https://github.com/jadehare)**. Thank you both for bringing
> these services to the PDF Craft community!
> **New OCR backends**
> …

### [v2.6.7](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.6.7)
<sub>2026-10-28 · 2mo ago</sub>

> **PDF Craft v2.6.7**
> Restore incremental PDF extraction `on_body` / `on_footnote` delivery after the
> 2.6.6 regression. Closed page-processed paragraphs and footnotes arrive while OCR and
> later analysis are still running, without a duplicate replay at completion.
> Page refinement now runs as a bounded pipeline: JEV starts when its initial
> neighbor inputs are ready; the target LLM follows only that page's score. Neighbor
> …

### [v2.6.6](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.6.6)
<sub>2026-10-28 · 2mo ago</sub>

> **PDF Craft v2.6.6**
> PDF Craft 2.6.6 fixes concurrent PDF extraction, footnote OCR masks, XML fill
> whitespace recovery, and chapter consistency after refinement. Downstream content
> now comes from one finalized extraction result.
> **Migration from 2.6.5**
> - Extraction PAGE progress now uses stages **0–7** (`max_stage=7`). Update numeric
> …

### [v2.6.5](https://github.com/oomol-lab/pdf-craft/releases/tag/v2.6.5)
<sub>2026-10-26 · 2mo ago</sub>

> **PDF Craft v2.6.5**
> PDF Craft 2.6.5 adds translation-size previews and operation-scoped resource
> reports, so applications can inspect source words before execution and observed
> remote consumption after completion, failure or cancellation.
> - New `pcex_words_count` and `epub_words_count` read-only queries share the actual
>   translation pre-scan and source-word rules. Matching options produce the same
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [docs: link Windows, macOS, and iOS/iPadOS reader apps in READMEs (#685)](https://github.com/oomol-lab/pdf-craft/commit/bae21366cc828c7a379fad3d21039ab9f0e49963) | Cheerego7 |
| 2026-12-28 | [Keep XML translation context within its budget at exact inline bounda…](https://github.com/oomol-lab/pdf-craft/commit/790e886cad2e31e0ddca817064fd1c743ae81cea) | huarunkai |
| 2026-12-18 | [Preserve paragraph boundaries after quoted sentences (#681)](https://github.com/oomol-lab/pdf-craft/commit/9da42ede5ee1a98e68e817b8c771c7f25808214a) | Moskize91 |
| 2026-12-18 | [Fix quote entries in the paragraph stop flags (#680)](https://github.com/oomol-lab/pdf-craft/commit/d3c75a41cd5133f6c490c233836b897598ec1921) | Goldloli |
| 2026-12-12 | [Fix release workflow dependency setup (#679)](https://github.com/oomol-lab/pdf-craft/commit/61361fb74308ef8c0d3f9287b6952dc5feecc3d2) | Moskize91 |
| 2026-12-12 | [chore: prepare pdf-craft v2.7.1 (#678)](https://github.com/oomol-lab/pdf-craft/commit/4cf7c047b75323caa0f32828b94f07000733db11) | Moskize91 |
| 2026-12-12 | [Render inline PDF formulas with optional MathJax (#677)](https://github.com/oomol-lab/pdf-craft/commit/dc9a5d4a646231ae53c2eec359ea1a8bb3c2c45d) | Moskize91 |
| 2026-12-01 | [chore: prepare pdf-craft v2.7.0 (#675)](https://github.com/oomol-lab/pdf-craft/commit/fe3373250e3472f49cc7a74e95a48ccbdf833614) | Moskize91 |
| 2026-11-26 | [refactor: separate official DeepSeek OCR configuration and transport …](https://github.com/oomol-lab/pdf-craft/commit/177a9c2e0cc0dff02ddd874671bb21e1a5146c71) | Moskize91 |
| 2026-11-26 | [feat: 接入 DeepSeek 官方 OCR API (#673)](https://github.com/oomol-lab/pdf-craft/commit/fc9cb8ba23473a014e8a1fe5c4911d603eef56a5) | jadehare |

[See all commits ↗](https://github.com/oomol-lab/pdf-craft/commits)

## ⬇️ Get it

```bash
git clone https://github.com/oomol-lab/pdf-craft.git
```
