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
| ⭐ **Stars** | 87.2k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 144.7 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0)
<sub>2026-12-27 · today</sub>

> This feature release restores direct hand-written native SVG authoring with full 10-dimension mental planning and mutable `(Reference)` defaults, adds end-to-end source-to-OOXML data reconciliation, selection-scoped live-preview editing with rollback, visual diagnostics and cross-slide rhythm analysis, compact round-trip native text editing, ink-height OCR calibration, and configurable Google Cloud Vertex AI support for Gemini image generation.
> **Authoring Workflow, Planning & Visual Craft**
> - **Direct native SVG authoring & per-slide composition**: switched flat Generate back to serial hand-written native SVG by default (keeping `svg_slide.py` as an optional Python helper), expanded inline diagram declarations, and removed rigid composition quotas while keeping explicit layout requirements (`173abeb0`, `b7b4a611`, `609523eb`).
> - **Full 10-dimension planning with mutable `(Reference)` lock semantics**: restored full 10-dimension `design_spec` thinking in both Quick Mode (silent, in-context) and Guided Mode (written `design_spec.md` where open AI-authored choices carry `(Reference)` and `compile-lock` locks only explicit restrictions), restored open `>=3` multi-style reference exploration, and hardened `(Reference)` consumers (`9e4cfc8f`, `73a11371`, `82b27097`, `e38847de`).
> - **Framing telemetry & open-layout craft**: added objective framing telemetry (`[CARRIERS]`) to `svg_quality_checker.py` and `quick-verify`, frameless diagram `fill=none` support, and open-layout bleed/divider/text-stack primitives in `svg_slide.py` (`e919bc03`, `481a1363`, `77c1b65c`).
> - **Image prompt realism guard**: blocked cross-scene `reference_image` cloning and reinforced the documentary boundary for real people, landmarks, artworks, and products (`8afb4152`).
> …

### [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0)
<sub>2026-12-25 · yesterday</sub>

> This feature release streamlines the native-editing profile, closes PPTX-to-SVG roundtrip gaps, upgrades typography and layout spacing verification, strengthens visual restraint and ground-polarity craft across styles, and hardens native chart, table, formula, and PDF/ODP delivery gates — validated across 27 rebuilt/blind-tested gallery decks and 208 test modules (3,095 passing tests).
> **Two-Route Streamlining, Templates & Visual Craft**
> - **Streamlined `edit-native-pptx` profile**: demoted `edit-native-pptx` into a lightweight Quick-first profile under the two top-level routes while preserving source-shell fidelity and native overlay workflows (`080a7fcf`).
> - **High-density research grant defense template**: added a structured research grant defense deck template for technical funding reviews (`e5817cd8`).
> - **Editorial restraint, anti-boxification & ground-polarity consistency**: clarified `Grid`/`Rect` as spatial alignment coordinates (not mandatory card boxes), kept covers, dividers, `presentation`/narrated slides, and cultural/poster/editorial spreads open and breathing while preserving filled cards for meaningful grouping, comparison, dense metrics, and style-led layouts, kept nocturnal/dark-scene decks on unified dark grounds across content slides, removed hardcoded color names from `paper-cut.md`, and aligned fact-ID provenance across `artifact-ownership.md`, `plan-core.md`, and `executor-base.md` while keeping all prompt budgets green (`328ca4ad`, `7012db28`, `4bbbc82c`, `2f948170`).
> - **Quick Mode structured-template safeguard**: added a project-level quality warning and veto when an installed `layout`/`deck` workspace exports flat instead of structured layouts (`a073b9b0`, `328ca4ad`, `76b623d9`).
> …

### [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0)
<sub>2026-12-23 · 4d ago</sub>

> This feature release upgrades visual storytelling, editable multi-photo composition, native PowerPoint picture/text effects, multilingual typography pairings, built-in scrubbed composition studies, and PPTX layout learning — validated across multi-model image-rich benchmarks (Gemini Neon XHigh, Gemini Helium XHigh, DeepSeek-Flash, and Kimi-K3.2-Flash) in both Chinese and English.
> **Visual Intent, Composition Studies & PPTX Layout Learning**
> - **Purpose-to-pictures visual planning (`visual-intent.md`)**: added a compact pre-sourcing planning contract for both Quick Mode and Guided Mode that frames audience, opening/hardest/resolution visual moments, job-driven composition recall, and audience-perspective review without introducing extra forms or quotas (`6d039c93`, `c946276b`, `6cbcd35e`).
> - **Built-in 753-page scrubbed composition study library + one-step `Slide.study()`**: shipped `templates/compositions/business.regions.json` (540 pages) and `templates/compositions/creative.regions.json` (213 pages) — strictly content-free geometry, clip contours, and treatment metadata — queried automatically by read-only `composition_recall.py` and bound directly in reading order via `s.study(catalog, page=N, frame=box)` and `study.photos(...)`, with personal overrides/additions supported under Git-ignored `templates/local/compositions/` (`6d039c93`, `fe4959a3`, `f9e123f8`, `38680da9`).
> - **Filtered PPTX layout learning (`layout_bank.py learn`)**: added single-deck and directory batch learning directly from `.pptx` files into Git-ignored `templates/local/compositions/<stem>.regions.json` with layout/master placeholder geometry inheritance, unified principal-picture inference, automatic filtering of low-value pages (blank/sparse, covers/closings, section dividers, boilerplate/colophon, screenshot dumps, text walls, exploded fragments, and duplicate layouts), optional `--labels` overrides, and strict source-protection/atomic-write guards (`38680da9`).
> **Editable Photo Layouts, Same-Source Detail Views & Native PowerPoint Effects**
> …

