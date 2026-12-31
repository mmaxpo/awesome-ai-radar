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
| ⭐ **Stars** | 87.9k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [5](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v8.5.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.5.0) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 146.1 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v8.5.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.5.0)
<sub>2026-12-31 · today</sub>

> This minor release expands PPT Master into a 25-preset multi-surface design system with surface-aware archetypes and typography norms, upgrades `inspect-reference` to full-deck multimodal inspection across PPTX, PDF, and static images, refines dense-deck motion defaults and Beautify VI palette anchoring, and ships targeted fixes across ChartEx waterfall charts, structured layout export, PDF table reconstruction, and orientation-aware image search.
> **Multi-Surface Canvas Catalog & Surface Archetypes**
> - **Canva-aligned 25-preset canvas system**: expanded `CANVAS_FORMATS` and `canvas-formats.md` with Canva-aligned presentation, print, social, cover, ultra-wide, standee, card, and e-commerce presets, preset-specific margins and keep-clear safe zones, alias normalization, Confirm UI catalog/validation/UX improvements, and updated position calculation (`d52aa544`, `1045c74e`, `bf3b66f9`, `fa361d0b`).
> - **Surface archetypes & viewing-distance typography norms**: introduced `surface-archetypes.md` covering format-native composition, viewing-distance font norms, and static defaults for non-slide media, paired with localized surface-aware delivery placeholders and production default hints in Confirm UI (`b4bdefaa`, `9d069fc9`).
> - **Surface-aware quality checker**: de-biased readability and table checks for non-slide surfaces and forwarded initialized format metadata reliably across workflow commands (`2dacfc3b`).
> **Full-Deck Visual Reference Inspection (`inspect-reference`)**
> …

### [v8.4.1](https://github.com/hugohe3/ppt-master/releases/tag/v8.4.1)
<sub>2026-12-30 · today</sub>

> This patch release strengthens out-of-the-box visual richness and runtime reliability across Quick Mode and Guided Mode: adding a tiered `preflight.py` dependency gate, hardening Live Preview startup and local UI server locks, upgrading composition recall to 9-tile sampling, activating reusable role-tiered canvas grounds and transparent spot-illustration sheets under a default-on capability kit, adding composite backdrop contrast verification, and recording provenance automatically for AI-generated and sliced assets.
> **Preflight Gate, Live Preview & Local UI Hardening**
> - **Tiered dependency preflight (`preflight.py`)**: introduced profile- and feature-scoped startup dependency validation (`--profile`, `--require`), interpreter path preservation, real version/API probes, Windows quoting fixes, explicit surfacing of import failures, and remote-document preflight scoping (`78d2a2ed`, `013bddf7`, `d857dcb0`).
> - **Live Preview & local server reliability**: restored default pre-P01 Live Preview auto-startup, guarded plain-mode reuse when `--live` is requested, enforced route revision gates on browser re-export, bypassed environment proxies for loopback `/api/health` checks (`urlopen_local`), verified server identity across `confirm_ui` / `svg_editor`, added frontend `/api/config` retries, and recovered dead/recycled self-PID locks cleanly before daemon spawn (`970347aa`, `db8f20b8`, `6c871697`, `c8157fc9`).
> - **Intake & image-validation security**: hardened HTML/web intake against non-public targets and WeChat anti-bot challenge false positives, fixed bounded response streaming, validated XML prolog `<!ENTITY` guards, aligned SVG asset metadata, and passed `inspect-images` cleanly (`afdbb29f`, `8023bd04`, `d857dcb0`).
> **Composition Recall, Default-On Capability Kit & Visual Craft**
> …

### [v8.4.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.4.0)
<sub>2026-12-30 · yesterday</sub>

