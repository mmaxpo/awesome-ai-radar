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
| ⭐ **Stars** | 87.4k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 145.9 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0)
<sub>2026-12-27 · yesterday</sub>

> This feature release restores direct hand-written native SVG authoring with full 10-dimension mental planning and mutable `(Reference)` defaults, adds end-to-end source-to-OOXML data reconciliation, selection-scoped live-preview editing with rollback, visual diagnostics and cross-slide rhythm analysis, compact round-trip native text editing, ink-height OCR calibration, and configurable Google Cloud Vertex AI support for Gemini image generation.
> **Authoring Workflow, Planning & Visual Craft**
> - **Direct native SVG authoring & per-slide composition**: switched flat Generate back to serial hand-written native SVG by default (keeping `svg_slide.py` as an optional Python helper), expanded inline diagram declarations, and removed rigid composition quotas while keeping explicit layout requirements (`173abeb0`, `b7b4a611`, `609523eb`).
> - **Full 10-dimension planning with mutable `(Reference)` lock semantics**: restored full 10-dimension `design_spec` thinking in both Quick Mode (silent, in-context) and Guided Mode (written `design_spec.md` where open AI-authored choices carry `(Reference)` and `compile-lock` locks only explicit restrictions), restored open `>=3` multi-style reference exploration, and hardened `(Reference)` consumers (`9e4cfc8f`, `73a11371`, `82b27097`, `e38847de`).
> - **Framing telemetry & open-layout craft**: added objective framing telemetry (`[CARRIERS]`) to `svg_quality_checker.py` and `quick-verify`, frameless diagram `fill=none` support, and open-layout bleed/divider/text-stack primitives in `svg_slide.py` (`e919bc03`, `481a1363`, `77c1b65c`).
> - **Image prompt realism guard**: blocked cross-scene `reference_image` cloning and reinforced the documentary boundary for real people, landmarks, artworks, and products (`8afb4152`).
> …

### [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0)
<sub>2026-12-25 · 2d ago</sub>

> This feature release streamlines the native-editing profile, closes PPTX-to-SVG roundtrip gaps, upgrades typography and layout spacing verification, strengthens visual restraint and ground-polarity craft across styles, and hardens native chart, table, formula, and PDF/ODP delivery gates — validated across 27 rebuilt/blind-tested gallery decks and 208 test modules (3,095 passing tests).
> **Two-Route Streamlining, Templates & Visual Craft**
> - **Streamlined `edit-native-pptx` profile**: demoted `edit-native-pptx` into a lightweight Quick-first profile under the two top-level routes while preserving source-shell fidelity and native overlay workflows (`080a7fcf`).
> - **High-density research grant defense template**: added a structured research grant defense deck template for technical funding reviews (`e5817cd8`).
> - **Editorial restraint, anti-boxification & ground-polarity consistency**: clarified `Grid`/`Rect` as spatial alignment coordinates (not mandatory card boxes), kept covers, dividers, `presentation`/narrated slides, and cultural/poster/editorial spreads open and breathing while preserving filled cards for meaningful grouping, comparison, dense metrics, and style-led layouts, kept nocturnal/dark-scene decks on unified dark grounds across content slides, removed hardcoded color names from `paper-cut.md`, and aligned fact-ID provenance across `artifact-ownership.md`, `plan-core.md`, and `executor-base.md` while keeping all prompt budgets green (`328ca4ad`, `7012db28`, `4bbbc82c`, `2f948170`).
> - **Quick Mode structured-template safeguard**: added a project-level quality warning and veto when an installed `layout`/`deck` workspace exports flat instead of structured layouts (`a073b9b0`, `328ca4ad`, `76b623d9`).
> …

### [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0)
<sub>2026-12-23 · 5d ago</sub>

