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
| ⭐ **Stars** | 86.0k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [4](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 96% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-20 (yesterday) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v7.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.4.0) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 141.9 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v7.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.4.0)
<sub>2026-12-20 · yesterday</sub>

> This minor release adds procedural vector drafting (`svg_draft.py`) with Booleans, Excalidraw-style rough sketches, and unified isometric projection; a pure-Python Mermaid-to-native-PowerPoint compiler (`mermaid_to_svg.py`); global and regional administrative maps (`geo_map.py`) with per-region native-editable fragments and thematic fills; isolated LibreOffice preview bundles and contact sheets (`pptx_preview.py`, `visual_review.py --contact-sheet`); ODP round-trip motion and animation-ergonomics delivery checks (`pptx_delivery_check.py`); authoritative archival URL ingestion (`image_search.py --from-url`); endpoint-bound native connectors; and comprehensive prompt streamlining across all routes.
> **Procedural Vector Drafting (`svg_draft.py`), Booleans & Mermaid Compiler (`mermaid_to_svg.py`)**
> - **Procedural vector drafting & file components**: added `svg_draft.py` with `svg_draft.py preview`, two-stage drafting support, project-local `svg_components.py expand` (supporting `"file"` fragments and non-empty `data-pptx-shape-name` on ordinary shape elements), pure-Python Excalidraw-style rough sketch / hachure primitives, `Draft.boolean(...)` (`skia-pathops`), and unified `angle_deg`/`scale`/`z_scale` across `iso_project`, `iso_box`, and `iso_slab` (`4d6a4257`, `4d57f023`, `0d29da9c`, `7196d2ce`, `b8a96cca`, `b912e295`).
> - **Pure-Python Mermaid subset compiler**: added `mermaid_to_svg.py` (`describe`, `render`, `expand`) compiling flowcharts, sequences, and architectures directly into editable Office preset shapes and endpoint-bound native connectors (`554971cf`).
> - **Expressive native presets & endpoint-bound connectors**: activated expressive Office preset shapes across planning, Draft, and `preset_shape_svg.py expand`, fixed `lineInv` connectors and preset text-layout semantics, and added authored SVG endpoint-bound native connector support (`a:stCxn`/`a:endCxn`) across `svg_to_pptx`, `diagram_layout`, and delivery checks (`6c85fbf0`, `de4d0172`, `90cb3ab8`, `220aa19b`).
> **Geographic Basemaps & Native-Editable Regional Maps (`geo_map.py`)**
> …

### [v7.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.3.0)
<sub>2026-12-17 · 3d ago</sub>

> This minor release introduces a pure-Python PowerPoint-native structural infographic layout engine (`diagram_fragment_svg.py`), a unified parametric Chart/Table generator with declarative in-place `expand` and bilingual recall (`data_visual_svg.py`, `visualization_recall.py`), major East-Asian typography and font-metric precision upgrades, programmatic visual assets with offline Natural Earth maps (`geo_map.py`), expanded Alibaba Cloud Model Studio / DashScope image generation, and comprehensive OOXML hardening.
> **Native Structural Infographic Engine (`diagram_fragment_svg.py`)**
> - **39 pure-Python PowerPoint-native layouts across 11 structural families**: added `diagram_fragment_svg.py` and modular solvers under `skills/ppt-master/scripts/diagram_layout/` covering `sequence` (`standard`, `roadmap`, `ascending-steps`, `zigzag-diamonds`, `winding-road`, `funnel`, `color-snake`, `stairs-front`, `waterfall`, `zigzag-vertical`, `interaction`, `filter-mesh`, `ribbon-overlap`, `cylinders-3d`, `ascending-stairs-3d`, `zigzag-pucks-3d`, `mountain`), `hierarchy` (`top-down`, `left-right`, `mindmap`, `architecture`), `swimlane`, `cycle` (`circle-arrows`, `segmented-ring` inside/outside, `ring`, `radial`), `quadrant` (`grid`, `quarter-circular`), `pyramid`, `compare` (`paired-cards`, `mirror-bars`, `opposing-arrows`, `venn`, `hierarchy-left-right`), `grid`, `columns` (`banner-columns`, `pillar-cards`), `relation` (`network`, `dagre-flow`), and `wordcloud` (`bb7d960c`, `1bf51052`, `313aa7f0`, `cfb03d19`, `8d138ae2`, `d90901a3`).
> - **17 orthogonal item styles & single-object native PowerPoint geometry**: added `theme.palette` automatic tint/contrast derivation, `theme.shadow` (`a:outerShdw`), rich styles (`badge-card`, `icon-medallion`, `ribbon-step`, `capsule`, `underline`, `circular-progress`, `progress-card`, `indexed-card`, `done-list`, `candy-card`, etc.), real Office presets (`blockArc`, `trapezoid`, `can`, `cube`, `parallelogram`, `rightArrow`, `leftArrow`, `diamond`, `triangle`), and single-object connectors (`straightConnector1` `<p:cxnSp>`, fixed-rail `bentConnector3`/`5` `<p:sp>`) with genuine `<a:tailEnd>`/`<a:headEnd>` arrowheads (`878a16b7`, `9c262df9`, `044c1690`).
> - **Offline bilingual semantic recall & Reference-not-Lock integration**: added `diagram_fragment_svg.py recall --tag "..."` (prioritizing native `blockArc` cycle variants for closed-loop queries) and minimal zero-budget-increase wiring in `plan-core.md` and `executor-base.md` (`53c76112`, `6e1a6828`, `df64a773`, `71fc23ee`).
> **Unified Chart & Table Generator (`data_visual_svg.py`) & Bilingual Recall**
> …

