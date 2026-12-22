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
| 🐞 **Open issues + PRs** | [490](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 85% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.9 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · yesterday</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 20d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 27d ago</sub>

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
| 2026-12-22 | [fix: fully register dynamic file types for enum lookup and serializat…](https://github.com/Unstructured-IO/unstructured/commit/e6c7de34781296c54d5254a590488650a8fb62bf) | Afloat16 |
| 2026-12-22 | [fix(image): extract palette and grayscale-alpha PNG crops as JPEG (#4…](https://github.com/Unstructured-IO/unstructured/commit/6908a2d1961ac0c1f7caff378f66d45141fe05cc) | Afloat16 |
| 2026-12-22 | [fix(pdf): surface failed NumPy image writes (#4731)](https://github.com/Unstructured-IO/unstructured/commit/08622ed89116b0bf536e0ca62aa81a0892b07381) | Afloat16 |
| 2026-12-22 | [fix(sorting): use a stable sort in XY-cut so tied boxes keep a determ…](https://github.com/Unstructured-IO/unstructured/commit/6f15167d86ecc0961f42b02d25f8328863591880) | akaszhu |
| 2026-12-22 | [feat(ocr): add MiniCPM-OCR agent (#4653)](https://github.com/Unstructured-IO/unstructured/commit/7f0d8221583eb430e5857869e5b26f0e74051671) | lottshin |
| 2026-12-22 | [fix: skip elements without coordinates in catch_overlapping_and_neste…](https://github.com/Unstructured-IO/unstructured/commit/ac9b1a7db5244113d4be4c1582f0e30f266070ed) | shengwei-peng |
| 2026-12-22 | [fix: update test_by_page.py (#4909)](https://github.com/Unstructured-IO/unstructured/commit/21876b11e795210a7acc5eff3a11fc0c31c196b2) | BNTiyan |
| 2026-12-21 | [fix(csv): detect CSV and TSV encodings beyond the first 1 MiB (#4966)](https://github.com/Unstructured-IO/unstructured/commit/ebc856fa6e38526f33c70a4bde8c3b52c1a931d3) | cragwolfe |
| 2026-12-21 | [fix(chunking): don't emit a table chunk with no text (#4945)](https://github.com/Unstructured-IO/unstructured/commit/e1ecf905562835641d4c92b6875f2d6fccf19326) | wfatih |
| 2026-12-21 | [fix(chunking): keep a table's caption when the table is split into Ta…](https://github.com/Unstructured-IO/unstructured/commit/8344ec6b6e9543f66f7ad1aa5192e9ba53abc944) | MaiAditya |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
