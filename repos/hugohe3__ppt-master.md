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
| ⭐ **Stars** | 86.2k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [1](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 143.9 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1)
<sub>2026-12-22 · today</sub>

> This maintenance and polish release hardens `v8.0.0` across authoring craft, Python slide-composition expressiveness, native PowerPoint export fidelity, and Confirm UI ergonomics based on extensive multi-model validation (DeepSeek, GPT-6.3-Astra, Gemini 4 Neon, and Claude Sonnet 5.5).
> **Authoring Craft, Modular Scripts & Visual Quality Guards**
> - **Default typography & spacing restoration**: restored recommended 1280×720 5-role body baselines (`text 20 / balanced 24 / presentation 28 px`), tone-matched CJK/Latin font pairings (avoiding `Georgia` old-style numerals on data slides), `>= 4.5:1` auto-derived `dk2`/`lt2` theme contrast floors, and categorized typography diagnostics in `quick-verify` (`eb2f1209`, `7138e26f`).
> - **Modular slide script organization & v7 aesthetic curation**: introduced flat 4–5 slide section modules (`deck_common.py` + `slides_01_05.py`… + thin lazy-importing `build_slides.py`) for `≥6`-slide decks, eliminating monolithic script rewrites while restoring high-value editorial rhythm and visual richness floors (`cd88618c`, `411c26bf`, `09eb8a74`).
> - **Layout & visual-craft checkers**: added `text_container_overflow`, `crowded_sibling_panels`, `near_axis_slanted_line`, `rule_crosses_text`, `cjk_orphan_wrap`, `deck_table_overuse`, `deck_flat_visual_craft`, and blocking `opaque_pattern_occludes_background` validation to catch LibreOffice-masked PowerPoint cover defects (`7138e26f`, `411c26bf`).
> - **Quick Mode craft unblocking**: clarified `_CARD` `rx=8` rounded corners and `align` anchor semantics, encouraged proactive visual asset prep (maps with `--coords-out` callouts, icons, bespoke hero/closing anchors), and separated mechanical export retries from the visual-polish pass (`09eb8a74`).
> …

### [v8.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.0)
<sub>2026-12-21 · today</sub>

> This major release restructures PPT Master around modern frontier model capabilities, cutting token usage and wall-clock latency sharply while improving native PowerPoint fidelity and layout stability. Upgrading to `v8.x` is strongly recommended for all users: **Quick Mode** is now the default one-pass authoring workflow (planning and slide authoring unified without standalone planning artifacts), **Guided Mode** is redesigned as a constraint-first board where every unspecified dimension defaults to **Unrestricted**, **`svg_slide.py`** brings a compact Python slide-composition contract with auto-derived PowerPoint themes, **`quick-verify`** consolidates expansion, checking, notes, animations, draft export, LibreOffice preview, and delivery checks into one command, and **`inspect-reference`** enables one-off visual reference PPTX workflows without creating reusable template workspaces.
> **Unified Quick Mode & `svg_slide.py` Authoring**
> - **One-pass Quick Mode (default)**: unified planning and slide authoring under `workflows/profiles/quick-generate.md`, eliminating standalone planning bundles (`design_spec.md` / `spec_lock.md` / `confirm_ui/`) and upfront style-catalog preloading while keeping all native PowerPoint capabilities accessible on demand (`b9ff2424`, `c7346e9b`, `acf36fef`, `ca4f01a8`).
> - **Compact Python slide composer (`svg_slide.py`)**: added standalone grid, layout, typography, scrim, gradient, pattern, shadow/glow, preset shape, connector, Boolean contour, icon, formula, hyperlink, diagram (`Slide.diagram()`), and native chart/table bridge (`Slide.native_object()`) APIs with atomic hash-tracked `Slide.save()` (`5d70c904`, `24f15c35`, `b32bfd62`, `dc72b669`, `1715fc30`, `df91545d`).
> - **Modular long-deck authoring & auto-derived themes**: added clean multi-module guidance (`deck_common.py` + section modules + thin `build_slides.py`) for 20+ slide decks, and automatic native PowerPoint `theme1.xml` color/font derivation for flat Quick Mode exports and authored structured PPTXs (`acb32afa`, `1715fc30`, `7340679f`).
> **Constraint-First Guided Mode & Confirm UI Redesign**
> …

### [v7.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.4.0)
<sub>2026-12-20 · 2d ago</sub>

