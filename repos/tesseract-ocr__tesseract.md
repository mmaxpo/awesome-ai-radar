# tesseract-ocr/tesseract

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tesseract-ocr/tesseract)

> Tesseract Open Source OCR Engine (main repository)

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Classic open-source OCR engine |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 78.2k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [525](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.7](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.7) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 55.7 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.7](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.7)
<sub>2027-01-01 · today</sub>

> **What's Changed**
> This release fixes more crashes, memory errors, endless loops and long run times with crafted model files, images or parameter values. They were found by security scans and reported by users as private vulnerability reports. All users should update.
> The attached installer for Windows (64 bit) is not signed, so Windows may show a SmartScreen warning when it is started.
> Security fixes (see also the [security advisories](https://github.com/tesseract-ocr/tesseract/security/advisories)):
> * **Model files.** Many more checks when a `traineddata` file is loaded: the layers of an LSTM network and their sizes, the recoder, the data of the legacy classifier (`inttemp`, shape table, `normproto`, adapted templates), dictionaries, the unicharset and the ambiguities. A model with inconsistent data is rejected with a message instead of causing invalid memory accesses, a crash, an endless loop or the allocation of gigabytes of memory.
> * **Images.** Several parts of the layout analysis and of the word recognition needed quadratic or worse time for pages with very many blobs or outlines, for example noise, large tables and underlines. They use faster algorithms or limits now. Text lines which would need too much memory in the LSTM network are skipped with a message.
> …

### [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6)
<sub>2026-12-19 · 13d ago</sub>

> **What's Changed**
> This release fixes many crashes, memory errors, endless loops and long run times with crafted images, model files or parameter values. Most of them were found by a security scan and by OSS-Fuzz. All users should update.
> The attached installer for Windows (64 bit) is not signed, so Windows may show a SmartScreen warning when it is started.
> Other notable changes:
> * The LSTM code is faster on ARM64 (NEON, SDOT, i8mm) and on x86_64 (SSE4.1, AVX2, AVX512-VNNI), for recognition and for training.
> * The installer for Windows is built with llvm-mingw and MSYS2, supports `/D=directory` and `/LANGUAGES=list`, and writes the registry entries of a per-user installation to HKCU.
> …

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 1mo ago</sub>

> **What's Changed**
> This release fixes nine security advisories and many crashes, endless loops and timeouts with crafted images or model files.
> Other notable changes:
> * The layout analysis finds more text: text inside a scan border, between leaders and at the edge of the image, small words between lines of very large text, and rows made from two columns.
> * PDF files get a valid ToUnicode CMap, and two cases of invalid PAGE XML output are fixed.
> * The LSTM code is faster with more SIMD functions for ARM64 and x86_64.
> …

### [5.5.4](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.4)
<sub>2026-10-28 · 2mo ago</sub>

> **What's Changed**
> This release fixes 17 security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * fix build of training tool on windows with VS2022: by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4590
> * arch,viewer: add missing <cstdlib> and <string> by @tachalorah in https://github.com/tesseract-ocr/tesseract/pull/4592
> * Fix recursive static initialization in SIMDDetect::GetDetector() by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4598
> …

### [5.5.3](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.3)
<sub>2026-07-24 · 5mo ago</sub>

> **What's Changed**
> This release fixes two security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * Fix typos by @szepeviktor in https://github.com/tesseract-ocr/tesseract/pull/4497
> * Fix missing closing tags in multi-page PAGE XML output by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4506
> * Fix Apple CMAKE_SYSTEM_PROCESSOR not set when crosscompiling by @ppavacic in https://github.com/tesseract-ocr/tesseract/pull/4503
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Skip the ambiguity test if the legacy engine is disabled (#4877)](https://github.com/tesseract-ocr/tesseract/commit/532522251721f5a67995153c36d1f68f045b977d) | stweil |
| 2027-01-01 | [Create new release 5.5.7](https://github.com/tesseract-ocr/tesseract/commit/6c1a8129e2c60544df5234543cdd7c98836b358c) | stweil |
| 2027-01-01 | [Give each copy of a ChoiceIterator its own blob choice iterator](https://github.com/tesseract-ocr/tesseract/commit/c80bb9b81b7472a4911c41362f7352270013fa21) | stweil |
| 2027-01-01 | [classify: check the shapes of a model before their size is used](https://github.com/tesseract-ocr/tesseract/commit/236d4e3680f5f8bc0748ab2fd48b63974a8729a5) | stweil |
| 2027-01-01 | [classify: reject a prototype with an invalid variance](https://github.com/tesseract-ocr/tesseract/commit/0d14195ee60d6216b6a2e9d1380f75a186725711) | stweil |
| 2027-01-01 | [Ignore a requested dot product function which the CPU does not support](https://github.com/tesseract-ocr/tesseract/commit/51ae35146e8f19d8b1c91ad6eed96d8b9e5f886b) | stweil |
| 2027-01-01 | [Find the new blobs for a word with an index of the blobs by position](https://github.com/tesseract-ocr/tesseract/commit/06319e0af0ca01b5300dd09ec92129982e60961c) | stweil |
| 2027-01-01 | [Find the duplicate outlines of a blob in one pass](https://github.com/tesseract-ocr/tesseract/commit/7fbb9fa399e189b8d1b1318a31d3f370b4326716) | stweil |
| 2027-01-01 | [lstm: skip a line which needs too much memory for the network](https://github.com/tesseract-ocr/tesseract/commit/787e1515d7357a80754038c11b00c278ce2fd97f) | stweil |
| 2027-01-01 | [Don't scale a line image to more than 4 * INT16_MAX pixels of width](https://github.com/tesseract-ocr/tesseract/commit/464277bbd619c860035bd3300180f2f77a8c10bf) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
