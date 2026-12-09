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
| ⭐ **Stars** | 169.7k |
| 🍴 **Forks** | 35.4k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 580.3 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 2d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 5d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 7d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 8d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 15d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [:rotating_light: Fix (height, width) unpacking for target_sizes in Vi…](https://github.com/huggingface/transformers/commit/3117ef2dfacf2f2056474db8661944767f1f113a) | nathanteverett |
| 2026-12-09 | [Stop modular leaking deleted methods and renaming URLs (#51891)](https://github.com/huggingface/transformers/commit/a6a6a0d6dffeb6d589aeaffcb0ac5bf2d3a4108c) | Rocketknight1 |
| 2026-12-09 | [Skip already-hooked submodels in `install_all_output_capturing_hooks`…](https://github.com/huggingface/transformers/commit/98325f8f055b4d0b50c61cdb7e32db5c6809ac57) | Gitanaskhan26 |
| 2026-12-09 | [[serge] Fix 2 integration tests regressed by commit c5bd76ec51a7 (PR …](https://github.com/huggingface/transformers/commit/a5d6b33e0ce394375b01618c52d7772e3fddc0f1) | sergereview[bot] |
| 2026-12-09 | [Keep frozen parameters frozen when loading a checkpoint (#51287)](https://github.com/huggingface/transformers/commit/4a40afaf05edde8b3f0ca325b8b6efeb695ea3dd) | albertvillanova |
| 2026-12-09 | [Ban modality tokens in all generation tests that call `generate` (fol…](https://github.com/huggingface/transformers/commit/a59e7179c983180618eec69610dd545d02f53000) | ydshieh |
| 2026-12-09 | [Exporters: fix the CPU fusions on Gemma3 / PaliGemma, NNCF on Mamba2,…](https://github.com/huggingface/transformers/commit/517f63f36e4859b2351df4030abc6065b4442189) | IlyasMoutawwakil |
| 2026-12-09 | [Part 2 - use `get_config()` (#51882)](https://github.com/huggingface/transformers/commit/1bb36e75cbfc18a2fff187c06371c5f55a6bac79) | zucchini-nlp |
| 2026-12-09 | [avoid boolean mask indexing graph break in Inkling/Inkling2/Inkling2_…](https://github.com/huggingface/transformers/commit/59f21e46ebd7e33e109714702d8143707a1d8e85) | khushi-411 |
| 2026-12-09 | [Fix a cache test (#51925)](https://github.com/huggingface/transformers/commit/07fa062cc374bf77123f8810abbb028b23213fb8) | Cyrilvallez |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
