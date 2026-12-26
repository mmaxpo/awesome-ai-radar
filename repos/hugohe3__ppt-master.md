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
| ⭐ **Stars** | 87.0k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [8](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 144.3 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0)
<sub>2026-12-25 · today</sub>

> This feature release streamlines the native-editing profile, closes PPTX-to-SVG roundtrip gaps, upgrades typography and layout spacing verification, strengthens visual restraint and ground-polarity craft across styles, and hardens native chart, table, formula, and PDF/ODP delivery gates — validated across 27 rebuilt/blind-tested gallery decks and 208 test modules (3,095 passing tests).
> **Two-Route Streamlining, Templates & Visual Craft**
> - **Streamlined `edit-native-pptx` profile**: demoted `edit-native-pptx` into a lightweight Quick-first profile under the two top-level routes while preserving source-shell fidelity and native overlay workflows (`080a7fcf`).
> - **High-density research grant defense template**: added a structured research grant defense deck template for technical funding reviews (`e5817cd8`).
> - **Editorial restraint, anti-boxification & ground-polarity consistency**: clarified `Grid`/`Rect` as spatial alignment coordinates (not mandatory card boxes), kept covers, dividers, `presentation`/narrated slides, and cultural/poster/editorial spreads open and breathing while preserving filled cards for meaningful grouping, comparison, dense metrics, and style-led layouts, kept nocturnal/dark-scene decks on unified dark grounds across content slides, removed hardcoded color names from `paper-cut.md`, and aligned fact-ID provenance across `artifact-ownership.md`, `plan-core.md`, and `executor-base.md` while keeping all prompt budgets green (`328ca4ad`, `7012db28`, `4bbbc82c`, `2f948170`).
> - **Quick Mode structured-template safeguard**: added a project-level quality warning and veto when an installed `layout`/`deck` workspace exports flat instead of structured layouts (`a073b9b0`, `328ca4ad`, `76b623d9`).
> …

### [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0)
<sub>2026-12-23 · 3d ago</sub>

> This feature release upgrades visual storytelling, editable multi-photo composition, native PowerPoint picture/text effects, multilingual typography pairings, built-in scrubbed composition studies, and PPTX layout learning — validated across multi-model image-rich benchmarks (Gemini Neon XHigh, Gemini Helium XHigh, DeepSeek-Flash, and Kimi-K3.2-Flash) in both Chinese and English.
> **Visual Intent, Composition Studies & PPTX Layout Learning**
> - **Purpose-to-pictures visual planning (`visual-intent.md`)**: added a compact pre-sourcing planning contract for both Quick Mode and Guided Mode that frames audience, opening/hardest/resolution visual moments, job-driven composition recall, and audience-perspective review without introducing extra forms or quotas (`6d039c93`, `c946276b`, `6cbcd35e`).
> - **Built-in 753-page scrubbed composition study library + one-step `Slide.study()`**: shipped `templates/compositions/business.regions.json` (540 pages) and `templates/compositions/creative.regions.json` (213 pages) — strictly content-free geometry, clip contours, and treatment metadata — queried automatically by read-only `composition_recall.py` and bound directly in reading order via `s.study(catalog, page=N, frame=box)` and `study.photos(...)`, with personal overrides/additions supported under Git-ignored `templates/local/compositions/` (`6d039c93`, `fe4959a3`, `f9e123f8`, `38680da9`).
> - **Filtered PPTX layout learning (`layout_bank.py learn`)**: added single-deck and directory batch learning directly from `.pptx` files into Git-ignored `templates/local/compositions/<stem>.regions.json` with layout/master placeholder geometry inheritance, unified principal-picture inference, automatic filtering of low-value pages (blank/sparse, covers/closings, section dividers, boilerplate/colophon, screenshot dumps, text walls, exploded fragments, and duplicate layouts), optional `--labels` overrides, and strict source-protection/atomic-write guards (`38680da9`).
> **Editable Photo Layouts, Same-Source Detail Views & Native PowerPoint Effects**
> …

### [v8.0.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.2)
<sub>2026-12-22 · 3d ago</sub>

