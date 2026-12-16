# hugohe3/ppt-master

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/hugohe3/ppt-master)

> AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | Documents or topics to native PowerPoint decks |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 85.1k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [1](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 95% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v7.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.2.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 140.4 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v7.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.2.0)
<sub>2026-12-16 · today</sub>

> This minor release introduces inline `data-pptx-preset` authoring shorthand with idempotent CLI expansion and instant Live Preview rendering, expands Strategist Stage-2 capability awareness and Executor contour/image-evidence co-decision, adds a factual `[CARRIERS]` image-treatment receipt to the quality gate, hardens cross-process SVG writes and icon-asset guards across the pipeline, and includes community & source-handling fixes.
> **Native Preset Shorthand & Live Preview**
> - **Inline `data-pptx-preset` shorthand & idempotent `expand` CLI**: authors can now write empty SVG-namespace `<rect data-pptx-preset="..."/>` (shapes/connectors) and `<clipPath id="..." data-pptx-preset="..." data-pptx-frame="..."/>` (single-contour image clips) directly in slide SVGs and expand them in place via `preset_shape_svg.py expand <path>` using namespace-aware Expat raw-byte span replacement that preserves line endings, comments, and editor annotations (`47c94a73`, `0feabf39`).
> - **Instant Live Preview rendering & concurrency hardening**: `svg_editor/server.py` expands preset shorthands in memory for immediate previewing, binds editor snapshots to `source_digest` (`409` on drift across edit, annotate, delete, undo, replay, and save-all), guards atomic preset child layers from destructive direct edits, and shares cooperative cross-process file locking plus symlink/junction guards (`svg_write_guard.py`) with `preset_shape_svg.py expand` and `stamp_native_fallbacks.py` (`47c94a73`, `0feabf39`, `5d3afd40`).
> - **End-to-end shorthand & icon-asset guards**: unexpanded shorthands are rejected across `svg_quality_checker.py` (including roundtrip and `icons/`), `shape_boolean_svg.py`, `stamp_native_fallbacks.py`, `finalize_svg.py`, and `svg_to_pptx.py` (including post-resource injection and nested SVG images/data URIs), and authored presets/shorthands are disallowed inside `icons/` assets and local `<use>`-referenced subtrees (`0feabf39`, `5d3afd40`, `dc679e32`).
> **Planning Awareness, Shape/Image Craft & Quality Gate**
> …

### [v7.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.1.0)
<sub>2026-12-14 · 2d ago</sub>

> This minor release aligns **Default Generate** and **Quick Generate** so both proactively include **Speaker Notes** and curated **Custom Animations** (`animations.json` with calm entrances and Morph continuity) by default, synchronizes all non-default routes and stages with the v7.0.0 architecture, hardens Beautify 1:1 data verification, canonical bounds & export gates, and companion-source imports, and includes a community style refinement for `mbb-consulting`.
> **Default & Quick Production Defaults**
> - **Speaker Notes & Custom Animations enabled by default across Generate**: unified ordinary Default Generate and Quick Generate so both proactively generate Speaker Notes and curated `animations.json` choreography (`proactive_speaker_notes: true`, `proactive_custom_animations: true`, `proactive_narration_audio: false` across Confirm UI server, 4-language frontend toggles, and workflows), while keeping `Image to PPTX` reconstruction, `Beautify` preservation defaults, Narration Audio (`false`), and standalone `svg_to_pptx.py` CLI exports without a sidecar (`fade` transition / `none` object builds) unchanged (`4bae13b2`).
> - **Quick speaker-notes embedding by default**: `svg_to_pptx.py --quick-generate` now embeds `notes/` files automatically whenever present (`--no-notes` opts out; `--with-notes` remains accepted for compatibility; missing `notes/` creates no empty notes slides) (`4bae13b2`).
> **Route Synchronization & Prompt Governance**
> - **Non-default routes & stages synced to v7.0.0**: aligned Quick Generate, Beautify PPTX, Image to PPTX, Create Template, Edit Native PPTX, Resume, Audio/Video handoff, governance docs, and `prompt_audit_manifest.json` (including cumulative default-motion load sets for Default and Quick) with the resident 20-file Executor capability bundle and single-owner rules (`413d997c`, `4bae13b2`).
> …

