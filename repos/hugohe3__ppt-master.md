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
| ⭐ **Stars** | 85.6k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [3](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 96% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v7.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.3.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 142.9 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v7.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.3.0)
<sub>2026-12-17 · yesterday</sub>

> This minor release introduces a pure-Python PowerPoint-native structural infographic layout engine (`diagram_fragment_svg.py`), a unified parametric Chart/Table generator with declarative in-place `expand` and bilingual recall (`data_visual_svg.py`, `visualization_recall.py`), major East-Asian typography and font-metric precision upgrades, programmatic visual assets with offline Natural Earth maps (`geo_map.py`), expanded Alibaba Cloud Model Studio / DashScope image generation, and comprehensive OOXML hardening.
> **Native Structural Infographic Engine (`diagram_fragment_svg.py`)**
> - **39 pure-Python PowerPoint-native layouts across 11 structural families**: added `diagram_fragment_svg.py` and modular solvers under `skills/ppt-master/scripts/diagram_layout/` covering `sequence` (`standard`, `roadmap`, `ascending-steps`, `zigzag-diamonds`, `winding-road`, `funnel`, `color-snake`, `stairs-front`, `waterfall`, `zigzag-vertical`, `interaction`, `filter-mesh`, `ribbon-overlap`, `cylinders-3d`, `ascending-stairs-3d`, `zigzag-pucks-3d`, `mountain`), `hierarchy` (`top-down`, `left-right`, `mindmap`, `architecture`), `swimlane`, `cycle` (`circle-arrows`, `segmented-ring` inside/outside, `ring`, `radial`), `quadrant` (`grid`, `quarter-circular`), `pyramid`, `compare` (`paired-cards`, `mirror-bars`, `opposing-arrows`, `venn`, `hierarchy-left-right`), `grid`, `columns` (`banner-columns`, `pillar-cards`), `relation` (`network`, `dagre-flow`), and `wordcloud` (`bb7d960c`, `1bf51052`, `313aa7f0`, `cfb03d19`, `8d138ae2`, `d90901a3`).
> - **17 orthogonal item styles & single-object native PowerPoint geometry**: added `theme.palette` automatic tint/contrast derivation, `theme.shadow` (`a:outerShdw`), rich styles (`badge-card`, `icon-medallion`, `ribbon-step`, `capsule`, `underline`, `circular-progress`, `progress-card`, `indexed-card`, `done-list`, `candy-card`, etc.), real Office presets (`blockArc`, `trapezoid`, `can`, `cube`, `parallelogram`, `rightArrow`, `leftArrow`, `diamond`, `triangle`), and single-object connectors (`straightConnector1` `<p:cxnSp>`, fixed-rail `bentConnector3`/`5` `<p:sp>`) with genuine `<a:tailEnd>`/`<a:headEnd>` arrowheads (`878a16b7`, `9c262df9`, `044c1690`).
> - **Offline bilingual semantic recall & Reference-not-Lock integration**: added `diagram_fragment_svg.py recall --tag "..."` (prioritizing native `blockArc` cycle variants for closed-loop queries) and minimal zero-budget-increase wiring in `plan-core.md` and `executor-base.md` (`53c76112`, `6e1a6828`, `df64a773`, `71fc23ee`).
> **Unified Chart & Table Generator (`data_visual_svg.py`) & Bilingual Recall**
> …

### [v7.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.2.0)
<sub>2026-12-16 · 2d ago</sub>

> This minor release introduces inline `data-pptx-preset` authoring shorthand with idempotent CLI expansion and instant Live Preview rendering, expands Strategist Stage-2 capability awareness and Executor contour/image-evidence co-decision, adds a factual `[CARRIERS]` image-treatment receipt to the quality gate, hardens cross-process SVG writes and icon-asset guards across the pipeline, and includes community & source-handling fixes.
> **Native Preset Shorthand & Live Preview**
> - **Inline `data-pptx-preset` shorthand & idempotent `expand` CLI**: authors can now write empty SVG-namespace `<rect data-pptx-preset="..."/>` (shapes/connectors) and `<clipPath id="..." data-pptx-preset="..." data-pptx-frame="..."/>` (single-contour image clips) directly in slide SVGs and expand them in place via `preset_shape_svg.py expand <path>` using namespace-aware Expat raw-byte span replacement that preserves line endings, comments, and editor annotations (`47c94a73`, `0feabf39`).
> - **Instant Live Preview rendering & concurrency hardening**: `svg_editor/server.py` expands preset shorthands in memory for immediate previewing, binds editor snapshots to `source_digest` (`409` on drift across edit, annotate, delete, undo, replay, and save-all), guards atomic preset child layers from destructive direct edits, and shares cooperative cross-process file locking plus symlink/junction guards (`svg_write_guard.py`) with `preset_shape_svg.py expand` and `stamp_native_fallbacks.py` (`47c94a73`, `0feabf39`, `5d3afd40`).
> - **End-to-end shorthand & icon-asset guards**: unexpanded shorthands are rejected across `svg_quality_checker.py` (including roundtrip and `icons/`), `shape_boolean_svg.py`, `stamp_native_fallbacks.py`, `finalize_svg.py`, and `svg_to_pptx.py` (including post-resource injection and nested SVG images/data URIs), and authored presets/shorthands are disallowed inside `icons/` assets and local `<use>`-referenced subtrees (`0feabf39`, `5d3afd40`, `dc679e32`).
> **Planning Awareness, Shape/Image Craft & Quality Gate**
> …