> This feature release overhauls composition recall with role-aware and tone-aware sculpted silhouette sampling, adds anti-monopoly diversity across an expanded cover/section contour pool, strengthens native shape and element authoring (`data-pptx-preset`, bindable connectors, studio cutouts, device frames, and visual grounding), streamlines CLI ergonomics across recall/diagram/chart/text tools, hardens public-only image downloads, and incorporates four community fixes for macOS symlinks, Mermaid, Excel, and DOCX conversion.
> **Composition Recall, Silhouette Sampling & Visual Craft**
> - **Role-aware & tone-aware silhouette sampling**: added natural slide-role filtering (`--role cover|toc|section|content|ending`, repeatable), visual register tagging (`--tone restrained|expressive` with automatic register mixing on covers, dividers, and endings), objective `pathops` framing telemetry (`windows`, `span_ar`, `slot_ar`, `coverage`, `center`), and flexible `1..W` multi-window binding (`panorama=True/False`, `slot_groups`, `study.clip()`) (`e1286b75`, `20cbca93`, `13a2e3bd`, `abdb748e`, `f1f44226`, `0782993c`).
> - **Curated cover/section contours & anti-monopoly sampling**: expanded the curated zero-overlap contour pool with `C014`, `B450`, `B506`, `B527`, `C022`, `C063`, and `B201` (and broadened role coverage on `studio:383`, `studio:380`, `C003`, and `C030`), aligned `studio:145` into a zero-overlap slanted 2×3 grid, gave vetted flexible single-photo panoramas Tier-1 parity, switched bucket filling to candidate-weighted selection with rank-preserving presentation shuffles, auto-inferred `--list` for standalone `--sample`, and fixed `--job --tone` filtering on formal `references` (`1c352e36`, `97c435a3`).
> - **Featured default recall pool & group-level competition**: marked 125 visual, chart, and table study groups as `"featured": true` (keeping all long-tail text grids available via `--all`, `--list`, `--method`, `--group`, and direct handles), upgraded `_shortlist()` to group-level competition per tier, and fixed positive `--images` and `--technique` ranking (`3ef93281`).
> **Native Shapes, Elements, Motion & Authoring Guidance**
> …

### [v8.3.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.3.0)
<sub>2026-12-27 · 4d ago</sub>

> This feature release restores direct hand-written native SVG authoring with full 10-dimension mental planning and mutable `(Reference)` defaults, adds end-to-end source-to-OOXML data reconciliation, selection-scoped live-preview editing with rollback, visual diagnostics and cross-slide rhythm analysis, compact round-trip native text editing, ink-height OCR calibration, and configurable Google Cloud Vertex AI support for Gemini image generation.
> **Authoring Workflow, Planning & Visual Craft**
> - **Direct native SVG authoring & per-slide composition**: switched flat Generate back to serial hand-written native SVG by default (keeping `svg_slide.py` as an optional Python helper), expanded inline diagram declarations, and removed rigid composition quotas while keeping explicit layout requirements (`173abeb0`, `b7b4a611`, `609523eb`).
> - **Full 10-dimension planning with mutable `(Reference)` lock semantics**: restored full 10-dimension `design_spec` thinking in both Quick Mode (silent, in-context) and Guided Mode (written `design_spec.md` where open AI-authored choices carry `(Reference)` and `compile-lock` locks only explicit restrictions), restored open `>=3` multi-style reference exploration, and hardened `(Reference)` consumers (`9e4cfc8f`, `73a11371`, `82b27097`, `e38847de`).
> - **Framing telemetry & open-layout craft**: added objective framing telemetry (`[CARRIERS]`) to `svg_quality_checker.py` and `quick-verify`, frameless diagram `fill=none` support, and open-layout bleed/divider/text-stack primitives in `svg_slide.py` (`e919bc03`, `481a1363`, `77c1b65c`).
> - **Image prompt realism guard**: blocked cross-scene `reference_image` cloning and reinforced the documentary boundary for real people, landmarks, artworks, and products (`8afb4152`).
> …

### [v8.2.0](https://github.com/hugohe3/ppt-master/releases/tag/v8.2.0)
<sub>2026-12-25 · 5d ago</sub>