### [v7.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.0.0)
<sub>2026-12-14 · 2d ago</sub>

> This major release overhauls PPT Master's authoring prompt architecture (deep-cutting prompt overhead while making all 20 universal PowerPoint capability modules always-read for Executor), upgrades the default Gemini image backend to **Nano Banana 3** with native transparency support, lands a 38-item systemic hardening pass across DrawingML shapes, charts, tables, text layout, and animations, and includes 8 community fixes for source conversion, notes matching, Windows paths, and Codex CLI plugin discovery.
> **Prompt Architecture & Authoring Craft Overhaul**
> - **Always-read PowerPoint capability layer**: trimmed compliance tax and deep-cut prompt bloat (-52.9k tokens in the second-cut pass), then promoted all 20 universal PPT authoring references and an upfront PowerPoint capability map to always-read for Executor so every model starts with full visibility into shapes, effects, charts, tables, icons, formulas, hyperlinks, and narration (`333a10f4`, `aaf04a60`, `6fb3788e`, `dea20f3f`).
> - **Craft over mechanical recipes**: removed elementary visual recipes and repetitive default flourishes (cover rings, routine top-right photo chamfers), while sharpening page rhythm, open typography, layered shape anchors, split-bleed migrating titles, Morph focal-subject craft, and photo-shaping restraint (`0bb7e2ca`, `cd404696`, `73338ccc`, `3f185051`, `2ee70edf`, `79ae4348`, `dbcfffd5`).
> **AI Image Generation & Treatment**
> - **Gemini Nano Banana 3 backend**: upgraded the Gemini image backend to Nano Banana 3 with native transparent background support, preferred native transparency for illustration sheets, and updated Nano Banana 3 & OpenAI 2.6 benchmarks and `image-to-pptx` guidance (`c1ec1d10`, `4ce45a91`, `0f3a3783`, `e6896c2d`, `cbebae3f`, `12bfd494`, `80b6b19e`, `6358a540`, `f1c07aeb`).
> …

### [v6.11.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.11.0)
<sub>2026-12-07 · 9d ago</sub>

> This minor release adds per-item transparency, animated GIF, and dependency-ordered reference-image editing directly to `image_gen.py --manifest`, improves native-alpha contact-sheet slicing in `slice_images.py`, fixes a false native table fill-parity block on `style.body_fill` / `style.band_fill`, and bundles Windows UTF-8 and text-wrapping fixes from the community.
> **AI Image Generation & Slicing**
> - **Unified mixed manifests (`image_gen.py`, `backend_openai.py`)**: `image_prompts.json` items now support optional `background` (`auto` | `opaque` | `transparent`), `reference_image` (with automatic DAG wave scheduling when referencing a same-manifest producer and cascade failure if the producer fails), `gif_frames` (2–16, OpenAI GPT Image 2.6+), and `gif_frame_ms`, alongside a single-image CLI `--background` option and per-call `background` overrides in the OpenAI backend (`4db48b29`, `5f8021c2`).
> - **Native-alpha contact-sheet slicing (`slice_images.py`)**: `--strict-alpha` failures on natively transparent sheets no longer sample hidden border RGB or print chroma-key `--bg`/`--tolerance` rerun advice; interior grid dividers that cross content now snap within ±25% of one cell span into nearby ≥2 px transparent (`alpha < 20`) gutters (row-first with column-first fallback), preventing organic silhouettes from clipping across nominal midlines (`ad487b74`, `f0fe791d`).
> **Converter, Quality Checker & CLI**
> - **Native table fill parity (`svg_to_pptx/native_objects/table.py`)**: `_native_table_fill_warnings` now shares `_resolved_table_cell_fill` with the exporter so whole-body or banded fallback rectangles carried by `style.body_fill` / `style.band_fill` no longer emit false fill-projection warnings (`e8950214`).
> …

