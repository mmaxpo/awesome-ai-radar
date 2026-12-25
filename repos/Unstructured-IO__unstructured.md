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
| 🐞 **Open issues + PRs** | [351](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 84% · Python 15% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.3 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 4d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 23d ago</sub>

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
| 2026-12-25 | [docs(text_type): describe under_non_alpha_ratio by the letter proport…](https://github.com/Unstructured-IO/unstructured/commit/96c6483842c22d4774edb636dd6cb5b219838d28) | chrikrah |
| 2026-12-25 | [fix(cleaners): find all forms of IPv6 address in extract_ip_address (…](https://github.com/Unstructured-IO/unstructured/commit/72d8f563aade22bed64230505b68b81aa01c90fb) | Talha089 |
| 2026-12-25 | [fix(docx): keep the equations in Word documents (#4999)](https://github.com/Unstructured-IO/unstructured/commit/1a5a9fcbb83215e8b736205291f1399e65bad5a2) | rajultandi |
| 2026-12-25 | [fix(embed): restore Bedrock and Hugging Face encoder construction (#4…](https://github.com/Unstructured-IO/unstructured/commit/7897aff47a52106cb4dadda61239630cdf868eb5) | cragwolfe |
| 2026-12-25 | [fix(cleaners): keep the query string in extracted image URLs (#5002)](https://github.com/Unstructured-IO/unstructured/commit/a3559d3dc24ca2cef59d65498780e9a4fc7b1fa3) | ud-ai-journey |
| 2026-12-25 | [fix(email): join soft-wrapped lines of format=flowed text (#5004)](https://github.com/Unstructured-IO/unstructured/commit/102acc490949f65e243ddab778595bc97200dcfa) | kkschauhan |
| 2026-12-25 | [fix: preserve HTML image payloads from parameterized data URLs (#4784)](https://github.com/Unstructured-IO/unstructured/commit/6e15f8ba9a4a1b7024d59cb75782aae8b4a9148b) | Afloat16 |
| 2026-12-25 | [fix(sorting): retain positive extents when shrinking thin boxes (#4705)](https://github.com/Unstructured-IO/unstructured/commit/ce2e72fed73c71362e651e9adce04ecc2e4e4433) | Afloat16 |
| 2026-12-25 | [fix: accept binary upload streams through the partition API SDK (#4792)](https://github.com/Unstructured-IO/unstructured/commit/8e7ba75a2fd10a59a430aca453398d56a12ca074) | Afloat16 |
| 2026-12-25 | [perf: avoid per-element copies of metadata field names (#4769)](https://github.com/Unstructured-IO/unstructured/commit/0142813357d1485e58ba0adcf38749e2450cae0b) | Afloat16 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