### [v7.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.2.0)
<sub>2026-12-16 · 5d ago</sub>

> This minor release introduces inline `data-pptx-preset` authoring shorthand with idempotent CLI expansion and instant Live Preview rendering, expands Strategist Stage-2 capability awareness and Executor contour/image-evidence co-decision, adds a factual `[CARRIERS]` image-treatment receipt to the quality gate, hardens cross-process SVG writes and icon-asset guards across the pipeline, and includes community & source-handling fixes.
> **Native Preset Shorthand & Live Preview**
> - **Inline `data-pptx-preset` shorthand & idempotent `expand` CLI**: authors can now write empty SVG-namespace `<rect data-pptx-preset="..."/>` (shapes/connectors) and `<clipPath id="..." data-pptx-preset="..." data-pptx-frame="..."/>` (single-contour image clips) directly in slide SVGs and expand them in place via `preset_shape_svg.py expand <path>` using namespace-aware Expat raw-byte span replacement that preserves line endings, comments, and editor annotations (`47c94a73`, `0feabf39`).
> - **Instant Live Preview rendering & concurrency hardening**: `svg_editor/server.py` expands preset shorthands in memory for immediate previewing, binds editor snapshots to `source_digest` (`409` on drift across edit, annotate, delete, undo, replay, and save-all), guards atomic preset child layers from destructive direct edits, and shares cooperative cross-process file locking plus symlink/junction guards (`svg_write_guard.py`) with `preset_shape_svg.py expand` and `stamp_native_fallbacks.py` (`47c94a73`, `0feabf39`, `5d3afd40`).
> - **End-to-end shorthand & icon-asset guards**: unexpanded shorthands are rejected across `svg_quality_checker.py` (including roundtrip and `icons/`), `shape_boolean_svg.py`, `stamp_native_fallbacks.py`, `finalize_svg.py`, and `svg_to_pptx.py` (including post-resource injection and nested SVG images/data URIs), and authored presets/shorthands are disallowed inside `icons/` assets and local `<use>`-referenced subtrees (`0feabf39`, `5d3afd40`, `dc679e32`).
> **Planning Awareness, Shape/Image Craft & Quality Gate**
> …

### [v7.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.1.0)
<sub>2026-12-14 · 6d ago</sub>

> This minor release aligns **Default Generate** and **Quick Generate** so both proactively include **Speaker Notes** and curated **Custom Animations** (`animations.json` with calm entrances and Morph continuity) by default, synchronizes all non-default routes and stages with the v7.0.0 architecture, hardens Beautify 1:1 data verification, canonical bounds & export gates, and companion-source imports, and includes a community style refinement for `mbb-consulting`.
> **Default & Quick Production Defaults**
> - **Speaker Notes & Custom Animations enabled by default across Generate**: unified ordinary Default Generate and Quick Generate so both proactively generate Speaker Notes and curated `animations.json` choreography (`proactive_speaker_notes: true`, `proactive_custom_animations: true`, `proactive_narration_audio: false` across Confirm UI server, 4-language frontend toggles, and workflows), while keeping `Image to PPTX` reconstruction, `Beautify` preservation defaults, Narration Audio (`false`), and standalone `svg_to_pptx.py` CLI exports without a sidecar (`fade` transition / `none` object builds) unchanged (`4bae13b2`).
> - **Quick speaker-notes embedding by default**: `svg_to_pptx.py --quick-generate` now embeds `notes/` files automatically whenever present (`--no-notes` opts out; `--with-notes` remains accepted for compatibility; missing `notes/` creates no empty notes slides) (`4bae13b2`).
> **Route Synchronization & Prompt Governance**
> - **Non-default routes & stages synced to v7.0.0**: aligned Quick Generate, Beautify PPTX, Image to PPTX, Create Template, Edit Native PPTX, Resume, Audio/Video handoff, governance docs, and `prompt_audit_manifest.json` (including cumulative default-motion load sets for Default and Quick) with the resident 20-file Executor capability bundle and single-owner rules (`413d997c`, `4bae13b2`).
> …