### [v6.10.1](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.1)
<sub>2026-11-30 · 16d ago</sub>

> This patch release hardens concurrent project source imports, tightens Windows preview-server hosting behavior, redacts Pixabay API keys from error logs, and removes dev-only regression tests from the distributed skill-only ZIP so static skill security scanners no longer trip on test fixtures.
> **Packaging and Security**
> - **Skill-only release ZIP**: excluded `skills/ppt-master/scripts/tests/**` from `ppt-master-skill-v6.10.1.zip` (tests remain in the Git repository and full source archives) and replaced the `/etc/passwd` placeholder in `test_web_to_md_security.py` with `file:///fixture/example.txt` while keeping all URL-rejection and response-close assertions intact (#360, `6b01ba10`).
> - **Image search**: redacted Pixabay's query-string `key` parameter in `_try_provider` error messages so failed HTTP or transport requests never leak API credentials to stderr or error summaries (`758f825d`).
> **Project Management and Local Servers**
> - **Source import**: serialized overlapping `project_manager.py import-sources` runs per project with OS-level locking (`fcntl.flock` on POSIX, `msvcrt.locking` on Windows) to prevent filename collisions under `sources/` and lost updates to `images/image_manifest.json` (#359 by @jaewon0502, `f67aa5cf`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [chore(release): bump version to 7.2.0](https://github.com/hugohe3/ppt-master/commit/5d146fca59fa812de134feaf4e3d8c60a4b9c0f1) | hugohe3 |
| 2026-12-16 | [fix: harden preset shorthand, live preview, and icon asset guards (ro…](https://github.com/hugohe3/ppt-master/commit/5d3afd40a9bdd36a6f587b5e7db5378ee47f875c) | hugohe3 |
| 2026-12-16 | [docs: sync text-image-fill crop and preset shorthand hardening contract](https://github.com/hugohe3/ppt-master/commit/dc679e328713e9ab4d12039358ab474902cf78c7) | hugohe3 |
| 2026-12-16 | [fix(shapes,editor): harden preset shorthand expansion, live preview d…](https://github.com/hugohe3/ppt-master/commit/0feabf3913eb663d7241510b138b23bf3d9fd98d) | hugohe3 |
| 2026-12-16 | [docs(prompts): fix text-image-fill handoff, R17 pointer, and preset s…](https://github.com/hugohe3/ppt-master/commit/452417b22d1982b6c2ede71442c70e8d28502d4d) | hugohe3 |
| 2026-12-16 | [feat(shapes): add inline data-pptx-preset shorthand, expand CLI, and …](https://github.com/hugohe3/ppt-master/commit/47c94a739e15d51a34ff5b9c06f3a049727d9f96) | hugohe3 |
| 2026-12-16 | [docs(planning): load Executor expression-capability vocabularies in S…](https://github.com/hugohe3/ppt-master/commit/bff52eec5a9e9420d7598792fbcf38273d575e40) | hugohe3 |
| 2026-12-16 | [docs(planning): surface pre-authoring visual capabilities, continuity…](https://github.com/hugohe3/ppt-master/commit/5d542f6b8b7d9523aeddb7847646f126638a28cb) | hugohe3 |
| 2026-12-16 | [feat(quality-gate): add factual image-treatment receipt and fix check…](https://github.com/hugohe3/ppt-master/commit/18b070b2cdb5ca835c1a854f5b5e4d97998c0478) | hugohe3 |
| 2026-12-16 | [docs(prompts): address adversarial review findings on vision fallback…](https://github.com/hugohe3/ppt-master/commit/561c9da04121287fc3bca41ed5f4cd54cf60450e) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
