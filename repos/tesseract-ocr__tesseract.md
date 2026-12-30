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
| 🐞 **Open issues + PRs** | [516](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-29 (yesterday) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 55.5 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6)
<sub>2026-12-19 · 10d ago</sub>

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
| 2026-12-29 | [Correct the comment on ErrorCounter::ComputeRates](https://github.com/tesseract-ocr/tesseract/commit/ede20859cf5d648ffe9f0874763ada25848769b9) | alpargarib |
| 2026-12-29 | [Print the total error rates in ErrorCounter::ReportErrors](https://github.com/tesseract-ocr/tesseract/commit/1d8114f7d33027f10bc680815f0e0cff5ac393fc) | alpargarib |
| 2026-12-29 | [Accept a hyphen in commit author names of several words](https://github.com/tesseract-ocr/tesseract/commit/6411df33a58fa2e2ae5a39e44544f6e9ac5d8ceb) | stweil |
| 2026-12-29 | [Run the commit author check without approval and ask for a real name](https://github.com/tesseract-ocr/tesseract/commit/7f95e5645171df8bf67ea75f44fcd42334e5725a) | stweil |
| 2026-12-25 | [Remove error handling which cannot fail from Trie](https://github.com/tesseract-ocr/tesseract/commit/a924623e6fde8a75bbbec4c642c9eea509b231e1) | stweil |
| 2026-12-25 | [Remove unused colour code from ColPartition and ImageFind](https://github.com/tesseract-ocr/tesseract/commit/332bc188cc257c92030dc8cc09e115722e8640d0) | stweil |
| 2026-12-25 | [Make constructors with one argument explicit](https://github.com/tesseract-ocr/tesseract/commit/b1292d17c8c355c421ecebee20055ca78027b2d5) | stweil |
| 2026-12-25 | [Remove redundant conditions and assignments](https://github.com/tesseract-ocr/tesseract/commit/c0b4615035653006997877d87072480ebe28fb13) | stweil |
| 2026-12-25 | [Handle self-assignment in C_OUTLINE::operator=](https://github.com/tesseract-ocr/tesseract/commit/c0b43830d5e69e137f31548a7feeb2297c2f8594) | stweil |
| 2026-12-25 | [Fix buffer overflow in ScrollView::AddEscapeChars](https://github.com/tesseract-ocr/tesseract/commit/253218a5199a68e8493b0a425a581d75220ef8f8) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
