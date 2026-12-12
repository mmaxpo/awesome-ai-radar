# huggingface/transformers

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/huggingface/transformers)

> 🤗 Transformers: the model-definition framework for state-of-the-art machine learning models in text, vision, audio, and multimodal models, for both inference and training. 

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | The model-definition library behind most open models |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 169.8k |
| 🍴 **Forks** | 35.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 580.4 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — Patch release v5.27.1
<sub>2026-12-11 · yesterday</sub>

> **Patch release v5.27.1**
> This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:
> - Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec
> - Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif
> - Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec
> - Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 5d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 8d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 10d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 11d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [Make `UnittestCompatMixin` honor class-level skips and `setUpClass` /…](https://github.com/huggingface/transformers/commit/3924b12e5eb50c905ddbca311c829b31e8b2707b) | ydshieh |
| 2026-12-12 | [[serge] Fix 1 integration test for model `exaone4` failing with `OOM`…](https://github.com/huggingface/transformers/commit/bfd7eeb78ba798ea9d6528b7b6e6901c4e662248) | sergereview[bot] |
| 2026-12-11 | [Compute transition scores using the vocabulary width emitted by gener…](https://github.com/huggingface/transformers/commit/228fb4590c2bb124b01671631881fe1e2b120884) | ningsiyuan1024 |
| 2026-12-11 | [Fail test_output_router_logits_from_config when a MoE output has no r…](https://github.com/huggingface/transformers/commit/2b15259ebc1d85032c9b0e8b80a18e71e7199dcc) | albertvillanova |
| 2026-12-11 | [Remove unused file (#52000)](https://github.com/huggingface/transformers/commit/06eda78a735224932cfbc062ac3ad8a58e1aa125) | tarekziade |
| 2026-12-11 | [[serge] Fix 1 integration test for model `jev` failing with `import_o…](https://github.com/huggingface/transformers/commit/5efef10022f7f5b0d2cf8c67307038f2467de964) | sergereview[bot] |
| 2026-12-11 | [Fix Trainer leaking gradients across epochs with IterableDataset and …](https://github.com/huggingface/transformers/commit/df3d868323bb943d8faad6f40835fa5b7aa4fcb7) | Kaif10 |
| 2026-12-11 | [Name the missing library when AutoTokenizer can't load a tokenizer (#…](https://github.com/huggingface/transformers/commit/3ceb352d0e52a1d9298c5f5263892574603aaff9) | nafiurahman00 |
| 2026-12-11 | [Migrate `BertModelTest` and `LlamaModelTest` off `unittest.TestCase` …](https://github.com/huggingface/transformers/commit/4ea9883b48bc61b41a5b07989bdc6c453c613ed6) | ydshieh |
| 2026-12-11 | [Deprecate creating a cache without config (#52006)](https://github.com/huggingface/transformers/commit/14422a8091ec8ffd428903dacf1634e2a6bc2372) | Cyrilvallez |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
