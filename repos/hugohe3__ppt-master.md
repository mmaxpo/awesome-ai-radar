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
| ⭐ **Stars** | 86.7k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 146.0 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0)
<sub>2026-12-23 · yesterday</sub>

> This feature release upgrades visual storytelling, editable multi-photo composition, native PowerPoint picture/text effects, multilingual typography pairings, built-in scrubbed composition studies, and PPTX layout learning — validated across multi-model image-rich benchmarks (Gemini Neon XHigh, Gemini Helium XHigh, DeepSeek-Flash, and Kimi-K3.2-Flash) in both Chinese and English.
> **Visual Intent, Composition Studies & PPTX Layout Learning**
> - **Purpose-to-pictures visual planning (`visual-intent.md`)**: added a compact pre-sourcing planning contract for both Quick Mode and Guided Mode that frames audience, opening/hardest/resolution visual moments, job-driven composition recall, and audience-perspective review without introducing extra forms or quotas (`6d039c93`, `c946276b`, `6cbcd35e`).
> - **Built-in 753-page scrubbed composition study library + one-step `Slide.study()`**: shipped `templates/compositions/business.regions.json` (540 pages) and `templates/compositions/creative.regions.json` (213 pages) — strictly content-free geometry, clip contours, and treatment metadata — queried automatically by read-only `composition_recall.py` and bound directly in reading order via `s.study(catalog, page=N, frame=box)` and `study.photos(...)`, with personal overrides/additions supported under Git-ignored `templates/local/compositions/` (`6d039c93`, `fe4959a3`, `f9e123f8`, `38680da9`).
> - **Filtered PPTX layout learning (`layout_bank.py learn`)**: added single-deck and directory batch learning directly from `.pptx` files into Git-ignored `templates/local/compositions/<stem>.regions.json` with layout/master placeholder geometry inheritance, unified principal-picture inference, automatic filtering of low-value pages (blank/sparse, covers/closings, section dividers, boilerplate/colophon, screenshot dumps, text walls, exploded fragments, and duplicate layouts), optional `--labels` overrides, and strict source-protection/atomic-write guards (`38680da9`).
> **Editable Photo Layouts, Same-Source Detail Views & Native PowerPoint Effects**
> …

### [v8.0.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.2)
<sub>2026-12-22 · yesterday</sub>

> This polish and capability-activation release builds on `v8.0.1` to eliminate cross-genre visual homogenization, unlock full native PowerPoint capabilities in blind runs, enforce readable body typography, and add optical vertical alignment + layout-balance guards — validated across multi-model blind benchmarks (DeepSeek-Flash and Kimi-K3.2-Flash) including photo-rich decks.
> **Planning, Visual Differentiation & Native Capability Activation**
> - **Mental design planning & catalog-grounded suggestions**: Quick Mode now thinks through a full internal `design_spec` before asset prep and P01 (no `design_spec.md`/`spec_lock.md`, no pause) with bounded 1–2 leaf selective style lookup; Guided Mode reads the three catalog `_index.md` files before Stage 2 to ground 3 non-binding contextual suggestions while keeping `Unrestricted` as default and writing only locked anchors (`08e3b7cb`).
> - **Resident capability menus before P01**: made `preset-shape-vocabulary.md` (187 DrawingML presets & 11 bindable connectors), `chart-vocabulary.md` (32 charts by data relationship), `table-vocabulary.md` (6 tables), and `icons/README.md` resident alongside `executor-base.md` and `svg_slide.py describe`, paired with a «Content Situation → Signature Native Capability» trigger matrix and executable `g.preset()`/`g.connector()`/`g.path()`/`s.diagram()` examples in `_CARD` (`08e3b7cb`).
> - **Per-slide Python modules (`≥6` slides)**: upgraded multi-slide decks from 4–5 page bundles to one independent module per slide (`deck_common.py` + `slide_01.py..slide_NN.py` authored in parallel batches + thin lazy `build_slides.py`), avoiding monolithic script bloat and enabling crisp single-page edits (`08e3b7cb`).
> - **Curated image-rendering & layout guidance**: restored selective 1–2 leaf `image-renderings/<id>.md` lookup before AI image generation (promoting cohesive visual kits via `reference_image` chaining and `slice_images.py` motif sheets while banning generic AI wallpaper clichés) and added explicit triggers to consult `image-layout-patterns.md` on image-led pages (`85e2d9be`).
> …

### [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1)
<sub>2026-12-22 · 2d ago</sub>

