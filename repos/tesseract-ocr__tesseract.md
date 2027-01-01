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
| 🐞 **Open issues + PRs** | [521](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 55.5 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6)
<sub>2026-12-19 · 12d ago</sub>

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

### [5.5.2](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.2)
<sub>2025-12-26 · 1y ago</sub>

> **What's Changed**
> * Simplify code for osdetect by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4436
> * Fix and improve configuration for cmake builds by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4437
> * Modernize some for loops and fix some signed/unsigned issues by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4438
> * Cmake optimization with warp2 by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4452
> * Update checkout action by @rettinghaus in https://github.com/tesseract-ocr/tesseract/pull/4461
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [Initialize all members of PdfWord in the PDF renderer (#4872)](https://github.com/tesseract-ocr/tesseract/commit/fa446d53026e8334331d1c5d9af88b85cda36903) | stweil |
| 2026-12-31 | [Evaluate conditions only once for debug output and assertion](https://github.com/tesseract-ocr/tesseract/commit/60f3289ef16bef40cd9c0804efb47ba93c166683) | stweil |
| 2026-12-31 | [Use ASSERT_HOST_MSG for messages followed by ASSERT_HOST(false)](https://github.com/tesseract-ocr/tesseract/commit/dcf811ce5a350ededb124a4131bee62efc43b83f) | stweil |
| 2026-12-31 | [Remove assertion which cannot fail from fixed_pitch_words](https://github.com/tesseract-ocr/tesseract/commit/7c084aeb4a72fd77728920208b9d9a93a2258a91) | stweil |
| 2026-12-31 | [Don't abort if the old traineddata cannot be loaded](https://github.com/tesseract-ocr/tesseract/commit/2e99c33e6413f13a93cdf71e4c38bbbf33964012) | stweil |
| 2026-12-31 | [Make ASSERT_HOST_MSG a single statement and use it more](https://github.com/tesseract-ocr/tesseract/commit/e1edc6a854a30c755d6f3ff3edd6e70fb4149936) | stweil |
| 2026-12-31 | [Create the fonts for debug images only when they are needed](https://github.com/tesseract-ocr/tesseract/commit/0cd9f8158087cb892631d6030c2ba0bb1ef0aa92) | stweil |
| 2026-12-31 | [Fix output of --version for Leptonica without image libraries](https://github.com/tesseract-ocr/tesseract/commit/2b7133235e6a79051140a58a2e31d1385cdeecae) | stweil |
| 2026-12-31 | [Don't throw an exception for a missing tessdata directory](https://github.com/tesseract-ocr/tesseract/commit/4113e182bf3d96bc4f7a2adced45073f689280ff) | stweil |
| 2026-12-31 | [Delete copy operations of classes which own resources (#4854)](https://github.com/tesseract-ocr/tesseract/commit/2abfcad8dbefed1583d8e861830fb8d321c6d208) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
