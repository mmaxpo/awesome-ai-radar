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
| ⭐ **Stars** | 87.8k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.4.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 144.9 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.4.0)
<sub>2026-12-30 · today</sub>

> This feature release overhauls composition recall with role-aware and tone-aware sculpted silhouette sampling, adds anti-monopoly diversity across an expanded cover/section contour pool, strengthens native shape and element authoring (`data-pptx-preset`, bindable connectors, studio cutouts, device frames, and visual grounding), streamlines CLI ergonomics across recall/diagram/chart/text tools, hardens public-only image downloads, and incorporates four community fixes for macOS symlinks, Mermaid, Excel, and DOCX conversion.
> **Composition Recall, Silhouette Sampling & Visual Craft**
> - **Role-aware & tone-aware silhouette sampling**: added natural slide-role filtering (`--role cover|toc|section|content|ending`, repeatable), visual register tagging (`--tone restrained|expressive` with automatic register mixing on covers, dividers, and endings), objective `pathops` framing telemetry (`windows`, `span_ar`, `slot_ar`, `coverage`, `center`), and flexible `1..W` multi-window binding (`panorama=True/False`, `slot_groups`, `study.clip()`) (`e1286b75`, `20cbca93`, `13a2e3bd`, `abdb748e`, `f1f44226`, `0782993c`).
> - **Curated cover/section contours & anti-monopoly sampling**: expanded the curated zero-overlap contour pool with `C014`, `B450`, `B506`, `B527`, `C022`, `C063`, and `B201` (and broadened role coverage on `studio:383`, `studio:380`, `C003`, and `C030`), aligned `studio:145` into a zero-overlap slanted 2×3 grid, gave vetted flexible single-photo panoramas Tier-1 parity, switched bucket filling to candidate-weighted selection with rank-preserving presentation shuffles, auto-inferred `--list` for standalone `--sample`, and fixed `--job --tone` filtering on formal `references` (`1c352e36`, `97c435a3`).
> - **Featured default recall pool & group-level competition**: marked 125 visual, chart, and table study groups as `"featured": true` (keeping all long-tail text grids available via `--all`, `--list`, `--method`, `--group`, and direct handles), upgraded `_shortlist()` to group-level competition per tier, and fixed positive `--images` and `--technique` ranking (`3ef93281`).
> **Native Shapes, Elements, Motion & Authoring Guidance**
> …

### [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0)
<sub>2026-12-27 · 3d ago</sub>

> This feature release restores direct hand-written native SVG authoring with full 10-dimension mental planning and mutable `(Reference)` defaults, adds end-to-end source-to-OOXML data reconciliation, selection-scoped live-preview editing with rollback, visual diagnostics and cross-slide rhythm analysis, compact round-trip native text editing, ink-height OCR calibration, and configurable Google Cloud Vertex AI support for Gemini image generation.
> **Authoring Workflow, Planning & Visual Craft**
> - **Direct native SVG authoring & per-slide composition**: switched flat Generate back to serial hand-written native SVG by default (keeping `svg_slide.py` as an optional Python helper), expanded inline diagram declarations, and removed rigid composition quotas while keeping explicit layout requirements (`173abeb0`, `b7b4a611`, `609523eb`).
> - **Full 10-dimension planning with mutable `(Reference)` lock semantics**: restored full 10-dimension `design_spec` thinking in both Quick Mode (silent, in-context) and Guided Mode (written `design_spec.md` where open AI-authored choices carry `(Reference)` and `compile-lock` locks only explicit restrictions), restored open `>=3` multi-style reference exploration, and hardened `(Reference)` consumers (`9e4cfc8f`, `73a11371`, `82b27097`, `e38847de`).
> - **Framing telemetry & open-layout craft**: added objective framing telemetry (`[CARRIERS]`) to `svg_quality_checker.py` and `quick-verify`, frameless diagram `fill=none` support, and open-layout bleed/divider/text-stack primitives in `svg_slide.py` (`e919bc03`, `481a1363`, `77c1b65c`).
> - **Image prompt realism guard**: blocked cross-scene `reference_image` cloning and reinforced the documentary boundary for real people, landmarks, artworks, and products (`8afb4152`).
> …

