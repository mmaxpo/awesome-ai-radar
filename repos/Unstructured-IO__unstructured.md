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
| ⭐ **Stars** | 15.9k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [505](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-12 (yesterday) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.1 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 11d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 18d ago</sub>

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
| 2026-12-12 | [fix(html): preserve multi-block list items and their child elements (…](https://github.com/Unstructured-IO/unstructured/commit/375c32e34583a039f074db69f342f1f2288a04ff) | ssingh231219 |
| 2026-12-11 | [feat(xlsx): allow hidden worksheets to be skipped without renumbering…](https://github.com/Unstructured-IO/unstructured/commit/0917dd4fde388f06de44d1043d51a79ae25e179a) | Afloat16 |
| 2026-12-11 | [test(metrics): stop evaluate tests from deleting each other's output …](https://github.com/Unstructured-IO/unstructured/commit/ecabe5df42694e1f9dfaccc4a5a5a6ca023f2cb5) | CyMule |
| 2026-12-11 | [fix(xlsx): leave a blank date cell empty instead of "NaT" when readin…](https://github.com/Unstructured-IO/unstructured/commit/95b973ec5af5aaf6eaa12541fa13a1d720ecf06c) | Nafay-0 |
| 2026-12-11 | [fix(filetype): detect a .htm file as HTML when libmagic guesses text/…](https://github.com/Unstructured-IO/unstructured/commit/68e7f03edf68d455baad0ed5b15ba00a158cb3a6) | dfedoryshchev |
| 2026-12-11 | [perf(text_type): run the non-alpha check before the spaCy-backed cap-…](https://github.com/Unstructured-IO/unstructured/commit/d45bae7396c527d0d7a973dcf70e8f91be694ac3) | KRRT7 |
| 2026-12-11 | [perf(chunking): normalize each table cell once when splitting tables …](https://github.com/Unstructured-IO/unstructured/commit/3e5d95db456ba5f0efbaf223828ab8129d619bda) | deadstrobe5 |
| 2026-12-11 | [fix(cleaners): stop extract_ip_address cutting octets out of longer n…](https://github.com/Unstructured-IO/unstructured/commit/51d66c43715b0c7c239d3ae38e7401fa1dbdd720) | Abhishek-B-R |
| 2026-12-11 | [fix(html): label pages with their real page numbers in elements_to_ht…](https://github.com/Unstructured-IO/unstructured/commit/9ce4caac0688933a3b3f366315f1a6f0e5a3a547) | Fahmid-Arman |
| 2026-12-11 | [fix: handle empty text in clean_ordered_bullets and extract_ordered_b…](https://github.com/Unstructured-IO/unstructured/commit/f7d6a07b1f81bebe3b487a434bb9cd0577ab3d56) | Aditya2375 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