> This maintenance and polish release hardens `v8.0.0` across authoring craft, Python slide-composition expressiveness, native PowerPoint export fidelity, and Confirm UI ergonomics based on extensive multi-model validation (DeepSeek, GPT-6.3-Astra, Gemini 4 Neon, and Claude Sonnet 5.5).
> **Authoring Craft, Modular Scripts & Visual Quality Guards**
> - **Default typography & spacing restoration**: restored recommended 1280×720 5-role body baselines (`text 20 / balanced 24 / presentation 28 px`), tone-matched CJK/Latin font pairings (avoiding `Georgia` old-style numerals on data slides), `>= 4.5:1` auto-derived `dk2`/`lt2` theme contrast floors, and categorized typography diagnostics in `quick-verify` (`eb2f1209`, `7138e26f`).
> - **Modular slide script organization & v7 aesthetic curation**: introduced flat 4–5 slide section modules (`deck_common.py` + `slides_01_05.py`… + thin lazy-importing `build_slides.py`) for `≥6`-slide decks, eliminating monolithic script rewrites while restoring high-value editorial rhythm and visual richness floors (`cd88618c`, `411c26bf`, `09eb8a74`).
> - **Layout & visual-craft checkers**: added `text_container_overflow`, `crowded_sibling_panels`, `near_axis_slanted_line`, `rule_crosses_text`, `cjk_orphan_wrap`, `deck_table_overuse`, `deck_flat_visual_craft`, and blocking `opaque_pattern_occludes_background` validation to catch LibreOffice-masked PowerPoint cover defects (`7138e26f`, `411c26bf`).
> - **Quick Mode craft unblocking**: clarified `_CARD` `rx=8` rounded corners and `align` anchor semantics, encouraged proactive visual asset prep (maps with `--coords-out` callouts, icons, bespoke hero/closing anchors), and separated mechanical export retries from the visual-polish pass (`09eb8a74`).
> …

### [v8.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.0)
<sub>2026-12-21 · 2d ago</sub>

> This major release restructures PPT Master around modern frontier model capabilities, cutting token usage and wall-clock latency sharply while improving native PowerPoint fidelity and layout stability. Upgrading to `v8.x` is strongly recommended for all users: **Quick Mode** is now the default one-pass authoring workflow (planning and slide authoring unified without standalone planning artifacts), **Guided Mode** is redesigned as a constraint-first board where every unspecified dimension defaults to **Unrestricted**, **`svg_slide.py`** brings a compact Python slide-composition contract with auto-derived PowerPoint themes, **`quick-verify`** consolidates expansion, checking, notes, animations, draft export, LibreOffice preview, and delivery checks into one command, and **`inspect-reference`** enables one-off visual reference PPTX workflows without creating reusable template workspaces.
> **Unified Quick Mode & `svg_slide.py` Authoring**
> - **One-pass Quick Mode (default)**: unified planning and slide authoring under `workflows/profiles/quick-generate.md`, eliminating standalone planning bundles (`design_spec.md` / `spec_lock.md` / `confirm_ui/`) and upfront style-catalog preloading while keeping all native PowerPoint capabilities accessible on demand (`b9ff2424`, `c7346e9b`, `acf36fef`, `ca4f01a8`).
> - **Compact Python slide composer (`svg_slide.py`)**: added standalone grid, layout, typography, scrim, gradient, pattern, shadow/glow, preset shape, connector, Boolean contour, icon, formula, hyperlink, diagram (`Slide.diagram()`), and native chart/table bridge (`Slide.native_object()`) APIs with atomic hash-tracked `Slide.save()` (`5d70c904`, `24f15c35`, `b32bfd62`, `dc72b669`, `1715fc30`, `df91545d`).
> - **Modular long-deck authoring & auto-derived themes**: added clean multi-module guidance (`deck_common.py` + section modules + thin `build_slides.py`) for 20+ slide decks, and automatic native PowerPoint `theme1.xml` color/font derivation for flat Quick Mode exports and authored structured PPTXs (`acb32afa`, `1715fc30`, `7340679f`).
> **Constraint-First Guided Mode & Confirm UI Redesign**
> …

### [v7.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.4.0)
<sub>2026-12-20 · 4d ago</sub>