### [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0)
<sub>2026-12-25 · 4d ago</sub>

> This feature release streamlines the native-editing profile, closes PPTX-to-SVG roundtrip gaps, upgrades typography and layout spacing verification, strengthens visual restraint and ground-polarity craft across styles, and hardens native chart, table, formula, and PDF/ODP delivery gates — validated across 27 rebuilt/blind-tested gallery decks and 208 test modules (3,095 passing tests).
> **Two-Route Streamlining, Templates & Visual Craft**
> - **Streamlined `edit-native-pptx` profile**: demoted `edit-native-pptx` into a lightweight Quick-first profile under the two top-level routes while preserving source-shell fidelity and native overlay workflows (`080a7fcf`).
> - **High-density research grant defense template**: added a structured research grant defense deck template for technical funding reviews (`e5817cd8`).
> - **Editorial restraint, anti-boxification & ground-polarity consistency**: clarified `Grid`/`Rect` as spatial alignment coordinates (not mandatory card boxes), kept covers, dividers, `presentation`/narrated slides, and cultural/poster/editorial spreads open and breathing while preserving filled cards for meaningful grouping, comparison, dense metrics, and style-led layouts, kept nocturnal/dark-scene decks on unified dark grounds across content slides, removed hardcoded color names from `paper-cut.md`, and aligned fact-ID provenance across `artifact-ownership.md`, `plan-core.md`, and `executor-base.md` while keeping all prompt budgets green (`328ca4ad`, `7012db28`, `4bbbc82c`, `2f948170`).
> - **Quick Mode structured-template safeguard**: added a project-level quality warning and veto when an installed `layout`/`deck` workspace exports flat instead of structured layouts (`a073b9b0`, `328ca4ad`, `76b623d9`).
> …

### [v8.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.1.0)
<sub>2026-12-23 · 7d ago</sub>

> This feature release upgrades visual storytelling, editable multi-photo composition, native PowerPoint picture/text effects, multilingual typography pairings, built-in scrubbed composition studies, and PPTX layout learning — validated across multi-model image-rich benchmarks (Gemini Neon XHigh, Gemini Helium XHigh, DeepSeek-Flash, and Kimi-K3.2-Flash) in both Chinese and English.
> **Visual Intent, Composition Studies & PPTX Layout Learning**
> - **Purpose-to-pictures visual planning (`visual-intent.md`)**: added a compact pre-sourcing planning contract for both Quick Mode and Guided Mode that frames audience, opening/hardest/resolution visual moments, job-driven composition recall, and audience-perspective review without introducing extra forms or quotas (`6d039c93`, `c946276b`, `6cbcd35e`).
> - **Built-in 753-page scrubbed composition study library + one-step `Slide.study()`**: shipped `templates/compositions/business.regions.json` (540 pages) and `templates/compositions/creative.regions.json` (213 pages) — strictly content-free geometry, clip contours, and treatment metadata — queried automatically by read-only `composition_recall.py` and bound directly in reading order via `s.study(catalog, page=N, frame=box)` and `study.photos(...)`, with personal overrides/additions supported under Git-ignored `templates/local/compositions/` (`6d039c93`, `fe4959a3`, `f9e123f8`, `38680da9`).
> - **Filtered PPTX layout learning (`layout_bank.py learn`)**: added single-deck and directory batch learning directly from `.pptx` files into Git-ignored `templates/local/compositions/<stem>.regions.json` with layout/master placeholder geometry inheritance, unified principal-picture inference, automatic filtering of low-value pages (blank/sparse, covers/closings, section dividers, boilerplate/colophon, screenshot dumps, text walls, exploded fragments, and duplicate layouts), optional `--labels` overrides, and strict source-protection/atomic-write guards (`38680da9`).
> **Editable Photo Layouts, Same-Source Detail Views & Native PowerPoint Effects**
> …

### [v8.0.2](https://github.com/hugohe3/ppt-master/releases/tag/v8.0.2)
<sub>2026-12-22 · 7d ago</sub>