> This feature release streamlines the native-editing profile, closes PPTX-to-SVG roundtrip gaps, upgrades typography and layout spacing verification, strengthens visual restraint and ground-polarity craft across styles, and hardens native chart, table, formula, and PDF/ODP delivery gates — validated across 27 rebuilt/blind-tested gallery decks and 208 test modules (3,095 passing tests).
> **Two-Route Streamlining, Templates & Visual Craft**
> - **Streamlined `edit-native-pptx` profile**: demoted `edit-native-pptx` into a lightweight Quick-first profile under the two top-level routes while preserving source-shell fidelity and native overlay workflows (`080a7fcf`).
> - **High-density research grant defense template**: added a structured research grant defense deck template for technical funding reviews (`e5817cd8`).
> - **Editorial restraint, anti-boxification & ground-polarity consistency**: clarified `Grid`/`Rect` as spatial alignment coordinates (not mandatory card boxes), kept covers, dividers, `presentation`/narrated slides, and cultural/poster/editorial spreads open and breathing while preserving filled cards for meaningful grouping, comparison, dense metrics, and style-led layouts, kept nocturnal/dark-scene decks on unified dark grounds across content slides, removed hardcoded color names from `paper-cut.md`, and aligned fact-ID provenance across `artifact-ownership.md`, `plan-core.md`, and `executor-base.md` while keeping all prompt budgets green (`328ca4ad`, `7012db28`, `4bbbc82c`, `2f948170`).
> - **Quick Mode structured-template safeguard**: added a project-level quality warning and veto when an installed `layout`/`deck` workspace exports flat instead of structured layouts (`a073b9b0`, `328ca4ad`, `76b623d9`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [chore(release): bump version to 8.5.0](https://github.com/hugohe3/ppt-master/commit/9da5fb9e16524010dd74be36a1b4dd0eccc662ea) | hugohe3 |
| 2026-12-31 | [Revert "feat(adapt): add Phase 1 cross-format project adaptation work…](https://github.com/hugohe3/ppt-master/commit/f3298244535ae680b9737be5d6529b739eac43b4) | hugohe3 |
| 2026-12-31 | [feat(adapt): add Phase 1 cross-format project adaptation workflow and…](https://github.com/hugohe3/ppt-master/commit/e3096a3697b4128e2ee447a6512debe467faa423) | hugohe3 |
| 2026-12-31 | [docs(workflows): tighten dense-deck motion defaults and beautify VI a…](https://github.com/hugohe3/ppt-master/commit/62c57bf059e52a2ac7507a8cc2b90d6bfd586c73) | hugohe3 |
| 2026-12-31 | [fix(image-search): apply orientation-aware default dimension floors](https://github.com/hugohe3/ppt-master/commit/fe8b4c46a64fccb7b330d1bf315937aaedbd9ffd) | hugohe3 |
| 2026-12-31 | [fix(beautify): avoid double-counting round-chart companion legends](https://github.com/hugohe3/ppt-master/commit/e0217516fc09208860a5682ab1a8f783b24ea206) | hugohe3 |
| 2026-12-31 | [fix(pdf-to-md): reconstruct booktabs bold tables by x-position and ca…](https://github.com/hugohe3/ppt-master/commit/8bd86105647103552ce7b893528d67f3fcb9ed92) | hugohe3 |
| 2026-12-31 | [fix(svg-to-pptx): preserve layout slot width for structured text plac…](https://github.com/hugohe3/ppt-master/commit/c73376d6b2610c4c10dcb6d32c7cc35a5fb883b3) | hugohe3 |
| 2026-12-31 | [fix(chartex): resolve waterfall theme styling and optional value axis](https://github.com/hugohe3/ppt-master/commit/c0b881cb3ff9e302d68814b9b3ea118fe5ca43a1) | hugohe3 |
| 2026-12-31 | [docs(motion): default dense reading/discussion decks to transition-on…](https://github.com/hugohe3/ppt-master/commit/26d5e4c68532ba0dd55e57e73327ef9a0fa5aa4d) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
