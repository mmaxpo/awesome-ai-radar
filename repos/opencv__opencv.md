# opencv/opencv

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/opencv/opencv)

> Open Source Computer Vision Library

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | The standard computer-vision library (pip install opencv-python) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 91.8k |
| 🍴 **Forks** | 57.1k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/opencv/opencv/issues) |
| 💻 **Languages** | C++ 87% · Python 4% · C 3% · CMake 2% · Java 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `opencv` `c-plus-plus` `computer-vision` `deep-learning` `image-processing` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2012-07-19 |
| 📦 **Latest release** | [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — 2026-11-06 |
| 🌿 **Default branch** | `5.x` |
| 💾 **Size** | 560.5 MB |
| 🌐 **Website** | https://opencv.org |

## 📦 Recent releases

### [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — OpenCV 5.1.0
<sub>2026-11-06 · 24d ago</sub>

> OpenCV 5.1.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version510).

### [4.14.0](https://github.com/opencv/opencv/releases/tag/4.14.0) — OpenCV 4.14.0
<sub>2026-07-19 · 4mo ago</sub>

> OpenCV 4.14.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4140).
> **NOTE:** Windows-on-Arm binaries have been validated on Qualcomm Snapdragon devices. Devices with private L2 caches, PPL auto-partitioning may fail in some cases. For those, we recommend building with OpenMP and using it instead.

### [5.0.0](https://github.com/opencv/opencv/releases/tag/5.0.0) — OpenCV 5.0.0
<sub>2026-06-06 · 5mo ago</sub>

> OpenCV 5.0.0 released!
> OpenCV 5.0.0 overview: https://opencv.org/opencv-5
> OpenCV 4.x -> 5.x migration guide: https://github.com/opencv/opencv/wiki/OpenCV-4-to-5-migration
> **NOTE:** The original Android SDK  was built with old NDK and includes standard C++ library not properly aligned for devices with 16kb pages. Please use the package with "16kb-page-fix" suffix for Google Play releases.
> **NOTE:** Windows-on-Arm binaries have been validated on Qualcomm Snapdragon devices. Devices with private L2 caches, PPL auto-partitioning may fail in some cases. For those, we recommend building with OpenMP and using it instead.

### [4.13.0](https://github.com/opencv/opencv/releases/tag/4.13.0) — OpenCV 4.13.0
<sub>2025-12-31 · 11mo ago</sub>

> OpenCV 4.13.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4130).

### [4.12.0](https://github.com/opencv/opencv/releases/tag/4.12.0) — OpenCV 4.12.0
<sub>2025-07-02 · 1y ago</sub>

> OpenCV 4.12.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4120).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Merge pull request #31263 from Kumataro/trial/jxl_donot_drop_alpha_ch…](https://github.com/opencv/opencv/commit/fb09057c677c554d9fae3add688076a540a9c17d) | abhishek-gola |
| 2026-11-30 | [Merge pull request #31265 from abhishek-gola/fix/rvv-boxfilter-reflec…](https://github.com/opencv/opencv/commit/b37f40377e4e19e75bf776be62d6f85ce4d5dde4) | abhishek-gola |
| 2026-11-30 | [imgproc: fix BGR5x52GRAY tail for overlapping buffers (5.x) (#31184)](https://github.com/opencv/opencv/commit/24b378455a34402c837755615d8093260a4e549e) | madanm3 |
| 2026-11-30 | [Fix RVV box filter with reflective ROI borders](https://github.com/opencv/opencv/commit/3854f11cf6a40b3f26467d7e85e72aeffb7321a8) | abhishek-gola |
| 2026-11-30 | [imgcodecs(jpegxl): preserve alpha channel on uniform opaque alpha wit…](https://github.com/opencv/opencv/commit/040009dfce60cc7527001be27f837a2f768ccbd5) | Kumataro |
| 2026-11-30 | [Merge pull request #29852 from amd/5x_blobFromImages](https://github.com/opencv/opencv/commit/32eb7ee9a0e67b1771bd1e961048f120a93dfe53) | madanm3 |
| 2026-11-30 | [Merge pull request #31186 from guptaaarushg/fix-pfm-locale-independen…](https://github.com/opencv/opencv/commit/32ad990723ef29ec62048cd891ab69147e1e2e4e) | abhishek-gola |
| 2026-11-30 | [Merge pull request #31190 from intel-staging/dev/andreyfe1/5.x/ipp_in…](https://github.com/opencv/opencv/commit/627ac362387ffdc8cbfd1a6815c755d90da46aa3) | abhishek-gola |
| 2026-11-30 | [Merge pull request #31233 from sshivensolanki/geometry-sphere-error-c…](https://github.com/opencv/opencv/commit/9778f73011865dd55e3abd123d3f0edd03952cac) | abhishek-gola |
| 2026-11-30 | [Merge pull request #31249 from sshivensolanki/dnn-hardmax-stale-axis](https://github.com/opencv/opencv/commit/93ced79e0bc73a57ee827bb6f10e8048ca5dc77f) | abhishek-gola |

[See all commits ↗](https://github.com/opencv/opencv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opencv/opencv.git
```
