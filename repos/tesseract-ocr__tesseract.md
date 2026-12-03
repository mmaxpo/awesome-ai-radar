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
| ⭐ **Stars** | 77.8k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [492](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 96% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.6 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 6d ago</sub>

> **What's Changed**
> This release fixes nine security advisories and many crashes, endless loops and timeouts with crafted images or model files.
> Other notable changes:
> * The layout analysis finds more text: text inside a scan border, between leaders and at the edge of the image, small words between lines of very large text, and rows made from two columns.
> * PDF files get a valid ToUnicode CMap, and two cases of invalid PAGE XML output are fixed.
> * The LSTM code is faster with more SIMD functions for ARM64 and x86_64.
> …

### [5.5.4](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.4)
<sub>2026-10-28 · 1mo ago</sub>

> **What's Changed**
> This release fixes 17 security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * fix build of training tool on windows with VS2022: by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4590
> * arch,viewer: add missing <cstdlib> and <string> by @tachalorah in https://github.com/tesseract-ocr/tesseract/pull/4592
> * Fix recursive static initialization in SIMDDetect::GetDetector() by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4598
> …

### [5.5.3](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.3)
<sub>2026-07-24 · 4mo ago</sub>

> **What's Changed**
> This release fixes two security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * Fix typos by @szepeviktor in https://github.com/tesseract-ocr/tesseract/pull/4497
> * Fix missing closing tags in multi-page PAGE XML output by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4506
> * Fix Apple CMAKE_SYSTEM_PROCESSOR not set when crosscompiling by @ppavacic in https://github.com/tesseract-ocr/tesseract/pull/4503
> …

### [5.5.2](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.2)
<sub>2025-12-26 · 11mo ago</sub>

> **What's Changed**
> * Simplify code for osdetect by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4436
> * Fix and improve configuration for cmake builds by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4437
> * Modernize some for loops and fix some signed/unsigned issues by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4438
> * Cmake optimization with warp2 by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4452
> * Update checkout action by @rettinghaus in https://github.com/tesseract-ocr/tesseract/pull/4461
> …

### [5.5.1](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.1)
<sub>2025-05-25 · 1y ago</sub>

> **What's Changed**
> * Fix linear congruential random number generator by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4357
> * Make list classes templated by @egorpugin in https://github.com/tesseract-ocr/tesseract/pull/4356
> * add cli `-c` parameter(s) to init vectors by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4363
> * handle colormaps correctly by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4369
> * use constexpr for kDawgMagicNumber by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4378
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [Fix memory leak in GridRemoveUnderlinePartitions](https://github.com/tesseract-ocr/tesseract/commit/0089cb3967659a404b33eb3a251cbb31ac2b5742) | stweil |
| 2026-12-02 | [Fix heap buffer overflow in the QSPLINE constructor](https://github.com/tesseract-ocr/tesseract/commit/de9252bb59a803c7f01d7a4ffa5b99235bfe17dd) | stweil |
| 2026-12-02 | [Fix signed integer overflow in cutline](https://github.com/tesseract-ocr/tesseract/commit/1350d38eb2845a01b71371891444b20b0926bfc9) | stweil |
| 2026-12-02 | [Read prototypes of the style mixed](https://github.com/tesseract-ocr/tesseract/commit/a30ea78e9cfc92c1e515339315caf975f2fb8947) | stweil |
| 2026-12-02 | [Replace memcpy in two places by loops](https://github.com/tesseract-ocr/tesseract/commit/e66738c42594fc0b5354c4dac0b830d392db3f39) | stweil |
| 2026-12-02 | [Fix compiler warnings](https://github.com/tesseract-ocr/tesseract/commit/13aac507cbc4b255791d34aa91126d71d703736a) | stweil |
| 2026-12-02 | [Fix read beyond the end of the codes in the Javanese validator](https://github.com/tesseract-ocr/tesseract/commit/db90d27458cebc02e71887d93087790bbd356193) | stweil |
| 2026-12-02 | [Fix uninitialized value in ProjectiveCoeffs](https://github.com/tesseract-ocr/tesseract/commit/e017c2d28e3bad5aaa15555f109af175b31792ff) | stweil |
| 2026-12-02 | [Fix prototype styles mixed and automatic in a bit-field](https://github.com/tesseract-ocr/tesseract/commit/0ffd056cd029740f332bc048104dd339891c1b7e) | stweil |
| 2026-12-02 | [Fix signed/unsigned issues](https://github.com/tesseract-ocr/tesseract/commit/e930cea648fd488fd85478a7bc2f3d74fe227788) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