### [v7.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.1.0)
<sub>2026-12-14 · 4d ago</sub>

> This minor release aligns **Default Generate** and **Quick Generate** so both proactively include **Speaker Notes** and curated **Custom Animations** (`animations.json` with calm entrances and Morph continuity) by default, synchronizes all non-default routes and stages with the v7.0.0 architecture, hardens Beautify 1:1 data verification, canonical bounds & export gates, and companion-source imports, and includes a community style refinement for `mbb-consulting`.
> **Default & Quick Production Defaults**
> - **Speaker Notes & Custom Animations enabled by default across Generate**: unified ordinary Default Generate and Quick Generate so both proactively generate Speaker Notes and curated `animations.json` choreography (`proactive_speaker_notes: true`, `proactive_custom_animations: true`, `proactive_narration_audio: false` across Confirm UI server, 4-language frontend toggles, and workflows), while keeping `Image to PPTX` reconstruction, `Beautify` preservation defaults, Narration Audio (`false`), and standalone `svg_to_pptx.py` CLI exports without a sidecar (`fade` transition / `none` object builds) unchanged (`4bae13b2`).
> - **Quick speaker-notes embedding by default**: `svg_to_pptx.py --quick-generate` now embeds `notes/` files automatically whenever present (`--no-notes` opts out; `--with-notes` remains accepted for compatibility; missing `notes/` creates no empty notes slides) (`4bae13b2`).
> **Route Synchronization & Prompt Governance**
> - **Non-default routes & stages synced to v7.0.0**: aligned Quick Generate, Beautify PPTX, Image to PPTX, Create Template, Edit Native PPTX, Resume, Audio/Video handoff, governance docs, and `prompt_audit_manifest.json` (including cumulative default-motion load sets for Default and Quick) with the resident 20-file Executor capability bundle and single-owner rules (`413d997c`, `4bae13b2`).
> …

### [v7.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.0.0)
<sub>2026-12-14 · 5d ago</sub>

> This major release overhauls PPT Master's authoring prompt architecture (deep-cutting prompt overhead while making all 20 universal PowerPoint capability modules always-read for Executor), upgrades the default Gemini image backend to **Nano Banana 3** with native transparency support, lands a 38-item systemic hardening pass across DrawingML shapes, charts, tables, text layout, and animations, and includes 8 community fixes for source conversion, notes matching, Windows paths, and Codex CLI plugin discovery.
> **Prompt Architecture & Authoring Craft Overhaul**
> - **Always-read PowerPoint capability layer**: trimmed compliance tax and deep-cut prompt bloat (-52.9k tokens in the second-cut pass), then promoted all 20 universal PPT authoring references and an upfront PowerPoint capability map to always-read for Executor so every model starts with full visibility into shapes, effects, charts, tables, icons, formulas, hyperlinks, and narration (`333a10f4`, `aaf04a60`, `6fb3788e`, `dea20f3f`).
> - **Craft over mechanical recipes**: removed elementary visual recipes and repetitive default flourishes (cover rings, routine top-right photo chamfers), while sharpening page rhythm, open typography, layered shape anchors, split-bleed migrating titles, Morph focal-subject craft, and photo-shaping restraint (`0bb7e2ca`, `cd404696`, `73338ccc`, `3f185051`, `2ee70edf`, `79ae4348`, `dbcfffd5`).
> **AI Image Generation & Treatment**
> - **Gemini Nano Banana 3 backend**: upgraded the Gemini image backend to Nano Banana 3 with native transparent background support, preferred native transparency for illustration sheets, and updated Nano Banana 3 & OpenAI 2.6 benchmarks and `image-to-pptx` guidance (`c1ec1d10`, `4ce45a91`, `0f3a3783`, `e6896c2d`, `cbebae3f`, `12bfd494`, `80b6b19e`, `6358a540`, `f1c07aeb`).
> …