> This polish and capability-activation release builds on `v8.0.1` to eliminate cross-genre visual homogenization, unlock full native PowerPoint capabilities in blind runs, enforce readable body typography, and add optical vertical alignment + layout-balance guards — validated across multi-model blind benchmarks (DeepSeek-Flash and Kimi-K3.2-Flash) including photo-rich decks.
> **Planning, Visual Differentiation & Native Capability Activation**
> - **Mental design planning & catalog-grounded suggestions**: Quick Mode now thinks through a full internal `design_spec` before asset prep and P01 (no `design_spec.md`/`spec_lock.md`, no pause) with bounded 1–2 leaf selective style lookup; Guided Mode reads the three catalog `_index.md` files before Stage 2 to ground 3 non-binding contextual suggestions while keeping `Unrestricted` as default and writing only locked anchors (`08e3b7cb`).
> - **Resident capability menus before P01**: made `preset-shape-vocabulary.md` (187 DrawingML presets & 11 bindable connectors), `chart-vocabulary.md` (32 charts by data relationship), `table-vocabulary.md` (6 tables), and `icons/README.md` resident alongside `executor-base.md` and `svg_slide.py describe`, paired with a «Content Situation → Signature Native Capability» trigger matrix and executable `g.preset()`/`g.connector()`/`g.path()`/`s.diagram()` examples in `_CARD` (`08e3b7cb`).
> - **Per-slide Python modules (`≥6` slides)**: upgraded multi-slide decks from 4–5 page bundles to one independent module per slide (`deck_common.py` + `slide_01.py..slide_NN.py` authored in parallel batches + thin lazy `build_slides.py`), avoiding monolithic script bloat and enabling crisp single-page edits (`08e3b7cb`).
> - **Curated image-rendering & layout guidance**: restored selective 1–2 leaf `image-renderings/<id>.md` lookup before AI image generation (promoting cohesive visual kits via `reference_image` chaining and `slice_images.py` motif sheets while banning generic AI wallpaper clichés) and added explicit triggers to consult `image-layout-patterns.md` on image-led pages (`85e2d9be`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [docs(examples): refresh README showcase previews and captions for v8.4.0](https://github.com/hugohe3/ppt-master/commit/a9a9b329c4d700562ba83839deaa06751aa529bb) | hugohe3 |
| 2026-12-30 | [docs(sponsors): update Baomiao AI Manager tracking links](https://github.com/hugohe3/ppt-master/commit/6682f3f35235acc023931f7bac7f4ddd8317cc25) | hugohe3 |
| 2026-12-30 | [chore(release): bump version to 8.4.0](https://github.com/hugohe3/ppt-master/commit/837ebe1c9a9eb1c317df19e81a0e7bc0b64b0f77) | hugohe3 |
| 2026-12-30 | [feat(recall): expand curated cover contours, anti-monopoly sampling, …](https://github.com/hugohe3/ppt-master/commit/97c435a316c8268db490d345674e2be6b67b9bf9) | hugohe3 |
| 2026-12-30 | [feat(recall): add silhouette tone register (restrained/expressive) an…](https://github.com/hugohe3/ppt-master/commit/0782993c5b4a33ebc2b907725ec59f905a54d1a7) | hugohe3 |
| 2026-12-30 | [fix(recall): align studio:145 slanted 2x3 grid and enable flexible se…](https://github.com/hugohe3/ppt-master/commit/1c352e3629b4a7b344b1fad36dc0a4f040edbc44) | hugohe3 |
| 2026-12-29 | [feat(recall): add group-level competition, featured default pool, and…](https://github.com/hugohe3/ppt-master/commit/3ef932816021d7027a80a0c5d68f2b034486d2ba) | hugohe3 |
| 2026-12-29 | [feat(recall): add role-aware silhouette sampling, objective framing, …](https://github.com/hugohe3/ppt-master/commit/f1f4422626ead094fef659957367965a549656e7) | hugohe3 |
| 2026-12-29 | [Merge pull request #419 from yifjfgup/fix/docx-table-omml-pipe-escaping](https://github.com/hugohe3/ppt-master/commit/b6a4432118fec58921a232f89e8fa188e0941fb7) | hugohe3 |
| 2026-12-29 | [fix(docx): escape pipes when restoring OMML equations inside Markdown…](https://github.com/hugohe3/ppt-master/commit/6fdf8a40b035a80846d256affea242cde80e91ee) | yifjfgup |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
