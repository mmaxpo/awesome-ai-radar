# docling-project/docling

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/docling-project/docling)

> Get your documents ready for gen AI

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Convert PDFs/Office docs into AI-ready structured data (IBM) |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 71.8k |
| 🍴 **Forks** | 5.6k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/docling-project/docling/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `convert` `documents` `pdf` `tables` `document-parser` `document-parsing` `docx` `html` `markdown` `pdf-converter` `pdf-to-json` `pdf-to-text` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-07-09 |
| 📦 **Latest release** | [v2.158.0](https://github.com/docling-project/docling/releases/tag/v2.158.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 515.0 MB |
| 🌐 **Website** | https://docling-project.github.io/docling |

## 📦 Recent releases

### [v2.158.0](https://github.com/docling-project/docling/releases/tag/v2.158.0)
<sub>2026-12-10 · today</sub>

> **Feature**
> * **asr:** Add a preset registry and per-request ASR options ([#5546](https://github.com/docling-project/docling/issues/5546)) ([`54bf06c`](https://github.com/docling-project/docling/commit/54bf06cba7bed67b9fdfc5cee71a93a339285f79))
> * **iwork:** Read text boxes and cell comments in Numbers ([#5771](https://github.com/docling-project/docling/issues/5771)) ([`364924e`](https://github.com/docling-project/docling/commit/364924e5766a58c20ec6ac01cf45532c3f4a5f51))
> **Fix**
> * **latex:** Parse \multicolumn and \multirow spans from AST ([#5725](https://github.com/docling-project/docling/issues/5725)) ([`582b59c`](https://github.com/docling-project/docling/commit/582b59c003ac375699246d35eca2566eecedfd12))
> * **latex:** Don't add an empty row after a trailing row break ([#5018](https://github.com/docling-project/docling/issues/5018)) ([`2e82b1c`](https://github.com/docling-project/docling/commit/2e82b1c6aab278082210611e7ce1dbdf6429c854))
> …

### [v2.157.0](https://github.com/docling-project/docling/releases/tag/v2.157.0)
<sub>2026-12-08 · 2d ago</sub>

> **Feature**
> * **forms:** Key form fields with a trained classifier ([#5712](https://github.com/docling-project/docling/issues/5712)) ([`dd1a6ec`](https://github.com/docling-project/docling/commit/dd1a6ec60074bfedc70b6abf484896bcfc1ae85d))
> * **xml:** Add wikitext xml backend ([#5536](https://github.com/docling-project/docling/issues/5536)) ([`c58d312`](https://github.com/docling-project/docling/commit/c58d312a0eaaecaa94401ed7e566b99141c1c0d8))
> * **xlsx:** Render elapsed-time number formats ([#5647](https://github.com/docling-project/docling/issues/5647)) ([`673cfc7`](https://github.com/docling-project/docling/commit/673cfc7e213a2f84b1be1a135a0b25a79f8c15c4))
> **Fix**
> * **docx,xlsx,pptx:** Keep every level of multi-level chart categories ([#5683](https://github.com/docling-project/docling/issues/5683)) ([`a0bd015`](https://github.com/docling-project/docling/commit/a0bd0155522ad8d058d78a642f65b7fb4335a652))
> …

### [v2.156.0](https://github.com/docling-project/docling/releases/tag/v2.156.0)
<sub>2026-12-02 · 8d ago</sub>

> **Feature**
> * Use Granite Docling V2 500m as default VLM preset ([#5693](https://github.com/docling-project/docling/issues/5693)) ([`d7d3c58`](https://github.com/docling-project/docling/commit/d7d3c58a854a84ba8689605f035d496f1477c29d))
> **Fix**
> * **mineru:** Normalize equation delimiters before export ([#5223](https://github.com/docling-project/docling/issues/5223)) ([`086c8d1`](https://github.com/docling-project/docling/commit/086c8d105af27e471357b5c70723a28edbe81f59))
> * Adapt backends and ground truth to docling-core serializer improvements ([#5643](https://github.com/docling-project/docling/issues/5643)) ([`d84605b`](https://github.com/docling-project/docling/commit/d84605b945259fc142368224ec0832a4cb8e9a77))
> **Performance**
> …

### [v2.155.0](https://github.com/docling-project/docling/releases/tag/v2.155.0)
<sub>2026-11-30 · 10d ago</sub>

> **Feature**
> * **vlm:** Add Granite Docling v2 presets (500M, 2B) with MLX, doclang tasks and crop-based layout path ([#5612](https://github.com/docling-project/docling/issues/5612)) ([`cc8aa2b`](https://github.com/docling-project/docling/commit/cc8aa2be71a40ed659cf5321e3e9e1e517bb2856))
> **Fix**
> * **pptx:** Read a chart title linked to a cell ([#5622](https://github.com/docling-project/docling/issues/5622)) ([`01f7db4`](https://github.com/docling-project/docling/commit/01f7db4097b6050e691898d6656b537cbf627540))
> * **table:** Preserve native line cells when word cells are absent ([#5531](https://github.com/docling-project/docling/issues/5531)) ([`68a965c`](https://github.com/docling-project/docling/commit/68a965c936cc0eb978e79d836798169719bde7c3))
> **Documentation**
> …

### [v2.154.0](https://github.com/docling-project/docling/releases/tag/v2.154.0)
<sub>2026-11-26 · 14d ago</sub>

> **Feature**
> * **iwork:** Read number, date and checkbox cells in Pages and Keynote tables ([#5215](https://github.com/docling-project/docling/issues/5215)) ([`1637d24`](https://github.com/docling-project/docling/commit/1637d24d77286edf4208bacd2daf5a148cf474a8))
> **Fix**
> * **ocr:** Make the Tesseract CLI DPI hint optional ([#5564](https://github.com/docling-project/docling/issues/5564)) ([`9e196f7`](https://github.com/docling-project/docling/commit/9e196f7dc29c40afa8d229151d547fe494f6a306))
> * **email:** Keep display name of Exchange sender in .msg files ([#5420](https://github.com/docling-project/docling/issues/5420)) ([`8a3c661`](https://github.com/docling-project/docling/commit/8a3c661fa16aa2dd8caec0a603259152d9269e79))
> * **email:** Strip trailing NUL characters from .msg properties and body ([#5552](https://github.com/docling-project/docling/issues/5552)) ([`490746a`](https://github.com/docling-project/docling/commit/490746a0d2f46cc5d50b93befc8978375e8a9fcf))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore: bump version to 2.158.0 [skip ci]](https://github.com/docling-project/docling/commit/b7d528cc60cfd43866ffe592d7de0eb7e258e50d) | github-actions[bot] |
| 2026-12-10 | [test(epub): clear the ZIP UTF-8 flag in the unflagged name helper (#5…](https://github.com/docling-project/docling/commit/948017405604e3fb6ab262ae22aab4722a0d7abc) | dolfim-ibm |
| 2026-12-10 | [chore: add maintainer tools (#5866)](https://github.com/docling-project/docling/commit/8ef064ea4279f1be50df0f869c1e3fc0eab2e577) | PeterStaar-IBM |
| 2026-12-10 | [fix(latex): parse \multicolumn and \multirow spans from AST (#5725)](https://github.com/docling-project/docling/commit/582b59c003ac375699246d35eca2566eecedfd12) | hai-dep-try |
| 2026-12-10 | [chore: adding maintainer scripts for fixing merge conflicts (#5862)](https://github.com/docling-project/docling/commit/6f7d3f45db700ac088ff4e589419830af6ce540b) | PeterStaar-IBM |
| 2026-12-09 | [fix(latex): don't add an empty row after a trailing row break (#5018)](https://github.com/docling-project/docling/commit/2e82b1c6aab278082210611e7ce1dbdf6429c854) | kevin9327 |
| 2026-12-09 | [fix(dclx): load a streamed archive like a file and leave no temp copy…](https://github.com/docling-project/docling/commit/e9e63c0099a39e750161d31b4c1052589c2cb3bb) | CyberRik |
| 2026-12-08 | [fix(docx): preserve nested list hierarchy across empty spacer paragra…](https://github.com/docling-project/docling/commit/6967150595bb60d67bbca17c5bce398049c23f1f) | taran-dev4u |
| 2026-12-08 | [fix(pptx): preserve run-level hyperlinks and character formatting (#4…](https://github.com/docling-project/docling/commit/b72b8a27e3768638afb13c95e59d53290a588bf1) | avanish-garg |
| 2026-12-08 | [fix(html): keep the table rows after a row without cells (#5587)](https://github.com/docling-project/docling/commit/826e1b8bdbb26b2f831939109fb67772f4e982f4) | chaitanya0305 |

[See all commits ↗](https://github.com/docling-project/docling/commits)

## ⬇️ Get it

```bash
git clone https://github.com/docling-project/docling.git
```
