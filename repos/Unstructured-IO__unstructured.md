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
| ⭐ **Stars** | 16.0k |
| 🍴 **Forks** | 1.5k |
| 🐞 **Open issues + PRs** | [495](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.8 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · today</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 19d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 26d ago</sub>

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
<sub>2026-10-30 · 1mo ago</sub>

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
| 2026-12-21 | [fix(chunking): keep a table's caption when the table is split into Ta…](https://github.com/Unstructured-IO/unstructured/commit/8344ec6b6e9543f66f7ad1aa5192e9ba53abc944) | MaiAditya |
| 2026-12-21 | [fix(csv): detect the encoding of a CSV or TSV file that is not UTF-8 …](https://github.com/Unstructured-IO/unstructured/commit/6de1f457f8611db9d0406b1b3feb97151d5a99fa) | RionHwang0 |
| 2026-12-21 | [fix(docx): preserve the state of legacy checkbox form fields (#4882)](https://github.com/Unstructured-IO/unstructured/commit/338663ae67d4c6d584a015adb8e4673222642852) | ningsiyuan1024 |
| 2026-12-21 | [fix: keep exported data-source metadata independent of its source (#4…](https://github.com/Unstructured-IO/unstructured/commit/580dcc2fada12f306ec464a373580fd77782c44c) | Afloat16 |
| 2026-12-21 | [fix: retain image URLs in HTML exports (#4760)](https://github.com/Unstructured-IO/unstructured/commit/6430e9705815e9359fd55cd91df3c4d75003218d) | Afloat16 |
| 2026-12-20 | [chore: start 0.27.41-dev after 0.27.40 release (#4965)](https://github.com/Unstructured-IO/unstructured/commit/4c0aabb052cd2237d3292ff735816a944e899752) | ryannikolaidis |
| 2026-12-20 | [chore: release 0.27.40 (#4961)](https://github.com/Unstructured-IO/unstructured/commit/825335118a5dc634babe5edd9df5eaec4ef03c44) | cragwolfe |
| 2026-12-19 | [fix(nlp): prevent partial spaCy model loads during concurrent startup…](https://github.com/Unstructured-IO/unstructured/commit/27d1d422459a50e0ce66631b4456307be3a730aa) | JennyMa11 |
| 2026-12-18 | [fix(html): skip HTML comments in the v2 ontology parser (#4954)](https://github.com/Unstructured-IO/unstructured/commit/99d0f259f1a14fcdad8343811485a1c65e86c326) | qued |
| 2026-12-18 | [perf: reduce peak memory when checking overlapping elements (#4758)](https://github.com/Unstructured-IO/unstructured/commit/3b2dd329092f7a747ed9a2174324b808dd550733) | Afloat16 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