### [v8.0.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.2)
<sub>2026-12-22 · 4d ago</sub>

> This polish and capability-activation release builds on `v8.0.1` to eliminate cross-genre visual homogenization, unlock full native PowerPoint capabilities in blind runs, enforce readable body typography, and add optical vertical alignment + layout-balance guards — validated across multi-model blind benchmarks (DeepSeek-Flash and Kimi-K3.2-Flash) including photo-rich decks.
> **Planning, Visual Differentiation & Native Capability Activation**
> - **Mental design planning & catalog-grounded suggestions**: Quick Mode now thinks through a full internal `design_spec` before asset prep and P01 (no `design_spec.md`/`spec_lock.md`, no pause) with bounded 1–2 leaf selective style lookup; Guided Mode reads the three catalog `_index.md` files before Stage 2 to ground 3 non-binding contextual suggestions while keeping `Unrestricted` as default and writing only locked anchors (`08e3b7cb`).
> - **Resident capability menus before P01**: made `preset-shape-vocabulary.md` (187 DrawingML presets & 11 bindable connectors), `chart-vocabulary.md` (32 charts by data relationship), `table-vocabulary.md` (6 tables), and `icons/README.md` resident alongside `executor-base.md` and `svg_slide.py describe`, paired with a «Content Situation → Signature Native Capability» trigger matrix and executable `g.preset()`/`g.connector()`/`g.path()`/`s.diagram()` examples in `_CARD` (`08e3b7cb`).
> - **Per-slide Python modules (`≥6` slides)**: upgraded multi-slide decks from 4–5 page bundles to one independent module per slide (`deck_common.py` + `slide_01.py..slide_NN.py` authored in parallel batches + thin lazy `build_slides.py`), avoiding monolithic script bloat and enabling crisp single-page edits (`08e3b7cb`).
> - **Curated image-rendering & layout guidance**: restored selective 1–2 leaf `image-renderings/<id>.md` lookup before AI image generation (promoting cohesive visual kits via `reference_image` chaining and `slice_images.py` motif sheets while banning generic AI wallpaper clichés) and added explicit triggers to consult `image-layout-patterns.md` on image-led pages (`85e2d9be`).
> …

### [v8.0.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.1)
<sub>2026-12-22 · 4d ago</sub>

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
| 2026-12-27 | [chore(release): bump version to 8.3.0](https://github.com/hugohe3/ppt-master/commit/5dbe3a2cd13697d61d062cc7f2fe8850e4fb3444) | hugohe3 |
| 2026-12-27 | [docs(readme): align v8.x direct native SVG workflow, data reconciliat…](https://github.com/hugohe3/ppt-master/commit/953bec02fd24bd1694306a5214b2f4fa0ea2e0fd) | hugohe3 |
| 2026-12-27 | [fix(image-gen): harden Gemini Vertex AI config validation, auth class…](https://github.com/hugohe3/ppt-master/commit/804b91ebb1d6783550dba95323dcd8e6e517fdef) | hugohe3 |
| 2026-12-27 | [feat(image-gen): add Vertex AI support to Gemini backend (#411)](https://github.com/hugohe3/ppt-master/commit/a99baa892598ccfd1bc1d61258a87e252e1f7a9a) | VictoriousRaptor |
| 2026-12-27 | [fix(source): preserve email autolinks, angle link targets, and nested…](https://github.com/hugohe3/ppt-master/commit/f5cba03fe44d589b6714baad0fcf10583ecd917f) | hugohe3 |
| 2026-12-27 | [fix(source): remove the extra escapes mammoth 1.13.1 adds to DOCX tex…](https://github.com/hugohe3/ppt-master/commit/0ec856056162284ce54993650913e30e13dd148a) | WodenJay |
| 2026-12-27 | [test(quick-verify): resolve temporary project root to match resolved …](https://github.com/hugohe3/ppt-master/commit/7dc548021223187b407d8770dc79a48eb53c1b75) | hugohe3 |
| 2026-12-27 | [fix(tests): make six test modules pass on Windows (#409)](https://github.com/hugohe3/ppt-master/commit/d186a00f2ccd285544f767e5f72f05cfb437c72d) | WodenJay |
| 2026-12-27 | [docs(mbb-consulting): clarify answer placement and check the storylin…](https://github.com/hugohe3/ppt-master/commit/eb5f0542d713afd676264bbcb15ba70adb0e8c98) | kevindesuyo |
| 2026-12-27 | [fix(native-table): support run font stacks and multiline CJK fallback…](https://github.com/hugohe3/ppt-master/commit/da75e18ef4fc63c9bb25910f6fc6177bd8f71691) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
