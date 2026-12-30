# Unstructured-IO/unstructured

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Unstructured-IO/unstructured)

> Convert documents to structured data effortlessly. Unstructured is open-source ETL solution for transforming complex documents into clean, structured formats for language models.  Visit our website to learn more about our enterprise grade Platform product for production grade workflows, partitioning, enrichments, chunking and embedding.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Parse PDFs, Word, HTML etc. into clean chunks for LLMs |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 16.1k |
| 🍴 **Forks** | 1.5k |
| 🐞 **Open issues + PRs** | [339](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 82% · Python 17% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 242.8 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 9d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 28d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 1mo ago</sub>

> **What's Changed**
> **Enhancements**
> * perf: render the PDF once in hi_res instead of once per pipeline stage by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4530
> **Fixes**
> * fix: produce no elements for an empty CSV or TSV file by @Bensonluo in https://github.com/Unstructured-IO/unstructured/pull/4707
> * fix(metrics): separate threshold precision from the AP envelope by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4703
> …

### [0.27.37](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37)
<sub>2026-11-06 · 1mo ago</sub>

> **What's Changed**
> **Fixes**
> * fix(lang): keep the languages a caller passes on short ASCII text by @chrikrah in https://github.com/Unstructured-IO/unstructured/pull/4601
> * fix(pdf): extract vector-heavy PDFs with the fast strategy instead of returning nothing by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4540
> * fix(cleaners): stop swapping en and em dashes in replace_unicode_quotes by @chrikrah in https://github.com/Unstructured-IO/unstructured/pull/4654
> **Other changes**
> …

### [0.27.36](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.36)
<sub>2026-10-30 · 2mo ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.36-dev after 0.27.35 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4607
> * fix(xml): keep text that runs through child elements by @L4XB in https://github.com/Unstructured-IO/unstructured/pull/4573
> * fix(pptx): filter off-slide shapes by how much of the box is visible by @feiiiiii5 in https://github.com/Unstructured-IO/unstructured/pull/4604
> * fix(html_table): keep a declared rowspan of zero on empty cells by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4611
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [feat(chunking): optionally record the section title of each chunk whe…](https://github.com/Unstructured-IO/unstructured/commit/af6f4ca27de6185ab6430e34b0909126da17fd8c) | Jotis86 |
| 2026-12-29 | [fix(html): keep fieldset, legend and search text apart from the text …](https://github.com/Unstructured-IO/unstructured/commit/07921e636a0b32cb35b7671ed8078c5746691b5e) | Marcello00921 |
| 2026-12-29 | [fix: preserve row boundaries in HtmlTable and spreadsheet text (#5049)](https://github.com/Unstructured-IO/unstructured/commit/bbbd7ed355397aea990d559528143ca44b87d7d5) | shivanshjain456 |
| 2026-12-29 | [fix(pdf): hi_res table text ran column by column while its HTML ran r…](https://github.com/Unstructured-IO/unstructured/commit/3787dadaa690c80c8c9c8ea9274a975760b93551) | CyMule |
| 2026-12-29 | [fix(docx): keep the text of text boxes in headers, footers and table …](https://github.com/Unstructured-IO/unstructured/commit/68110f5373a3dc660786417db0e7595e614dffc5) | Coolbluea001 |
| 2026-12-29 | [fix(xml): keep the text after an entity reference (#5085)](https://github.com/Unstructured-IO/unstructured/commit/fe771ccdf954020ded02a80de0871943b1c28b8d) | yasin1877 |
| 2026-12-29 | [fix(chunking): preserve textless images beside tables when skipping e…](https://github.com/Unstructured-IO/unstructured/commit/1e0b6dd643cc7fa8d6209f3bf539197af882a88b) | kudala-bharani |
| 2026-12-29 | [feat(docx): prefer embedded document modification dates (#4749)](https://github.com/Unstructured-IO/unstructured/commit/5c8ace2f8e95ca0259403b070d6ba06e113da5db) | Afloat16 |
| 2026-12-29 | [fix(html): honor TEX_ENCODINGS priority when selecting MathML annotat…](https://github.com/Unstructured-IO/unstructured/commit/ed56f88e52448ffc283ab6cad80954a3895f5d21) | oummx666-sketch |
| 2026-12-29 | [fix(cleaners): restore bullets, footnote marks and angle quotes misre…](https://github.com/Unstructured-IO/unstructured/commit/ffeabd5732cdb5fd4bd8b022bed8a2897020f918) | Mnilax |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