> This minor release adds procedural vector drafting (`svg_draft.py`) with Booleans, Excalidraw-style rough sketches, and unified isometric projection; a pure-Python Mermaid-to-native-PowerPoint compiler (`mermaid_to_svg.py`); global and regional administrative maps (`geo_map.py`) with per-region native-editable fragments and thematic fills; isolated LibreOffice preview bundles and contact sheets (`pptx_preview.py`, `visual_review.py --contact-sheet`); ODP round-trip motion and animation-ergonomics delivery checks (`pptx_delivery_check.py`); authoritative archival URL ingestion (`image_search.py --from-url`); endpoint-bound native connectors; and comprehensive prompt streamlining across all routes.
> **Procedural Vector Drafting (`svg_draft.py`), Booleans & Mermaid Compiler (`mermaid_to_svg.py`)**
> - **Procedural vector drafting & file components**: added `svg_draft.py` with `svg_draft.py preview`, two-stage drafting support, project-local `svg_components.py expand` (supporting `"file"` fragments and non-empty `data-pptx-shape-name` on ordinary shape elements), pure-Python Excalidraw-style rough sketch / hachure primitives, `Draft.boolean(...)` (`skia-pathops`), and unified `angle_deg`/`scale`/`z_scale` across `iso_project`, `iso_box`, and `iso_slab` (`4d6a4257`, `4d57f023`, `0d29da9c`, `7196d2ce`, `b8a96cca`, `b912e295`).
> - **Pure-Python Mermaid subset compiler**: added `mermaid_to_svg.py` (`describe`, `render`, `expand`) compiling flowcharts, sequences, and architectures directly into editable Office preset shapes and endpoint-bound native connectors (`554971cf`).
> - **Expressive native presets & endpoint-bound connectors**: activated expressive Office preset shapes across planning, Draft, and `preset_shape_svg.py expand`, fixed `lineInv` connectors and preset text-layout semantics, and added authored SVG endpoint-bound native connector support (`a:stCxn`/`a:endCxn`) across `svg_to_pptx`, `diagram_layout`, and delivery checks (`6c85fbf0`, `de4d0172`, `90cb3ab8`, `220aa19b`).
> **Geographic Basemaps & Native-Editable Regional Maps (`geo_map.py`)**
> …

### [v7.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.3.0)
<sub>2026-12-17 · 4d ago</sub>

> This minor release introduces a pure-Python PowerPoint-native structural infographic layout engine (`diagram_fragment_svg.py`), a unified parametric Chart/Table generator with declarative in-place `expand` and bilingual recall (`data_visual_svg.py`, `visualization_recall.py`), major East-Asian typography and font-metric precision upgrades, programmatic visual assets with offline Natural Earth maps (`geo_map.py`), expanded Alibaba Cloud Model Studio / DashScope image generation, and comprehensive OOXML hardening.
> **Native Structural Infographic Engine (`diagram_fragment_svg.py`)**
> - **39 pure-Python PowerPoint-native layouts across 11 structural families**: added `diagram_fragment_svg.py` and modular solvers under `skills/ppt-master/scripts/diagram_layout/` covering `sequence` (`standard`, `roadmap`, `ascending-steps`, `zigzag-diamonds`, `winding-road`, `funnel`, `color-snake`, `stairs-front`, `waterfall`, `zigzag-vertical`, `interaction`, `filter-mesh`, `ribbon-overlap`, `cylinders-3d`, `ascending-stairs-3d`, `zigzag-pucks-3d`, `mountain`), `hierarchy` (`top-down`, `left-right`, `mindmap`, `architecture`), `swimlane`, `cycle` (`circle-arrows`, `segmented-ring` inside/outside, `ring`, `radial`), `quadrant` (`grid`, `quarter-circular`), `pyramid`, `compare` (`paired-cards`, `mirror-bars`, `opposing-arrows`, `venn`, `hierarchy-left-right`), `grid`, `columns` (`banner-columns`, `pillar-cards`), `relation` (`network`, `dagre-flow`), and `wordcloud` (`bb7d960c`, `1bf51052`, `313aa7f0`, `cfb03d19`, `8d138ae2`, `d90901a3`).
> - **17 orthogonal item styles & single-object native PowerPoint geometry**: added `theme.palette` automatic tint/contrast derivation, `theme.shadow` (`a:outerShdw`), rich styles (`badge-card`, `icon-medallion`, `ribbon-step`, `capsule`, `underline`, `circular-progress`, `progress-card`, `indexed-card`, `done-list`, `candy-card`, etc.), real Office presets (`blockArc`, `trapezoid`, `can`, `cube`, `parallelogram`, `rightArrow`, `leftArrow`, `diamond`, `triangle`), and single-object connectors (`straightConnector1` `<p:cxnSp>`, fixed-rail `bentConnector3`/`5` `<p:sp>`) with genuine `<a:tailEnd>`/`<a:headEnd>` arrowheads (`878a16b7`, `9c262df9`, `044c1690`).
> - **Offline bilingual semantic recall & Reference-not-Lock integration**: added `diagram_fragment_svg.py recall --tag "..."` (prioritizing native `blockArc` cycle variants for closed-loop queries) and minimal zero-budget-increase wiring in `plan-core.md` and `executor-base.md` (`53c76112`, `6e1a6828`, `df64a773`, `71fc23ee`).
> **Unified Chart & Table Generator (`data_visual_svg.py`) & Bilingual Recall**
> …

