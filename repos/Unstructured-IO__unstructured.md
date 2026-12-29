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
| 🐞 **Open issues + PRs** | [336](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 82% · Python 16% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.9 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 8d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 27d ago</sub>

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
| 2026-12-29 | [fix(partition): read a document from a URL in the charset the server …](https://github.com/Unstructured-IO/unstructured/commit/407d77fd480a7805de67c551d8b1148b1eda4ce6) | DungNguyen2203 |
| 2026-12-29 | [fix(pptx): retain chart labels cached only by a later series (#4994)](https://github.com/Unstructured-IO/unstructured/commit/c418d96fbd14b307819ea8a70f73e78eb4f517ee) | Zetianuser |
| 2026-12-29 | [fix: leave pandoc's footnote return links out of RST, Org, RTF and EP…](https://github.com/Unstructured-IO/unstructured/commit/9516679c970028c8ba826929fda127645a63cf62) | DungNguyen2203 |
| 2026-12-29 | [fix(docx): leave out table rows deleted with track changes (#5079)](https://github.com/Unstructured-IO/unstructured/commit/334031b49bae9c0dcc42642b1c98cc1c190d040a) | DungNguyen2203 |
| 2026-12-29 | [feat(chunking): keep selected element types separate when chunking by…](https://github.com/Unstructured-IO/unstructured/commit/54630c9e9284ea95d5a759c7eb1ee61b1d609686) | kudala-bharani |
| 2026-12-29 | [fix(metrics): read CSV report headers when grouping and filtering res…](https://github.com/Unstructured-IO/unstructured/commit/dc7ad03e83f1a2c147844bee41bf3f275abc25a1) | Chorispora |
| 2026-12-29 | [feat(html): optionally skip struck-through text during partitioning (…](https://github.com/Unstructured-IO/unstructured/commit/165b92e00accd0629c35ed9e18b7a79fbe1e257a) | kudala-bharani |
| 2026-12-29 | [fix: identify the cleaner that returns a non-string in Text.apply() (…](https://github.com/Unstructured-IO/unstructured/commit/c767ac25790ca5ee211e46125326e4fac6a55f3c) | kudala-bharani |
| 2026-12-29 | [fix(metrics): include detections that meet the IoU threshold (#4843)](https://github.com/Unstructured-IO/unstructured/commit/d8360732b0e67961e9d2462f29982cea4ac45f4a) | Afloat16 |
| 2026-12-29 | [fix(xlsx): retain requested headers on single-column worksheets (#5063)](https://github.com/Unstructured-IO/unstructured/commit/bdaca3da50d537605a7ae3b83686d5e8ff8ce998) | xinxuxin |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
