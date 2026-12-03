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
| ⭐ **Stars** | 15.8k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [476](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.6 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 8d ago</sub>

> **What's Changed**
> **Enhancements**
> * perf: render the PDF once in hi_res instead of once per pipeline stage by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4530
> **Fixes**
> * fix: produce no elements for an empty CSV or TSV file by @Bensonluo in https://github.com/Unstructured-IO/unstructured/pull/4707
> * fix(metrics): separate threshold precision from the AP envelope by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4703
> …

### [0.27.37](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37)
<sub>2026-11-06 · 26d ago</sub>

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
| 2026-12-02 | [fix(html): warn when deeply nested documents lose content (#4875)](https://github.com/Unstructured-IO/unstructured/commit/7431e521ac241aad903fee9189bb3145cf127c75) | cragwolfe |
| 2026-12-02 | [fix(email): fall back when the preferred MIME body is empty (#4821)](https://github.com/Unstructured-IO/unstructured/commit/ecfc5fb0917a6cca316abcd9ebb06cabfbe6ea8b) | Afloat16 |
| 2026-12-02 | [fix: read named input streams from their open handles (#4768)](https://github.com/Unstructured-IO/unstructured/commit/bf390ea7e2eafc30b68b5f982a5f275896befbb5) | Afloat16 |
| 2026-12-02 | [fix: NameError: LayoutElements not defined in paddle_ocr.py (#4195)](https://github.com/Unstructured-IO/unstructured/commit/d9c80bdb7f4e379446f4e9f2f6d9e85cf3f2b38e) | 0xsid0703 |
| 2026-12-02 | [fix: use deepcopy instead of shallow copy when stripping orig_element…](https://github.com/Unstructured-IO/unstructured/commit/1d23380ee1461bdae02a8d9b3bdcce4f179f419d) | chuenchen309 |
| 2026-12-02 | [perf(pdf): skip the per-character word walk for text boxes with no ov…](https://github.com/Unstructured-IO/unstructured/commit/10bfe4515fd5439dcbbebca4f17e6e8f52420fc9) | KRRT7 |
| 2026-12-02 | [fix(ocr): retain Google Vision paragraph tails and break hints (#4824)](https://github.com/Unstructured-IO/unstructured/commit/7c004053ff54ddeecd3d305e3e93b54a7610fb46) | Afloat16 |
| 2026-12-02 | [fix(docx): partition the paragraphs of floating text boxes instead of…](https://github.com/Unstructured-IO/unstructured/commit/9e3599538cac38637fc0f56303d72bc24afdc4ea) | tanishqbaweja |
| 2026-12-02 | [fix(text): treat a lone carriage return as a line break (#4689)](https://github.com/Unstructured-IO/unstructured/commit/420b36121dc907c2d251d87a551a6006b3f20d4a) | GPT-AGI |
| 2026-12-02 | [fix(xlsx): read a file-like object that cannot seek, such as a pipe (…](https://github.com/Unstructured-IO/unstructured/commit/f8d10c7e97b7ea55095943bcedac5c3c43b57d4c) | pcbeingused33 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
