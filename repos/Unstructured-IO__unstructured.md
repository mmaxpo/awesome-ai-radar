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
| 🐞 **Open issues + PRs** | [490](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 12% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.6 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 7d ago</sub>

> **What's Changed**
> **Enhancements**
> * perf: render the PDF once in hi_res instead of once per pipeline stage by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4530
> **Fixes**
> * fix: produce no elements for an empty CSV or TSV file by @Bensonluo in https://github.com/Unstructured-IO/unstructured/pull/4707
> * fix(metrics): separate threshold precision from the AP envelope by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4703
> …

### [0.27.37](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37)
<sub>2026-11-06 · 25d ago</sub>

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

### [0.27.34](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.34)
<sub>2026-10-22 · 1mo ago</sub>

> **What's Changed**
> * perf: Free decode buffers sooner when restoring original elements by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4524
> * perf: Free image buffers sooner during figure extraction by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4523
> * fix: honor encoding= in partition_json and partition_ndjson by @linhongyu510 in https://github.com/Unstructured-IO/unstructured/pull/4483
> * fix(pptx): read a line break as a newline instead of a vertical tab by @L4XB in https://github.com/Unstructured-IO/unstructured/pull/4571
> * fix(email): drop the empty entry of an address group by @chrikrah in https://github.com/Unstructured-IO/unstructured/pull/4576
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [feat: support Python 3.14 (default in Ubuntu 26.04 LTS) (#4814)](https://github.com/Unstructured-IO/unstructured/commit/567321d9417b6346473da9c2e0a2f712430441fb) | pulse-mind |
| 2026-12-01 | [fix(csv): read a single-column CSV file as one column (#4555)](https://github.com/Unstructured-IO/unstructured/commit/00032fc75f404edf8b8b253a92ee9b28edba88af) | L4XB |
| 2026-12-01 | [fix(pptx): preserve merged table cell spans (#4684)](https://github.com/Unstructured-IO/unstructured/commit/a3c73b79b43028bbde859b45437e752e6d7bd13a) | GPT-AGI |
| 2026-12-01 | [feat(pptx): allow excluding hidden slides while retaining page number…](https://github.com/Unstructured-IO/unstructured/commit/cf8f109b98b77bdf96a03dc0670b27c65c16ec8e) | Afloat16 |
| 2026-12-01 | [fix: keep detected language lists independent per element (#4771)](https://github.com/Unstructured-IO/unstructured/commit/f429e091c30dc20eb2a441114df35fd7ae4aefd4) | Afloat16 |
| 2026-12-01 | [fix(ocr): preserve RGB colors when resizing images for Tesseract (#4722)](https://github.com/Unstructured-IO/unstructured/commit/e4c1a9da3f5d908d8a66660bf7c535561877a69b) | Afloat16 |
| 2026-12-01 | [fix(email): recover text parts with unknown charset labels (#4804)](https://github.com/Unstructured-IO/unstructured/commit/8342b0ef2241e68a07b6b9e41235149f3211d693) | Afloat16 |
| 2026-12-01 | [perf(pandoc): copy input streams in bounded chunks (#4802)](https://github.com/Unstructured-IO/unstructured/commit/e49315195c5d2831cd3206bca3d9842d1cebbe58) | Afloat16 |
| 2026-12-01 | [fix(ocr): parse integer and exponent hOCR character confidence (#4723)](https://github.com/Unstructured-IO/unstructured/commit/154f3d7a5485d6a2cad534b275038a732610cd28) | Afloat16 |
| 2026-11-30 | [fix: keep exported embedding vectors independent of source elements (…](https://github.com/Unstructured-IO/unstructured/commit/ef797d631165af9a75cb95c3bc80b431fa5b600c) | Afloat16 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
