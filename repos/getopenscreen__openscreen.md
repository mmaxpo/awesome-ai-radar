# getopenscreen/openscreen

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/getopenscreen/openscreen)

> Record your screen, ship a demo. Free and open-source, GPU-accelerated, no watermarks, no subscriptions. Windows, macOS, Linux. Actively maintained.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Screen recorder that turns recordings into demo videos |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 10.0k |
| 🍴 **Forks** | 731 |
| 🐞 **Open issues + PRs** | [116](https://github.com/getopenscreen/openscreen/issues) |
| 💻 **Languages** | TypeScript 48% · Rust 20% · HTML 13% · MDX 6% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `electron` `open-source` `screen-capture` `screen-recorder` `cross-platform` `ffmpeg` `product-demo` `rust` `screen-recording` `screen-studio` `screencast` `speech-to-text` `typescript` `video-editing` `video-editor` `wayland` `wgpu` `whisper` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-03-14 |
| 📦 **Latest release** | [0.0.0-native.3.0.0.rc.8](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.8) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 325.3 MB |
| 🌐 **Website** | https://getopenscreen.com/ |

## 📦 Recent releases

### [0.0.0-native.3.0.0.rc.8](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.8) — OpenScreen 3.0.0-rc.8 (Native Preview) _(pre-release)_
<sub>2026-12-25 · today</sub>

> **OpenScreen 3.0.0-rc.8**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Fixed since RC7**
> - **Transcript (`TS-30`)**: Recording a longer voice take over a selection no longer causes the following word to disappear from the transcript and captions while its audio remains in the export (`follow_voice` now clamps word expansion to each word's containing clip boundaries).
> - **macOS Transcript & Editor (`J7`, `TS-20`, `TS-15`, `TS-10`)**:
>   - Dismisses the floating **Cut video** contextual pill reliably on `Escape`, outside clicks, losing focus, or closing the view.
> …

### [0.0.0-native.3.0.0.rc.7](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.7) — OpenScreen 3.0.0-rc.7 (Native Preview) _(pre-release)_
<sub>2026-12-24 · today</sub>

> **OpenScreen 3.0.0-rc.7**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Transcript**
> - Typing and recording follow the same rule. They fill the free time at the cursor, then continue in an inserted clip. The text that follows is never erased.
> - The text cursor and the playhead are now one position. You can place it anywhere in a silence, letter by letter.
> - Record your voice from the Transcript tab with **Record** or the `V` key.
> …

### [0.0.0-native.3.0.0.rc.6](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.6) — OpenScreen 3.0.0-rc.6 (Native Preview) _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> **OpenScreen 3.0.0-rc.6**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Voice and transcript**
> - The transcript of a new recording now only reads your microphone. System sound and imported audio tracks stay out of it. Older recordings hold both sounds in one track, so their transcript can still contain system sound.
> - Passages are now sent for voice generation together instead of one after the other.
> - A single regenerated word is no longer read too fast.
> …

### [0.0.0-native.3.0.0.rc.5](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.5) — OpenScreen 3.0.0-rc.5 (Native Preview) _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> **OpenScreen 3.0.0-rc.5**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Update if you use RC4**
> In RC4, deleting a project could also offer to delete videos you had imported into it. RC5 only offers recordings that OpenScreen made and that no other project uses. Deleted recordings go to the trash, and OpenScreen tells you if that fails.
> **New Transcript panel**
> - The transcript is now one continuous text on all three systems. Cuts appear struck through, and each one can be restored.
> …

### [0.0.0-native.3.0.0.rc.4](https://github.com/getopenscreen/openscreen/releases/tag/0.0.0-native.3.0.0.rc.4) — OpenScreen 3.0.0-rc.4 (Native Preview) _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> **OpenScreen 3.0.0-rc.4**
> This native preview is for testers on Windows x64, Apple silicon and Linux x86-64. **Back up your projects and recordings before trying it.** [OpenScreen 2.5.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.5.0) remains the stable release.
> **Windows camera fix**
> - If you choose OBS Virtual Camera, OpenScreen uses it for the floating preview and recording. The preview now opens OBS through DirectShow, including when you restart OpenScreen with OBS saved as your camera.
> - When your saved camera is unavailable, the recording bar prompts you to select another camera or turn the camera off. This prevents a different camera from opening unexpectedly.
> This change covers camera selection on Windows. The macOS and Linux packages include the same version update.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(plugin): split prose blocks on quote depth, setext headings and f…](https://github.com/getopenscreen/openscreen/commit/26104910bf0b6975deed1b387ffe05508525369b) | claude |
| 2026-12-25 | [fix(plugin): check music wording per Markdown block](https://github.com/getopenscreen/openscreen/commit/66871aa6288b5a9ded3cd5b8c27d07445fcab6f4) | claude |
| 2026-12-25 | [fix(plugin): keep the music check inside one list item](https://github.com/getopenscreen/openscreen/commit/b5c107c64dad7f425b6ed97fc2352e48963f5d9a) | claude |
| 2026-12-25 | [fix(plugin): catch music generation across a line break](https://github.com/getopenscreen/openscreen/commit/beb1a1f781dafefab432f8848cad1e3bd2170a37) | claude |
| 2026-12-25 | [fix(plugin): keep music generation out of the directory edition](https://github.com/getopenscreen/openscreen/commit/39027b9004b018090a3552a8fd5fddfbb6cae2aa) | claude |
| 2026-12-24 | [test(qa): list the Transcript V3 computer use cases for Rusuban](https://github.com/getopenscreen/openscreen/commit/d47cede2a70f10b9929822b770a110af54cb722a) | EtienneLescot |
| 2026-12-23 | [fix(qa): migrate RC pilot unit tests to Vitest and apply Biome format…](https://github.com/getopenscreen/openscreen/commit/5c8f9994deadc598c2ec29df1e49f9d485088b33) | EtienneLescot |
| 2026-12-23 | [fix(qa): initialize deriveSha256Checks seen tracking for expectedSha256](https://github.com/getopenscreen/openscreen/commit/a7d4cb0023527458e55fa5999be03671ca6fb483) | EtienneLescot |
| 2026-12-23 | [fix(qa): align Rusuban Cloud schemas and webcam FFmpeg filtergraph](https://github.com/getopenscreen/openscreen/commit/f723c228d4ea5f5aea74adbbc0ed45b15f9b78f0) | EtienneLescot |
| 2026-12-23 | [feat(qa): add Refract v2 SSOT starter pack, golden timecode fixture g…](https://github.com/getopenscreen/openscreen/commit/4114c673c83ed5116925ca28986dfd816ccfdabc) | EtienneLescot |

[See all commits ↗](https://github.com/getopenscreen/openscreen/commits)

## ⬇️ Get it

```bash
git clone https://github.com/getopenscreen/openscreen.git
```
