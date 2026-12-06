# Biohub/esm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Biohub/esm)

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧬 AI for science |
| **Project** | — |
| **Why it's worth a look** | ESM3 and ESM C protein language models (successor to Meta's ESM) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 3.0k |
| 🍴 **Forks** | 410 |
| 🐞 **Open issues + PRs** | [81](https://github.com/Biohub/esm/issues) |
| 💻 **Languages** | Jupyter Notebook 55% · Python 44% |
| 📜 **License** | Other |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (yesterday) |
| 📅 **Created** | 2024-06-25 |
| 📦 **Latest release** | [v3.5.1](https://github.com/Biohub/esm/releases/tag/v3.5.1) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 12.0 MB |

## 📦 Recent releases

### [v3.5.1](https://github.com/Biohub/esm/releases/tag/v3.5.1)
<sub>2026-12-04 · yesterday</sub>

> * Updated defaults to use ESMFold2.1 and ESMFold2.1-Fast. Version 2.1 of these models solves #326 and #434

### [v3.5.0](https://github.com/Biohub/esm/releases/tag/v3.5.0)
<sub>2026-11-18 · 17d ago</sub>

> * Improvement of "fused" mode which is now 2X+ faster than baseline
> * Introduced "fast" mode which is ~7X faster than baseline
> * Introduced "big" mode supporting longer sequences on one or multiple GPUs. On 4 H100 you can now fold 12k AA sequences
> * Various small fixes

### [v3.4.3](https://github.com/Biohub/esm/releases/tag/v3.4.3)
<sub>2026-11-09 · 26d ago</sub>

> * bug fixes
> * bump transformers version to >= 5.16

### [v3.4.2](https://github.com/Biohub/esm/releases/tag/v3.4.2)
<sub>2026-10-30 · 1mo ago</sub>

> - Added the Batch API (`ForgeBatchClient`) for folding, plus max-accuracy folding with ESMFold2 Pro (see `cookbook/snippets/batch.md` and `cookbook/snippets/fold_max_accuracy.md`)
> - Released the 2025-cutoff ESMFold2 model
> - fp8 inference for the ESMC backbone in ESMFold2, plus faster decode and caching
> - cuequivariance and xformers are no longer dependencies; the `"fused"` Triton backend works with a plain `pip install esm`
> - Pinned biotite < 2, which broke `ProteinComplex.from_rcsb`
> - SDK clients now time out after 125s instead of waiting forever, and guided generation retries transient API errors
> …

### [v3.4.1.post1](https://github.com/Biohub/esm/releases/tag/v3.4.1.post1)
<sub>2026-09-16 · 2mo ago</sub>

> This releases brings better compatibility between different implementations (HF / esm / mlx_lm) and allows use of a single set of model weights for all implementations. It also fixes multiple bugs
> - mol_type compared against MOL_TYPE_NONPOLYMER (3), not a private constant (4)
> - ESMC fused-kernel warnings appeared for non GPU machines, now gated on torch.cuda.is_available()
> - disto_cond / disto_cond_mask accepted in the experimental forward, EsmFold2Experimental now working as intended
> - A bug in the SAE implementation produced wrong results for a subset of SAE checkpoints. Fixed (bug fix)
> - Added SAE tests
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Bump version to 3.5.1 (#437)](https://github.com/Biohub/esm/commit/0e49787c701f63416d39b0007a2ee4269e740620) | faustomilletari |
| 2026-12-04 | [ESMFold2.1 (2026-12-03) (#436)](https://github.com/Biohub/esm/commit/5aa44fad5d2e3887011474fb720c4ca3652177dc) | faustomilletari |
| 2026-11-20 | [Update docs (#433)](https://github.com/Biohub/esm/commit/d49ee4606ea4a95a8bc7388171a6e21fefdf1c26) | faustomilletari |
| 2026-11-18 | [Sync OSS esm 3.5.0 (#432)](https://github.com/Biohub/esm/commit/42fc6babbfe499aeb42beaba232376d4e811bd71) | faustomilletari |
| 2026-11-09 | [Bump version to 3.4.3 (#428)](https://github.com/Biohub/esm/commit/fddac936fc921445da2d099a3e4f7ae928717292) | faustomilletari |
| 2026-11-06 | [Various improvements 2026-11-06 (#427)](https://github.com/Biohub/esm/commit/90d6497a546bb55929c2d3ca2e313d4613ec1922) | faustomilletari |
| 2026-10-29 | [Sync OSS esm 3.4.2 (#426)](https://github.com/Biohub/esm/commit/8f0834cbc350aeaf507f755475873f7c61fa44a1) | ebetica |
| 2026-10-21 | [release batch API, max accuracy folding (#424)](https://github.com/Biohub/esm/commit/296637a50f9f837aaa2a2231030c13141c265bd7) | imathur1 |
| 2026-09-16 | [Esm 3.4.1.post1 (#404)](https://github.com/Biohub/esm/commit/43b4548b86762edfa747b07d5f440aad3c33acee) | faustomilletari |
| 2026-09-03 | [OSS esm 3.4.1](https://github.com/Biohub/esm/commit/bf343ba264b650dff7a073643725f9aaa1fdbe8d) | faustomilletari |

[See all commits ↗](https://github.com/Biohub/esm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Biohub/esm.git
```