> This minor release adds procedural vector drafting (`svg_draft.py`) with Booleans, Excalidraw-style rough sketches, and unified isometric projection; a pure-Python Mermaid-to-native-PowerPoint compiler (`mermaid_to_svg.py`); global and regional administrative maps (`geo_map.py`) with per-region native-editable fragments and thematic fills; isolated LibreOffice preview bundles and contact sheets (`pptx_preview.py`, `visual_review.py --contact-sheet`); ODP round-trip motion and animation-ergonomics delivery checks (`pptx_delivery_check.py`); authoritative archival URL ingestion (`image_search.py --from-url`); endpoint-bound native connectors; and comprehensive prompt streamlining across all routes.
> **Procedural Vector Drafting (`svg_draft.py`), Booleans & Mermaid Compiler (`mermaid_to_svg.py`)**
> - **Procedural vector drafting & file components**: added `svg_draft.py` with `svg_draft.py preview`, two-stage drafting support, project-local `svg_components.py expand` (supporting `"file"` fragments and non-empty `data-pptx-shape-name` on ordinary shape elements), pure-Python Excalidraw-style rough sketch / hachure primitives, `Draft.boolean(...)` (`skia-pathops`), and unified `angle_deg`/`scale`/`z_scale` across `iso_project`, `iso_box`, and `iso_slab` (`4d6a4257`, `4d57f023`, `0d29da9c`, `7196d2ce`, `b8a96cca`, `b912e295`).
> - **Pure-Python Mermaid subset compiler**: added `mermaid_to_svg.py` (`describe`, `render`, `expand`) compiling flowcharts, sequences, and architectures directly into editable Office preset shapes and endpoint-bound native connectors (`554971cf`).
> - **Expressive native presets & endpoint-bound connectors**: activated expressive Office preset shapes across planning, Draft, and `preset_shape_svg.py expand`, fixed `lineInv` connectors and preset text-layout semantics, and added authored SVG endpoint-bound native connector support (`a:stCxn`/`a:endCxn`) across `svg_to_pptx`, `diagram_layout`, and delivery checks (`6c85fbf0`, `de4d0172`, `90cb3ab8`, `220aa19b`).
> **Geographic Basemaps & Native-Editable Regional Maps (`geo_map.py`)**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(mermaid,diagram,text): preserve explicit breaks and reflow contai…](https://github.com/hugohe3/ppt-master/commit/d9bcead838752b231c214eb954a8a62cfcc00876) | hugohe3 |
| 2026-12-24 | [fix(text): preserve authored reflow widths, explicit breaks, and avoi…](https://github.com/hugohe3/ppt-master/commit/f771f6e931d8d5fd3477a1eec5bab2b51f6d1522) | hugohe3 |
| 2026-12-24 | [fix(charts): match companion chart notes by position and drop Σ prefi…](https://github.com/hugohe3/ppt-master/commit/404268cfaa47a810aaffa2a694f653f2003da3c9) | hugohe3 |
| 2026-12-24 | [fix(charts): compute horizontal bar plot margins from active labels a…](https://github.com/hugohe3/ppt-master/commit/137786bea818968164b46903cf3e8ef301a59c23) | hugohe3 |
| 2026-12-24 | [Merge pull request #393 from zhengqiuyang/fix/pptx-to-svg-clrmap-over…](https://github.com/hugohe3/ppt-master/commit/19ceec228416ab1c389e20f9fdab5d9fe9efe7cc) | hugohe3 |
| 2026-12-24 | [fix(pptx-to-svg): honor slide and layout clrMapOvr color overrides](https://github.com/hugohe3/ppt-master/commit/6ef3ae31a2ccac6d6a1467ebad3eb97fa74a658d) | zhengqiuyang |
| 2026-12-24 | [Merge pull request #392 from zhengqiuyang/fix/source-to-md-omml-presc…](https://github.com/hugohe3/ppt-master/commit/dc6cf28805c3ab504f250dd9fd1ca6ab9588fd66) | hugohe3 |
| 2026-12-24 | [fix(source-to-md): handle OMML prescripts, hidden limits, n-ary spaci…](https://github.com/hugohe3/ppt-master/commit/2483f2d92e06d13463280869191fbe12e847b9dd) | zhengqiuyang |
| 2026-12-24 | [feat(templates): add a high-density research grant defense deck](https://github.com/hugohe3/ppt-master/commit/e5817cd8e7a7539b88c559d860baa1882600e175) | hugohe3 |
| 2026-12-23 | [Demote and streamline edit-native-pptx into a Quick-first profile und…](https://github.com/hugohe3/ppt-master/commit/080a7fcf280f63a08178b9d65b23eeb6c99526cf) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