> This feature release upgrades visual storytelling, editable multi-photo composition, native PowerPoint picture/text effects, multilingual typography pairings, built-in scrubbed composition studies, and PPTX layout learning — validated across multi-model image-rich benchmarks (Gemini Neon XHigh, Gemini Helium XHigh, DeepSeek-Flash, and Kimi-K3.2-Flash) in both Chinese and English.
> **Visual Intent, Composition Studies & PPTX Layout Learning**
> - **Purpose-to-pictures visual planning (`visual-intent.md`)**: added a compact pre-sourcing planning contract for both Quick Mode and Guided Mode that frames audience, opening/hardest/resolution visual moments, job-driven composition recall, and audience-perspective review without introducing extra forms or quotas (`6d039c93`, `c946276b`, `6cbcd35e`).
> - **Built-in 753-page scrubbed composition study library + one-step `Slide.study()`**: shipped `templates/compositions/business.regions.json` (540 pages) and `templates/compositions/creative.regions.json` (213 pages) — strictly content-free geometry, clip contours, and treatment metadata — queried automatically by read-only `composition_recall.py` and bound directly in reading order via `s.study(catalog, page=N, frame=box)` and `study.photos(...)`, with personal overrides/additions supported under Git-ignored `templates/local/compositions/` (`6d039c93`, `fe4959a3`, `f9e123f8`, `38680da9`).
> - **Filtered PPTX layout learning (`layout_bank.py learn`)**: added single-deck and directory batch learning directly from `.pptx` files into Git-ignored `templates/local/compositions/<stem>.regions.json` with layout/master placeholder geometry inheritance, unified principal-picture inference, automatic filtering of low-value pages (blank/sparse, covers/closings, section dividers, boilerplate/colophon, screenshot dumps, text walls, exploded fragments, and duplicate layouts), optional `--labels` overrides, and strict source-protection/atomic-write guards (`38680da9`).
> **Editable Photo Layouts, Same-Source Detail Views & Native PowerPoint Effects**
> …

### [v8.0.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.2)
<sub>2026-12-22 · 5d ago</sub>

> This polish and capability-activation release builds on `v8.0.1` to eliminate cross-genre visual homogenization, unlock full native PowerPoint capabilities in blind runs, enforce readable body typography, and add optical vertical alignment + layout-balance guards — validated across multi-model blind benchmarks (DeepSeek-Flash and Kimi-K3.2-Flash) including photo-rich decks.
> **Planning, Visual Differentiation & Native Capability Activation**
> - **Mental design planning & catalog-grounded suggestions**: Quick Mode now thinks through a full internal `design_spec` before asset prep and P01 (no `design_spec.md`/`spec_lock.md`, no pause) with bounded 1–2 leaf selective style lookup; Guided Mode reads the three catalog `_index.md` files before Stage 2 to ground 3 non-binding contextual suggestions while keeping `Unrestricted` as default and writing only locked anchors (`08e3b7cb`).
> - **Resident capability menus before P01**: made `preset-shape-vocabulary.md` (187 DrawingML presets & 11 bindable connectors), `chart-vocabulary.md` (32 charts by data relationship), `table-vocabulary.md` (6 tables), and `icons/README.md` resident alongside `executor-base.md` and `svg_slide.py describe`, paired with a «Content Situation → Signature Native Capability» trigger matrix and executable `g.preset()`/`g.connector()`/`g.path()`/`s.diagram()` examples in `_CARD` (`08e3b7cb`).
> - **Per-slide Python modules (`≥6` slides)**: upgraded multi-slide decks from 4–5 page bundles to one independent module per slide (`deck_common.py` + `slide_01.py..slide_NN.py` authored in parallel batches + thin lazy `build_slides.py`), avoiding monolithic script bloat and enabling crisp single-page edits (`08e3b7cb`).
> - **Curated image-rendering & layout guidance**: restored selective 1–2 leaf `image-renderings/<id>.md` lookup before AI image generation (promoting cohesive visual kits via `reference_image` chaining and `slice_images.py` motif sheets while banning generic AI wallpaper clichés) and added explicit triggers to consult `image-layout-patterns.md` on image-led pages (`85e2d9be`).
> …

### [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1)
<sub>2026-12-22 · 6d ago</sub>

