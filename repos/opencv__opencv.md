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
| ⭐ **Stars** | 92.0k |
| 🍴 **Forks** | 57.2k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/opencv/opencv/issues) |
| 💻 **Languages** | C++ 87% · Python 4% · C 3% · CMake 2% · Java 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `opencv` `c-plus-plus` `computer-vision` `deep-learning` `image-processing` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2012-07-19 |
| 📦 **Latest release** | [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — 2026-11-06 |
| 🌿 **Default branch** | `5.x` |
| 💾 **Size** | 564.0 MB |
| 🌐 **Website** | https://opencv.org |

## 📦 Recent releases

### [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — OpenCV 5.1.0
<sub>2026-11-06 · 1mo ago</sub>

> OpenCV 5.1.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version510).

### [4.14.0](https://github.com/opencv/opencv/releases/tag/4.14.0) — OpenCV 4.14.0
<sub>2026-07-19 · 4mo ago</sub>

> OpenCV 4.14.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4140).
> **NOTE:** Windows-on-Arm binaries have been validated on Qualcomm Snapdragon devices. Devices with private L2 caches, PPL auto-partitioning may fail in some cases. For those, we recommend building with OpenMP and using it instead.

### [5.0.0](https://github.com/opencv/opencv/releases/tag/5.0.0) — OpenCV 5.0.0
<sub>2026-06-06 · 6mo ago</sub>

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
| 2026-12-14 | [Merge pull request #31642 from sanjayk9/dnn-rvv-fastgemm1t-fix-5x](https://github.com/opencv/opencv/commit/96c6e045db12e19df5d92cac33de7bee18a17667) | asmorkalov |
| 2026-12-14 | [dnn: fix RVV fastGEMM1T results that depend on the thread count](https://github.com/opencv/opencv/commit/e2a63b42773cf0e66860aeeae2fb1912c5c2cb97) | sanjayk9 |
| 2026-12-14 | [Merge pull request #31556 from Talhaeser1:photo-tonemap-gamma-nan](https://github.com/opencv/opencv/commit/7b93f01ceade42be721092739b0fcf8d0897f5a7) | Talhaeser1 |
| 2026-12-14 | [Merge pull request #31600 from vrabaud/apple](https://github.com/opencv/opencv/commit/aae83d1e74c344e52ea70174da0f2993f08155d9) | asmorkalov |
| 2026-12-14 | [Merge pull request #31626 from vrabaud/java_fix](https://github.com/opencv/opencv/commit/d97ceb0b51c0ebb2a02bb03e051a88f4dd22b9cb) | asmorkalov |
| 2026-12-14 | [Merge pull request #30687 from Manjarly/fix-dnn-object-detection-yolov4](https://github.com/opencv/opencv/commit/5e2a2677270afc1b30ce56914a28b1cdef40434a) | asmorkalov |
| 2026-12-14 | [dnn(tflite): handle null SubGraph::name in TFLiteImporter (#31617)](https://github.com/opencv/opencv/commit/dcd96e2200b6d97f13e3883c52dacc849b979b45) | Uec3 |
| 2026-12-14 | [photo: vectorize denoise_TVL1 with universal intrinsics (#31364)](https://github.com/opencv/opencv/commit/cba2007adcebe9e107c85a59958ad05ef2d45fd2) | AuerCiel |
| 2026-12-14 | [Merge pull request #31613 from hiteshhedwig/fix-fisheye-stereo-view-c…](https://github.com/opencv/opencv/commit/3ce6b68707ba5f12b393b4933c6c77d647a711f4) | abhishek-gola |
| 2026-12-14 | [stereo: handle zero Z-rotation axis in rectify3Collinear for aligned …](https://github.com/opencv/opencv/commit/a1e7e0af1cf9afe39189ab4c596bbe4a1df84f8d) | Hiten0305l |

[See all commits ↗](https://github.com/opencv/opencv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opencv/opencv.git
```