### [v7.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.0.0)
<sub>2026-12-14 · 7d ago</sub>

> This major release overhauls PPT Master's authoring prompt architecture (deep-cutting prompt overhead while making all 20 universal PowerPoint capability modules always-read for Executor), upgrades the default Gemini image backend to **Nano Banana 3** with native transparency support, lands a 38-item systemic hardening pass across DrawingML shapes, charts, tables, text layout, and animations, and includes 8 community fixes for source conversion, notes matching, Windows paths, and Codex CLI plugin discovery.
> **Prompt Architecture & Authoring Craft Overhaul**
> - **Always-read PowerPoint capability layer**: trimmed compliance tax and deep-cut prompt bloat (-52.9k tokens in the second-cut pass), then promoted all 20 universal PPT authoring references and an upfront PowerPoint capability map to always-read for Executor so every model starts with full visibility into shapes, effects, charts, tables, icons, formulas, hyperlinks, and narration (`333a10f4`, `aaf04a60`, `6fb3788e`, `dea20f3f`).
> - **Craft over mechanical recipes**: removed elementary visual recipes and repetitive default flourishes (cover rings, routine top-right photo chamfers), while sharpening page rhythm, open typography, layered shape anchors, split-bleed migrating titles, Morph focal-subject craft, and photo-shaping restraint (`0bb7e2ca`, `cd404696`, `73338ccc`, `3f185051`, `2ee70edf`, `79ae4348`, `dbcfffd5`).
> **AI Image Generation & Treatment**
> - **Gemini Nano Banana 3 backend**: upgraded the Gemini image backend to Nano Banana 3 with native transparent background support, preferred native transparency for illustration sheets, and updated Nano Banana 3 & OpenAI 2.6 benchmarks and `image-to-pptx` guidance (`c1ec1d10`, `4ce45a91`, `0f3a3783`, `e6896c2d`, `cbebae3f`, `12bfd494`, `80b6b19e`, `6358a540`, `f1c07aeb`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [chore(release): bump version to 7.4.0](https://github.com/hugohe3/ppt-master/commit/54e7cf09fe9ce31d82360ab84c9e54a20865c460) | hugohe3 |
| 2026-12-20 | [feat(tooling): add PPTX preview bundles, contact sheets, ODP motion c…](https://github.com/hugohe3/ppt-master/commit/019be537c6e79508e9f363dee2f05e1bea9e94dc) | hugohe3 |
| 2026-12-20 | [feat(geo-map,svg-draft): add native region fragments, region filters,…](https://github.com/hugohe3/ppt-master/commit/b912e2959b18410ff39474990d26686c15066e96) | hugohe3 |
| 2026-12-20 | [Add multi-color --fills and Natural Earth 50m ADM0 ne-admin to geo_ma…](https://github.com/hugohe3/ppt-master/commit/866eab93a85e032c4e8eb9d28eb95c94d91355ca) | hugohe3 |
| 2026-12-20 | [Add foreign administrative boundary support to geo_map.py (P0 + P1)](https://github.com/hugohe3/ppt-master/commit/24f3d8f0eb3ba6c7712caab10c911293e1cff54d) | hugohe3 |
| 2026-12-20 | [Harden non-Generate routes, subtitle ordering, and Confirm UI locks](https://github.com/hugohe3/ppt-master/commit/a13738151cc0541bdc68e0603fe8ebd57b3ec084) | hugohe3 |
| 2026-12-20 | [Prune Generate runtime prompts and fix cross-file contract drift](https://github.com/hugohe3/ppt-master/commit/73ced775da71a3d7bf3490ce7f7daefb031da5b5) | hugohe3 |
| 2026-12-20 | [Resolve remaining re-review P2s in zine gradient rule and warm-scene …](https://github.com/hugohe3/ppt-master/commit/52bae00bc516086544fb919215c3db6339337f4e) | hugohe3 |
| 2026-12-20 | [Fail closed on geo_map stat I/O errors and tighten svg-pipeline.md un…](https://github.com/hugohe3/ppt-master/commit/a89f45a065e5a1bc74c25679aa3a6b6cb4d64581) | hugohe3 |
| 2026-12-20 | [Address adversarial review findings and loosen remaining aesthetic re…](https://github.com/hugohe3/ppt-master/commit/24b62a167bb0673defb8923db2d5ef6acfbc1745) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