> This maintenance and polish release hardens `v8.0.0` across authoring craft, Python slide-composition expressiveness, native PowerPoint export fidelity, and Confirm UI ergonomics based on extensive multi-model validation (DeepSeek, GPT-6.3-Astra, Gemini 4 Neon, and Claude Sonnet 5.5).
> **Authoring Craft, Modular Scripts & Visual Quality Guards**
> - **Default typography & spacing restoration**: restored recommended 1280×720 5-role body baselines (`text 20 / balanced 24 / presentation 28 px`), tone-matched CJK/Latin font pairings (avoiding `Georgia` old-style numerals on data slides), `>= 4.5:1` auto-derived `dk2`/`lt2` theme contrast floors, and categorized typography diagnostics in `quick-verify` (`eb2f1209`, `7138e26f`).
> - **Modular slide script organization & v7 aesthetic curation**: introduced flat 4–5 slide section modules (`deck_common.py` + `slides_01_05.py`… + thin lazy-importing `build_slides.py`) for `≥6`-slide decks, eliminating monolithic script rewrites while restoring high-value editorial rhythm and visual richness floors (`cd88618c`, `411c26bf`, `09eb8a74`).
> - **Layout & visual-craft checkers**: added `text_container_overflow`, `crowded_sibling_panels`, `near_axis_slanted_line`, `rule_crosses_text`, `cjk_orphan_wrap`, `deck_table_overuse`, `deck_flat_visual_craft`, and blocking `opaque_pattern_occludes_background` validation to catch LibreOffice-masked PowerPoint cover defects (`7138e26f`, `411c26bf`).
> - **Quick Mode craft unblocking**: clarified `_CARD` `rx=8` rounded corners and `align` anchor semantics, encouraged proactive visual asset prep (maps with `--coords-out` callouts, icons, bespoke hero/closing anchors), and separated mechanical export retries from the visual-polish pass (`09eb8a74`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(elements): add inline raw-SVG connect shorthand, structural hand…](https://github.com/hugohe3/ppt-master/commit/70c79e6f19d09583291b1c9bf26d406775ce210c) | hugohe3 |
| 2026-12-28 | [feat(elements): add studio cutout, chart annotations, bindable connec…](https://github.com/hugohe3/ppt-master/commit/b2b44dfd7e3b2ac1b62cd722aec4236e9d4b8e4c) | hugohe3 |
| 2026-12-28 | [feat(elements): diversify composition recall, surface Morph candidate…](https://github.com/hugohe3/ppt-master/commit/d10fc9e7008c32aaa4fb9e99b57afdfb7b481c7a) | hugohe3 |
| 2026-12-27 | [fix(images): surface resolved backend first and welcome visual ground…](https://github.com/hugohe3/ppt-master/commit/cd1a7004be45eed9692b63d554f09d381dd6d8eb) | hugohe3 |
| 2026-12-27 | [feat(prompts): require visual grounding on text-only briefs and bar c…](https://github.com/hugohe3/ppt-master/commit/87372d10e2275f7dbba8147f08f06693c917b3d6) | hugohe3 |
| 2026-12-27 | [feat(composition-recall,quick-generate): add filtered list previews, …](https://github.com/hugohe3/ppt-master/commit/abdb748e9e85ef6f84de386d61f1fdb31baa67fa) | hugohe3 |
| 2026-12-27 | [feat(composition-recall,svg-slide): surface silhouette previews and a…](https://github.com/hugohe3/ppt-master/commit/13a2e3bd0de415f586db0a73316192f3ade61ddd) | hugohe3 |
| 2026-12-27 | [feat(animations): clarify fly-in origin sides and scrolling-strip Mor…](https://github.com/hugohe3/ppt-master/commit/5d14b5011920975b50eccc9b7e7399fa31339d32) | hugohe3 |
| 2026-12-27 | [feat(composition-recall): group built-in studies by layout method](https://github.com/hugohe3/ppt-master/commit/20cbca93fbe63997e4566d5adb5c7a93edeea905) | hugohe3 |
| 2026-12-27 | [feat(composition-recall): reuse curated layouts across photo sets](https://github.com/hugohe3/ppt-master/commit/e1286b7566cc0cf3b3f1ce314e504296c334687f) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
