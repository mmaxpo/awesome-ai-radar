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
| ⭐ **Stars** | 84.9k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [1](https://github.com/hugohe3/ppt-master/issues) |
| 💻 **Languages** | Python 95% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `powerpoint` `pptx` `presentation` `office` `slides` `powerpoint-generation` `ppt` `slide` `aippt` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2025-12-10 |
| 📦 **Latest release** | [v7.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.1.0) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 140.3 MB |
| 🌐 **Website** | https://hugohe3.github.io/ppt-master-examples/ |

## 📦 Recent releases

### [v7.1.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.1.0)
<sub>2026-12-14 · yesterday</sub>

> This minor release aligns **Default Generate** and **Quick Generate** so both proactively include **Speaker Notes** and curated **Custom Animations** (`animations.json` with calm entrances and Morph continuity) by default, synchronizes all non-default routes and stages with the v7.0.0 architecture, hardens Beautify 1:1 data verification, canonical bounds & export gates, and companion-source imports, and includes a community style refinement for `mbb-consulting`.
> **Default & Quick Production Defaults**
> - **Speaker Notes & Custom Animations enabled by default across Generate**: unified ordinary Default Generate and Quick Generate so both proactively generate Speaker Notes and curated `animations.json` choreography (`proactive_speaker_notes: true`, `proactive_custom_animations: true`, `proactive_narration_audio: false` across Confirm UI server, 4-language frontend toggles, and workflows), while keeping `Image to PPTX` reconstruction, `Beautify` preservation defaults, Narration Audio (`false`), and standalone `svg_to_pptx.py` CLI exports without a sidecar (`fade` transition / `none` object builds) unchanged (`4bae13b2`).
> - **Quick speaker-notes embedding by default**: `svg_to_pptx.py --quick-generate` now embeds `notes/` files automatically whenever present (`--no-notes` opts out; `--with-notes` remains accepted for compatibility; missing `notes/` creates no empty notes slides) (`4bae13b2`).
> **Route Synchronization & Prompt Governance**
> - **Non-default routes & stages synced to v7.0.0**: aligned Quick Generate, Beautify PPTX, Image to PPTX, Create Template, Edit Native PPTX, Resume, Audio/Video handoff, governance docs, and `prompt_audit_manifest.json` (including cumulative default-motion load sets for Default and Quick) with the resident 20-file Executor capability bundle and single-owner rules (`413d997c`, `4bae13b2`).
> …

### [v7.0.0](https://github.com/hugohe3/ppt-master/releases/tag/v7.0.0)
<sub>2026-12-14 · yesterday</sub>

> This major release overhauls PPT Master's authoring prompt architecture (deep-cutting prompt overhead while making all 20 universal PowerPoint capability modules always-read for Executor), upgrades the default Gemini image backend to **Nano Banana 3** with native transparency support, lands a 38-item systemic hardening pass across DrawingML shapes, charts, tables, text layout, and animations, and includes 8 community fixes for source conversion, notes matching, Windows paths, and Codex CLI plugin discovery.
> **Prompt Architecture & Authoring Craft Overhaul**
> - **Always-read PowerPoint capability layer**: trimmed compliance tax and deep-cut prompt bloat (-52.9k tokens in the second-cut pass), then promoted all 20 universal PPT authoring references and an upfront PowerPoint capability map to always-read for Executor so every model starts with full visibility into shapes, effects, charts, tables, icons, formulas, hyperlinks, and narration (`333a10f4`, `aaf04a60`, `6fb3788e`, `dea20f3f`).
> - **Craft over mechanical recipes**: removed elementary visual recipes and repetitive default flourishes (cover rings, routine top-right photo chamfers), while sharpening page rhythm, open typography, layered shape anchors, split-bleed migrating titles, Morph focal-subject craft, and photo-shaping restraint (`0bb7e2ca`, `cd404696`, `73338ccc`, `3f185051`, `2ee70edf`, `79ae4348`, `dbcfffd5`).
> **AI Image Generation & Treatment**
> - **Gemini Nano Banana 3 backend**: upgraded the Gemini image backend to Nano Banana 3 with native transparent background support, preferred native transparency for illustration sheets, and updated Nano Banana 3 & OpenAI 2.6 benchmarks and `image-to-pptx` guidance (`c1ec1d10`, `4ce45a91`, `0f3a3783`, `e6896c2d`, `cbebae3f`, `12bfd494`, `80b6b19e`, `6358a540`, `f1c07aeb`).
> …

### [v6.11.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.11.0)
<sub>2026-12-07 · 8d ago</sub>

> This minor release adds per-item transparency, animated GIF, and dependency-ordered reference-image editing directly to `image_gen.py --manifest`, improves native-alpha contact-sheet slicing in `slice_images.py`, fixes a false native table fill-parity block on `style.body_fill` / `style.band_fill`, and bundles Windows UTF-8 and text-wrapping fixes from the community.
> **AI Image Generation & Slicing**
> - **Unified mixed manifests (`image_gen.py`, `backend_openai.py`)**: `image_prompts.json` items now support optional `background` (`auto` | `opaque` | `transparent`), `reference_image` (with automatic DAG wave scheduling when referencing a same-manifest producer and cascade failure if the producer fails), `gif_frames` (2–16, OpenAI GPT Image 2.6+), and `gif_frame_ms`, alongside a single-image CLI `--background` option and per-call `background` overrides in the OpenAI backend (`4db48b29`, `5f8021c2`).
> - **Native-alpha contact-sheet slicing (`slice_images.py`)**: `--strict-alpha` failures on natively transparent sheets no longer sample hidden border RGB or print chroma-key `--bg`/`--tolerance` rerun advice; interior grid dividers that cross content now snap within ±25% of one cell span into nearby ≥2 px transparent (`alpha < 20`) gutters (row-first with column-first fallback), preventing organic silhouettes from clipping across nominal midlines (`ad487b74`, `f0fe791d`).
> **Converter, Quality Checker & CLI**
> - **Native table fill parity (`svg_to_pptx/native_objects/table.py`)**: `_native_table_fill_warnings` now shares `_resolved_table_cell_fill` with the exporter so whole-body or banded fallback rectangles carried by `style.body_fill` / `style.band_fill` no longer emit false fill-projection warnings (`e8950214`).
> …

### [v6.10.1](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.1)
<sub>2026-11-30 · 15d ago</sub>

> This patch release hardens concurrent project source imports, tightens Windows preview-server hosting behavior, redacts Pixabay API keys from error logs, and removes dev-only regression tests from the distributed skill-only ZIP so static skill security scanners no longer trip on test fixtures.
> **Packaging and Security**
> - **Skill-only release ZIP**: excluded `skills/ppt-master/scripts/tests/**` from `ppt-master-skill-v6.10.1.zip` (tests remain in the Git repository and full source archives) and replaced the `/etc/passwd` placeholder in `test_web_to_md_security.py` with `file:///fixture/example.txt` while keeping all URL-rejection and response-close assertions intact (#360, `6b01ba10`).
> - **Image search**: redacted Pixabay's query-string `key` parameter in `_try_provider` error messages so failed HTTP or transport requests never leak API credentials to stderr or error summaries (`758f825d`).
> **Project Management and Local Servers**
> - **Source import**: serialized overlapping `project_manager.py import-sources` runs per project with OS-level locking (`fcntl.flock` on POSIX, `msvcrt.locking` on Windows) to prevent filename collisions under `sources/` and lost updates to `images/image_manifest.json` (#359 by @jaewon0502, `f67aa5cf`).
> …

### [v6.10.0](https://github.com/hugohe3/ppt-master/releases/tag/v6.10.0)
<sub>2026-11-19 · 26d ago</sub>

> Personal templates created through Create Template now live in a Git-ignored local library so repository updates never trip over personal registrations, the OpenAI image backend defaults to `gpt-image-2.6-sunburst`, Volcengine adds Seedream 5.0 with Ark as the default gateway, and a set of conversion, icon, notes, and Edit Native round-trip fixes resolves silent content loss and export aborts.
> **Templates and repository updates**
> - Personal library workspaces and indexes now default to Git-ignored `skills/ppt-master/templates/local/<kind_dir>/` while official built-in templates stay read-only unless `--builtin` is passed to `register_template.py`. Confirm UI, chat discovery, `apply_template.py`, and `mirror_template_materialize.py` merge built-in and local layers in memory without mutating tracked files (`fd2f058d`, `7e0df670`).
> - `update_repo.py` automatically migrates additive unstaged personal entries out of tracked `*_index.json` files into `templates/local/` before `git pull --ff-only`, so existing clones with registered custom templates update cleanly (`fd2f058d`).
> **AI image generation**
> - The OpenAI backend defaults to `gpt-image-2.6-sunburst` across `image_gen.py`, `.env.example`, and documentation (`5495a5cb`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Merge pull request #376 from codemaster844/omml-func-names](https://github.com/hugohe3/ppt-master/commit/a8b61392b25a3478748f7ea44f9452bf5bd67ee8) | hugohe3 |
| 2026-12-15 | [fix(source-to-md): write unknown OMML function names as operators](https://github.com/hugohe3/ppt-master/commit/7ca20e03147f44df1172e51d7f80b5c24bfddd61) | codemaster844 |
| 2026-12-15 | [fix(image-gen): accept UTF-8 BOM when loading image prompt manifests](https://github.com/hugohe3/ppt-master/commit/7cd5d43420292f04db6815fcc26d7023eeb0edfe) | hugohe3 |
| 2026-12-14 | [chore(release): bump version to 7.1.0](https://github.com/hugohe3/ppt-master/commit/ed319aafd559e41cf7980ef70ab84ec24f68c059) | hugohe3 |
| 2026-12-14 | [feat(generate): enable speaker notes and custom animations by default…](https://github.com/hugohe3/ppt-master/commit/4bae13b2ddd7e6c854315ad39fc6288b80f05990) | hugohe3 |
| 2026-12-14 | [fix(quality-gate,project-manager): enforce canonical bounds gate and …](https://github.com/hugohe3/ppt-master/commit/4b2b0c9c0bb3a73d79e493799fc483be727e026e) | hugohe3 |
| 2026-12-14 | [Merge pull request #383 from kevindesuyo/fix/mbb-evidence-density](https://github.com/hugohe3/ppt-master/commit/956771fd2206b4ee111d7d2adac6555627f965d8) | hugohe3 |
| 2026-12-14 | [docs(mbb-consulting): allow one decisive exhibit when panels would re…](https://github.com/hugohe3/ppt-master/commit/3c9a265f0674e3a01847e6704b3b640ab28d698a) | kevindesuyo |
| 2026-12-14 | [docs(prompts): synchronize non-default routes, stages, governance, an…](https://github.com/hugohe3/ppt-master/commit/413d997c0363c37f9d3f6b1b0a4c59e636f376e0) | hugohe3 |
| 2026-12-14 | [fix(beautify,ooxml): verify chart data values, table cell grids, mult…](https://github.com/hugohe3/ppt-master/commit/7454304453734f7bd91e05d3d8edf117309ade3b) | hugohe3 |

[See all commits ↗](https://github.com/hugohe3/ppt-master/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hugohe3/ppt-master.git
```