### [v7.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.2.0)
<sub>2026-12-16 · 6d ago</sub>

> This minor release introduces inline `data-pptx-preset` authoring shorthand with idempotent CLI expansion and instant Live Preview rendering, expands Strategist Stage-2 capability awareness and Executor contour/image-evidence co-decision, adds a factual `[CARRIERS]` image-treatment receipt to the quality gate, hardens cross-process SVG writes and icon-asset guards across the pipeline, and includes community & source-handling fixes.
> **Native Preset Shorthand & Live Preview**
> - **Inline `data-pptx-preset` shorthand & idempotent `expand` CLI**: authors can now write empty SVG-namespace `<rect data-pptx-preset="..."/>` (shapes/connectors) and `<clipPath id="..." data-pptx-preset="..." data-pptx-frame="..."/>` (single-contour image clips) directly in slide SVGs and expand them in place via `preset_shape_svg.py expand <path>` using namespace-aware Expat raw-byte span replacement that preserves line endings, comments, and editor annotations (`47c94a73`, `0feabf39`).
> - **Instant Live Preview rendering & concurrency hardening**: `svg_editor/server.py` expands preset shorthands in memory for immediate previewing, binds editor snapshots to `source_digest` (`409` on drift across edit, annotate, delete, undo, replay, and save-all), guards atomic preset child layers from destructive direct edits, and shares cooperative cross-process file locking plus symlink/junction guards (`svg_write_guard.py`) with `preset_shape_svg.py expand` and `stamp_native_fallbacks.py` (`47c94a73`, `0feabf39`, `5d3afd40`).
> - **End-to-end shorthand & icon-asset guards**: unexpanded shorthands are rejected across `svg_quality_checker.py` (including roundtrip and `icons/`), `shape_boolean_svg.py`, `stamp_native_fallbacks.py`, `finalize_svg.py`, and `svg_to_pptx.py` (including post-resource injection and nested SVG images/data URIs), and authored presets/shorthands are disallowed inside `icons/` assets and local `<use>`-referenced subtrees (`0feabf39`, `5d3afd40`, `dc679e32`).
> **Planning Awareness, Shape/Image Craft & Quality Gate**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [chore(release): bump version to 8.0.1](https://github.com/hugohe3/ppt-master/commit/9b53ddce7a1ddbe30048522488bb605718b216f2) | hugohe3 |
| 2026-12-22 | [Unblock visual craft finish, clarify _CARD anchors/rx, and emit Offic…](https://github.com/hugohe3/ppt-master/commit/09eb8a747b2172fdad5bb0cb112dd43dcc0e6aaf) | hugohe3 |
| 2026-12-22 | [Add visual craft floors, CJK orphan/table-overuse checks, and opaque …](https://github.com/hugohe3/ppt-master/commit/411c26bf7a1dfe3ffe85d8b024fc5b38b81a948f) | hugohe3 |
| 2026-12-22 | [Add Wave 2 svg_slide authoring APIs and sync capability docs](https://github.com/hugohe3/ppt-master/commit/8c12d6c41ca40a3d4d3d71be6ac2ed06a11c1a8b) | hugohe3 |
| 2026-12-22 | [Fix Wave 1 fidelity and silent-degradation bugs and align prompt capa…](https://github.com/hugohe3/ppt-master/commit/cc9d703eaa0e27f2bb066476a10ee26e8223e23f) | hugohe3 |
| 2026-12-22 | [Add v7 aesthetic curation, modular slide script layout, and svg_slide…](https://github.com/hugohe3/ppt-master/commit/cd88618cccc120a43d5e09267dea6e41d89e083f) | hugohe3 |
| 2026-12-22 | [Restore default typography scales, tone-matched font pairings, and co…](https://github.com/hugohe3/ppt-master/commit/eb2f120958e35c3c72c7eaea6c95473947c05463) | hugohe3 |
| 2026-12-22 | [Harden v8 authoring craft, layout guards, Confirm UI catalogs, and 22…](https://github.com/hugohe3/ppt-master/commit/7138e26f6b7f1d5b8f2209e0dd5b23c67566d284) | hugohe3 |
| 2026-12-21 | [chore(release): bump version to 8.0.0](https://github.com/hugohe3/ppt-master/commit/d643acb3e500deafd46ad53f05a6b540fc96c725) | hugohe3 |
| 2026-12-21 | [Add single-owner source-authority rule and clean up cross-route workf…](https://github.com/hugohe3/ppt-master/commit/6077af03b91f8ee9da1bcb065584a29cb6041108) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
