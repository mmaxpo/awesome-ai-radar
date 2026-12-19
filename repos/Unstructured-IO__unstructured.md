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
| 🐞 **Open issues + PRs** | [496](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.5 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 17d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 24d ago</sub>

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

### [0.27.35](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.35)
<sub>2026-10-27 · 1mo ago</sub>

> **What's Changed**
> **Other changes**
> * chore: replace per-PR changelog edits with generated release notes by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4578
> * fix(utils): compare bounding boxes for elements with no page number by @simpleqt in https://github.com/Unstructured-IO/unstructured/pull/4561
> * fix(chunking): measure combine thresholds in tokens when max_tokens is set by @joaquinhuigomez in https://github.com/Unstructured-IO/unstructured/pull/4528
> * ci: guard release versions without blocking ordinary PRs by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4589
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(html): skip HTML comments in the v2 ontology parser (#4954)](https://github.com/Unstructured-IO/unstructured/commit/99d0f259f1a14fcdad8343811485a1c65e86c326) | qued |
| 2026-12-18 | [perf: reduce peak memory when checking overlapping elements (#4758)](https://github.com/Unstructured-IO/unstructured/commit/3b2dd329092f7a747ed9a2174324b808dd550733) | Afloat16 |
| 2026-12-18 | [fix(chunking): exclude PageBreak markers when consolidating chunk met…](https://github.com/Unstructured-IO/unstructured/commit/fee85e0b4868431af6bd39d898232bac019a3819) | HYYAlex |
| 2026-12-18 | [fix(docx): classify paragraphs using document languages (#4539)](https://github.com/Unstructured-IO/unstructured/commit/2527090f5f2bbcea71257a6c3cb253a52dd9f4d2) | cpruijsen |
| 2026-12-18 | [fix(sorting): skip XY-cut for nonfinite page coordinates (#4719)](https://github.com/Unstructured-IO/unstructured/commit/0f8f31b08b45bd00cf6b2f95e9b6bf4f628ecb1a) | Afloat16 |
| 2026-12-18 | [fix(security): sanitize text_as_html from JSON and in chunk headers (…](https://github.com/Unstructured-IO/unstructured/commit/6527a015c1fc6685d589fba1206ff3b6b72ece66) | paulkarayan |
| 2026-12-15 | [fix(email): preserve readable messages with out-of-range dates (#4746)](https://github.com/Unstructured-IO/unstructured/commit/3e9fb767e0c74255549f8cdd930777a10fa9dc00) | Afloat16 |
| 2026-12-15 | [fix(xlsx): read a line break or tab in a cell as whitespace, not a li…](https://github.com/Unstructured-IO/unstructured/commit/508d3b100869e458eb03930f561fab1930640907) | chaitanya0305 |
| 2026-12-15 | [test(md): cover encoding and invalid extension diagnostics (#4488)](https://github.com/Unstructured-IO/unstructured/commit/325d7502d56efacd3f4da7b5d786a8275ff9de7f) | linhongyu510 |
| 2026-12-15 | [fix(cleaners): raise clear ValueError when extract pattern is absent …](https://github.com/Unstructured-IO/unstructured/commit/baa6b6d4adab9f9d659d444056c69fc216524f40) | ayam04 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