### [v6.11.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.11.0)
<sub>2026-12-07 · 12d ago</sub>

> This minor release adds per-item transparency, animated GIF, and dependency-ordered reference-image editing directly to `image_gen.py --manifest`, improves native-alpha contact-sheet slicing in `slice_images.py`, fixes a false native table fill-parity block on `style.body_fill` / `style.band_fill`, and bundles Windows UTF-8 and text-wrapping fixes from the community.
> **AI Image Generation & Slicing**
> - **Unified mixed manifests (`image_gen.py`, `backend_openai.py`)**: `image_prompts.json` items now support optional `background` (`auto` | `opaque` | `transparent`), `reference_image` (with automatic DAG wave scheduling when referencing a same-manifest producer and cascade failure if the producer fails), `gif_frames` (2–16, OpenAI GPT Image 2.6+), and `gif_frame_ms`, alongside a single-image CLI `--background` option and per-call `background` overrides in the OpenAI backend (`4db48b29`, `5f8021c2`).
> - **Native-alpha contact-sheet slicing (`slice_images.py`)**: `--strict-alpha` failures on natively transparent sheets no longer sample hidden border RGB or print chroma-key `--bg`/`--tolerance` rerun advice; interior grid dividers that cross content now snap within ±25% of one cell span into nearby ≥2 px transparent (`alpha < 20`) gutters (row-first with column-first fallback), preventing organic silhouettes from clipping across nominal midlines (`ad487b74`, `f0fe791d`).
> **Converter, Quality Checker & CLI**
> - **Native table fill parity (`svg_to_pptx/native_objects/table.py`)**: `_native_table_fill_warnings` now shares `_resolved_table_cell_fill` with the exporter so whole-body or banded fallback rectangles carried by `style.body_fill` / `style.band_fill` no longer emit false fill-projection warnings (`e8950214`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Make PDF delivery text check independent of fallback-font draw order](https://github.com/hugohe3/ppt-master/commit/76eee170649692a55dba5eea6c172a8cedca9483) | hugohe3 |
| 2026-12-19 | [Fix preset text-layout semantics, single-preset components, and align…](https://github.com/hugohe3/ppt-master/commit/220aa19b2ac534d508af92e3778d56a05ded3eda) | hugohe3 |
| 2026-12-19 | [Activate expressive native preset shapes across planning, Draft, expa…](https://github.com/hugohe3/ppt-master/commit/90cb3ab8f9a9ac41bf115e3b0f9a96a21b14724d) | hugohe3 |
| 2026-12-19 | [feat: add pure-Python Mermaid subset compiler emitting native presets…](https://github.com/hugohe3/ppt-master/commit/554971cf2bb2885b88df29a1d916148c8f6dd057) | hugohe3 |
| 2026-12-19 | [feat: add web_to_md selective image fallback, stacked bar segment lab…](https://github.com/hugohe3/ppt-master/commit/5e731c49c0d3ae62ab8cea097082a45b03f3778b) | hugohe3 |
| 2026-12-19 | [feat(svg-draft): add pure-Python Excalidraw-style rough sketch and ha…](https://github.com/hugohe3/ppt-master/commit/b8a96ccac28bcd6379613a93fdd9c81aafd527a0) | hugohe3 |
| 2026-12-19 | [feat: add Native-ready preflight, checker --receipt json, icon search…](https://github.com/hugohe3/ppt-master/commit/7c30328015ae7a61b35f16145c03eb71ec013c0f) | hugohe3 |
| 2026-12-19 | [feat: add boolean describe/expand, Draft.boolean, and proactive prese…](https://github.com/hugohe3/ppt-master/commit/7196d2ce74aa0a16e7bd650f734019f1e1b794e9) | hugohe3 |
| 2026-12-19 | [fix(image-search): reject zero-match required_terms noise and stop ea…](https://github.com/hugohe3/ppt-master/commit/5286e184c60c08012a68517f25bda13b8eb40ad2) | hugohe3 |
| 2026-12-19 | [feat: enable two-stage procedural SVG drafting with preview and plug …](https://github.com/hugohe3/ppt-master/commit/0d29da9cba73db1b76ea502d7f188e22dfcfa59d) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