> This polish and capability-activation release builds on `v8.0.1` to eliminate cross-genre visual homogenization, unlock full native PowerPoint capabilities in blind runs, enforce readable body typography, and add optical vertical alignment + layout-balance guards — validated across multi-model blind benchmarks (DeepSeek-Flash and Kimi-K3.2-Flash) including photo-rich decks.
> **Planning, Visual Differentiation & Native Capability Activation**
> - **Mental design planning & catalog-grounded suggestions**: Quick Mode now thinks through a full internal `design_spec` before asset prep and P01 (no `design_spec.md`/`spec_lock.md`, no pause) with bounded 1–2 leaf selective style lookup; Guided Mode reads the three catalog `_index.md` files before Stage 2 to ground 3 non-binding contextual suggestions while keeping `Unrestricted` as default and writing only locked anchors (`08e3b7cb`).
> - **Resident capability menus before P01**: made `preset-shape-vocabulary.md` (187 DrawingML presets & 11 bindable connectors), `chart-vocabulary.md` (32 charts by data relationship), `table-vocabulary.md` (6 tables), and `icons/README.md` resident alongside `executor-base.md` and `svg_slide.py describe`, paired with a «Content Situation → Signature Native Capability» trigger matrix and executable `g.preset()`/`g.connector()`/`g.path()`/`s.diagram()` examples in `_CARD` (`08e3b7cb`).
> - **Per-slide Python modules (`≥6` slides)**: upgraded multi-slide decks from 4–5 page bundles to one independent module per slide (`deck_common.py` + `slide_01.py..slide_NN.py` authored in parallel batches + thin lazy `build_slides.py`), avoiding monolithic script bloat and enabling crisp single-page edits (`08e3b7cb`).
> - **Curated image-rendering & layout guidance**: restored selective 1–2 leaf `image-renderings/<id>.md` lookup before AI image generation (promoting cohesive visual kits via `reference_image` chaining and `slice_images.py` motif sheets while banning generic AI wallpaper clichés) and added explicit triggers to consult `image-layout-patterns.md` on image-led pages (`85e2d9be`).
> …

### [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1)
<sub>2026-12-22 · 3d ago</sub>

> This maintenance and polish release hardens `v8.0.0` across authoring craft, Python slide-composition expressiveness, native PowerPoint export fidelity, and Confirm UI ergonomics based on extensive multi-model validation (DeepSeek, GPT-6.3-Astra, Gemini 4 Neon, and Claude Sonnet 5.5).
> **Authoring Craft, Modular Scripts & Visual Quality Guards**
> - **Default typography & spacing restoration**: restored recommended 1280×720 5-role body baselines (`text 20 / balanced 24 / presentation 28 px`), tone-matched CJK/Latin font pairings (avoiding `Georgia` old-style numerals on data slides), `>= 4.5:1` auto-derived `dk2`/`lt2` theme contrast floors, and categorized typography diagnostics in `quick-verify` (`eb2f1209`, `7138e26f`).
> - **Modular slide script organization & v7 aesthetic curation**: introduced flat 4–5 slide section modules (`deck_common.py` + `slides_01_05.py`… + thin lazy-importing `build_slides.py`) for `≥6`-slide decks, eliminating monolithic script rewrites while restoring high-value editorial rhythm and visual richness floors (`cd88618c`, `411c26bf`, `09eb8a74`).
> - **Layout & visual-craft checkers**: added `text_container_overflow`, `crowded_sibling_panels`, `near_axis_slanted_line`, `rule_crosses_text`, `cjk_orphan_wrap`, `deck_table_overuse`, `deck_flat_visual_craft`, and blocking `opaque_pattern_occludes_background` validation to catch LibreOffice-masked PowerPoint cover defects (`7138e26f`, `411c26bf`).
> - **Quick Mode craft unblocking**: clarified `_CARD` `rx=8` rounded corners and `align` anchor semantics, encouraged proactive visual asset prep (maps with `--coords-out` callouts, icons, bespoke hero/closing anchors), and separated mechanical export retries from the visual-polish pass (`09eb8a74`).
> …

### [v8.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.0)
<sub>2026-12-21 · 4d ago</sub>

