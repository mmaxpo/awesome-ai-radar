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
| 🐞 **Open issues + PRs** | [505](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.5 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 13d ago</sub>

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
| 2026-12-09 | [Fix PageIterator::GetImage for a rectangle which does not start at 0,…](https://github.com/tesseract-ocr/tesseract/commit/5665bfd1b5d109ff8ec006023bfa6d161e634b42) | thejesh23 |
| 2026-12-09 | [Fix null pointer dereference in ReadNormProtos](https://github.com/tesseract-ocr/tesseract/commit/2a6ce08e8f4a24e7d5933213e0fbbd170bbc5086) | stweil |
| 2026-12-09 | [Fix the projection for the detection of leaders](https://github.com/tesseract-ocr/tesseract/commit/215cbd6f84e68230a45e30d768123f0eff49ef64) | stweil |
| 2026-12-09 | [api: don't modify the image of the caller in SetImage](https://github.com/tesseract-ocr/tesseract/commit/b406b1bb1e1eae8d16475b71ab4f74c0d9244495) | stweil |
| 2026-12-09 | [api: fix crash in AdaptToWordStr for a word recognized by LSTM](https://github.com/tesseract-ocr/tesseract/commit/530250d46f705c924a1fdd56dca21dfd98c3bf6b) | stweil |
| 2026-12-09 | [api: clear the results before Init replaces the Tesseract object](https://github.com/tesseract-ocr/tesseract/commit/38601d4781941b6f9bf8e56f6cb970ed4abdaf61) | stweil |
| 2026-12-09 | [Fix build with leptonica 1.80 (#4776)](https://github.com/tesseract-ocr/tesseract/commit/eea4c80060ef4ef13d1f1a232b28ea259a225b17) | vjgroup |
| 2026-12-09 | [Fix division by zero in TabVector::Evaluate](https://github.com/tesseract-ocr/tesseract/commit/03ecfb88c4961f99dca79a5fcc85086a3e7db1b1) | stweil |
| 2026-12-09 | [Set the medians of leader partitions](https://github.com/tesseract-ocr/tesseract/commit/e0734441feb8918e317656528d1cd40796d558ff) | stweil |
| 2026-12-08 | [Add aarch64 optimizations with NEON, SDOT and i8mm (#4741)](https://github.com/tesseract-ocr/tesseract/commit/9e26afd2c86f7398dd1eea3259ff12c2c6cd1f21) | wuleiwuleiwulei |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
