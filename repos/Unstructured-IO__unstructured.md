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
| 🐞 **Open issues + PRs** | [348](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 84% · Python 15% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.4 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 5d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 24d ago</sub>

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
| 2026-12-26 | [fix(docx): count the pages a table spans in page_number (#4993)](https://github.com/Unstructured-IO/unstructured/commit/385b316ec2b8da4c7ae5fedbf467aa1c46f094df) | DavitGamtenadze |
| 2026-12-26 | [fix(html): leave ruby text out of the paragraph text (#4837)](https://github.com/Unstructured-IO/unstructured/commit/e35e4b14a7c7a219f51a59649a45b2263681f8d8) | gagan-baghel |
| 2026-12-26 | [fix(email): drop empty quoted lines of format=flowed text (#5031)](https://github.com/Unstructured-IO/unstructured/commit/1274e1421743309aae8cd7a84576c94b41b145c2) | kkschauhan |
| 2026-12-26 | [fix(text): keep `*`, `·` and `∙` inside a short line of plain text (#…](https://github.com/Unstructured-IO/unstructured/commit/560dbf24858b690b65b064fc881f120673ca4e5f) | zain2983 |
| 2026-12-26 | [fix(csv): keep numbers with a decimal comma in one cell of semicolon-…](https://github.com/Unstructured-IO/unstructured/commit/82a78e7703cd628817a6d2ad6910e28cb5b0836e) | himavanthkar |
| 2026-12-26 | [fix: clean up and detect temp files when the temp dir is a relative p…](https://github.com/Unstructured-IO/unstructured/commit/4c4b1e369cd59ffbdabf0c46d74e33cafa5e5af5) | sekolak |
| 2026-12-26 | [fix(docx): honor hidden radical degrees (#5014)](https://github.com/Unstructured-IO/unstructured/commit/6f34e7fd5cb298f147bc43c46efedb8a87997b40) | Tuhin-SnapD |
| 2026-12-26 | [fix(msg): use the plain-text body when the HTML body is empty (#5009)](https://github.com/Unstructured-IO/unstructured/commit/085c0df7dddd23b820c78e45dcd025c84a87cb1a) | AHKSammich |
| 2026-12-26 | [fix: recognize media type parameters on uploaded files (#4928)](https://github.com/Unstructured-IO/unstructured/commit/4f6e05d12747a7fad558ed69819ab0cf75b04eb0) | dsmolchanov |
| 2026-12-26 | [fix(lang): honor `languages=[""]` in `partition()` for files other th…](https://github.com/Unstructured-IO/unstructured/commit/a9fa3eaf4fac3984ed869e33bf905bc9d30bb3cc) | AHKSammich |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