> This major release restructures PPT Master around modern frontier model capabilities, cutting token usage and wall-clock latency sharply while improving native PowerPoint fidelity and layout stability. Upgrading to `v8.x` is strongly recommended for all users: **Quick Mode** is now the default one-pass authoring workflow (planning and slide authoring unified without standalone planning artifacts), **Guided Mode** is redesigned as a constraint-first board where every unspecified dimension defaults to **Unrestricted**, **`svg_slide.py`** brings a compact Python slide-composition contract with auto-derived PowerPoint themes, **`quick-verify`** consolidates expansion, checking, notes, animations, draft export, LibreOffice preview, and delivery checks into one command, and **`inspect-reference`** enables one-off visual reference PPTX workflows without creating reusable template workspaces.
> **Unified Quick Mode & `svg_slide.py` Authoring**
> - **One-pass Quick Mode (default)**: unified planning and slide authoring under `workflows/profiles/quick-generate.md`, eliminating standalone planning bundles (`design_spec.md` / `spec_lock.md` / `confirm_ui/`) and upfront style-catalog preloading while keeping all native PowerPoint capabilities accessible on demand (`b9ff2424`, `c7346e9b`, `acf36fef`, `ca4f01a8`).
> - **Compact Python slide composer (`svg_slide.py`)**: added standalone grid, layout, typography, scrim, gradient, pattern, shadow/glow, preset shape, connector, Boolean contour, icon, formula, hyperlink, diagram (`Slide.diagram()`), and native chart/table bridge (`Slide.native_object()`) APIs with atomic hash-tracked `Slide.save()` (`5d70c904`, `24f15c35`, `b32bfd62`, `dc72b669`, `1715fc30`, `df91545d`).
> - **Modular long-deck authoring & auto-derived themes**: added clean multi-module guidance (`deck_common.py` + section modules + thin `build_slides.py`) for 20+ slide decks, and automatic native PowerPoint `theme1.xml` color/font derivation for flat Quick Mode exports and authored structured PPTXs (`acb32afa`, `1715fc30`, `7340679f`).
> **Constraint-First Guided Mode & Confirm UI Redesign**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [Document visual diagnostics and optional PowerPoint slide diff in svg…](https://github.com/hugohe3/ppt-master/commit/025c3ea605a1ba42431be3eef9210c7e81b797da) | hugohe3 |
| 2026-12-26 | [Add advisory visual diagnostics and optional PowerPoint static slide …](https://github.com/hugohe3/ppt-master/commit/03f1bd992f3d06877ce0863a34c40c621c0f646e) | hugohe3 |
| 2026-12-26 | [Document --source-report native reconciliation in svg-pipeline docs](https://github.com/hugohe3/ppt-master/commit/bd9f2a5dcdc1ec089bbf2324b78f5c5a2f808a48) | hugohe3 |
| 2026-12-26 | [Add source-to-OOXML native chart and table reconciliation in delivery…](https://github.com/hugohe3/ppt-master/commit/8c601bc83d6d53938b1f6a466d1861e0af522a88) | hugohe3 |
| 2026-12-26 | [Document selection scope guard in live-preview stage and svg_editor docs](https://github.com/hugohe3/ppt-master/commit/f8669bae5401479b609237c6139de377776a35df) | hugohe3 |
| 2026-12-26 | [Add selection-scoped SVG context, verification, and rollback for live…](https://github.com/hugohe3/ppt-master/commit/286f1d92429e34e0154cb63b6a8351ed0463c515) | hugohe3 |
| 2026-12-26 | [fix(finalize): reject unexpanded data-pptx-visual-spec stubs in rejec…](https://github.com/hugohe3/ppt-master/commit/5a94700c47334c57a4f9a09cf1bba3de6256312c) | hugohe3 |
| 2026-12-26 | [fix(text): preserve multi-space soft-wrap separators in --reflow-text](https://github.com/hugohe3/ppt-master/commit/7b16777e56452c16b21ad667a20c779bf1af4e69) | hugohe3 |
| 2026-12-26 | [Merge pull request #404 from WodenJay/fix/preserve-first-line-indent](https://github.com/hugohe3/ppt-master/commit/c7767b8273baeb181c897b84d339e0c0be444444) | hugohe3 |
| 2026-12-26 | [fix(text): keep preserved first-line indent in multi-line text](https://github.com/hugohe3/ppt-master/commit/2bd2ba3bdbe8f5ec71e2b4012617b24e2df5c5d7) | WodenJay |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
