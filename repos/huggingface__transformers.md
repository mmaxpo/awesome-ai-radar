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
| ⭐ **Stars** | 170.6k |
| 🍴 **Forks** | 35.7k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 584.0 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — Patch release v5.27.1
<sub>2026-12-11 · 19d ago</sub>

> **Patch release v5.27.1**
> This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:
> - Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec
> - Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif
> - Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec
> - Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 23d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 27d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 28d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 29d ago</sub>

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
| 2026-12-30 | [[serve] Unwrap processor.tokenizer before passing tokenizer to model.…](https://github.com/huggingface/transformers/commit/ecff27cf19b4fbbd7a75167eb40c8a35e12bfff6) | SindhuRaghuram97 |
| 2026-12-30 | [[serve] Return 404 instead of 500 for a model that doesn't exist (#51…](https://github.com/huggingface/transformers/commit/a5c4288a7b38d6d39c3199ce4920bbd89d699729) | woooj02 |
| 2026-12-30 | [[serve] Fix Responses API input classification and reasoning attribut…](https://github.com/huggingface/transformers/commit/2bf699379f1298050f58eb466bfa5c069d78dd44) | crunz-ailab |
| 2026-12-30 | [[serve] Keep indentation and trailing newlines in Qwen 3.5 tool-call …](https://github.com/huggingface/transformers/commit/515b5fd3ae2b72d91a3699948debfc6638142e7c) | XiaoyuanWang111 |
| 2026-12-30 | [[serve] Accept integer logit_bias values in /v1/chat/completions (#51…](https://github.com/huggingface/transformers/commit/6d3a3155880436e93826663afaefa86f97ed8377) | woooj02 |
| 2026-12-30 | [[serve] Fix output indices for streamed Responses API tool calls (#50…](https://github.com/huggingface/transformers/commit/2ef84774c2721f3ba81e95a2340ee567becf8454) | crunz-ailab |
| 2026-12-30 | [Fix Trainer imports in marimo without IPython (#52468)](https://github.com/huggingface/transformers/commit/d0e3b5a9721d3df6cf6030de8044e681c8ee9e4b) | SunMarc |
| 2026-12-30 | [Support backend-defined MoE parameter targeting in torchao (#50165)](https://github.com/huggingface/transformers/commit/1a69e1c196bdb58e5a0dafcdd508229bec4114ae) | eryk-roch |
| 2026-12-30 | [Fix Trainer training past max_steps when resuming a finished run (#52…](https://github.com/huggingface/transformers/commit/368f6c8735123225f2e6fbbaa44ff1a972c4c50e) | CyberRik |
| 2026-12-30 | [[Trainer] Accept BatchFeature when inferring batch_rebalance lengths …](https://github.com/huggingface/transformers/commit/8601fd6371bebf92b70f5a116cb6433b4be9726c) | GodRayyy |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
