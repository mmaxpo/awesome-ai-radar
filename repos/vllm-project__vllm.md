# vllm-project/vllm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vllm-project/vllm)

> A high-throughput and memory-efficient inference and serving engine for LLMs

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | TCOS |
| **Why it's worth a look** | High-throughput LLM serving engine |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 99.0k |
| 🍴 **Forks** | 26.4k |
| 🐞 **Open issues + PRs** | [12.9k](https://github.com/vllm-project/vllm/issues) |
| 💻 **Languages** | Python 86% · Rust 7% · Cuda 3% · C++ 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gpt` `llm` `pytorch` `model-serving` `transformer` `llm-serving` `inference` `llama` `amd` `cuda` `tpu` `deepseek` `qwen` `blackwell` `deepseek-v3` `gpt-oss` `kimi` `moe` `openai` `qwen3` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-02-09 |
| 📦 **Latest release** | [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 423.5 MB |
| 🌐 **Website** | https://vllm.ai |

## 📦 Recent releases

### [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
<sub>2026-12-08 · 9d ago</sub>

> **v0.35.0**
> **Highlights**
> This release features 1709 commits from 571 contributors (193 new)!
> * **New models**: Kimi K3.1 Pro is now fully servable across NVIDIA Blackwell and AMD MI355X with specialized decode, DCP, P/D disaggregation, and GQA DSpark drafts (#66037, #66532, #65685, #66027, #68701); Tencent HY4 and HY4 Flash with multimodal support, DFly speculative decoding, and ROCm MI355X enablement (#68296, #68875, #68839, #70300); Thinking Machines Inkling 2 Small (594B-A17B, 1M context, DSpark) and Inkling 2 Mini across Blackwell, Hopper, Ada, Ampere, and Rubin (#67325, #67880, #69028, #69165, #70185); NVIDIA Nemotron Shortcut (text, MTP, vision-language) (#68198) and Nemotron Labs Diffusion 3B/8B (#58387); Liquid AI LFM3-Omni (#65829); MiniCPM5-15B-A2.5B (#69127); IBM Granite Docling (#66581); ShieldGemma 2 for `/classify` (#68447); Base Labs mammoth-1 and elephant-1 (#63114); OmniASR (#69683) and Youtu-LLM (#69689) via the Transformers backend; plus DeepSeek-V4.1 support on A100 (SM80) and H100 (SM90) (#66497).
> * **Python 3.14, CUDA 13.2, and ROCm 10.1**: all release Docker images (CUDA, ROCm, XPU, CPU) move from Python 3.12 to Python 3.14 by default (#68457); the default CUDA build moves from CUDA 13.0 to CUDA 13.2.1 with FlashInfer 0.7.6.post1 (#55387, #70075, #71868); and ROCm release images and wheels upgrade to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4 (#62536, #69442).
> * **Major NVIDIA decode and prefill speedups**: GLM-5.3-Flash enables `latency_specialized` by default on GB300 (+27.0% E2E throughput, #63102, #67099), skips unused MTP post-attention rows (+4.2% E2E throughput, #67104), and enables fused all-reduce + mHC + RMSNorm on Hopper (+8.7% E2E throughput, #69001); MiniMax-M3.1-Flash CuTe DSL specialized decode on GB300 (32-33% faster decode step at concurrency 1, #66324); Hopper SM90 MegaMoE for MXFP4 and block-FP8 via DeepGEMM and FlashInfer MoE-EP (#64061, #62603, #64289, #66812); Qwen4Exp Blackwell FP8 QSA (2.63x decode/verify, 1.37-1.42x prefill, -4.4% median TPOT, #66512, #70187, #69735) and `tcgen05` / CuTe DSL hyperconnection kernels (#70160, #70329, #70750); copy-engine PP transport on by default over NVLink (#65896, #66677); and `flashinfer_nvlink_one_sided` all2all on by default on Blackwell and Rubin (+10.5% on Qwen3.5 397B NVFP4 disaggregated serving, #54268).
> …

### [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0)
<sub>2026-11-16 · 1mo ago</sub>

> **v0.34.0**
> **1,061 commits from 412 contributors (120 new).** Thank you!
> **TL;DR**
> - **10 new models** (Mistral Large 4, MiniMax-M3.1-Flash, Nemotron-3.5-Transcribe, and more!)
> - **Extensible KV cache is on by default:** vLLM sizes the KV cache from memory actually free after warmup, so most models get a bigger cache and more throughput - in most cases you should now **remove `gpu_memory_utilization`** from your configs.
> - **Model Runner V1 is gone.** Model Runner V2 is now the only GPU runner.
> …

### [v0.33.0rc3](https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3) — v0.33.0
<sub>2026-11-02 · 1mo ago</sub>

> **v0.33.0**
> **Highlights**
> This release features 927 commits from 389 contributors (122 new)!
> * **New models**: Reflection Beam-1.0 (501B MoE, 23B active) with its DFlash2 drafter (#62074), Yandex AliceAI-Foundation-80B-A3B (#57963), Recursive Flint (40B MoE, 2.5B active) (#62938), Muse Spark Open (#61879), Step-5 Preview (#61727, #63147), NVIDIA Alpamayo 2 Super (#62957), Nemotron-Labs Dory1.0-4B (#60149), Nemotron Parse 3.5 (#61651), MiniCPM-OCR 1.0 (#63095), Domyn Edge (#62544) and the ColUltraVBERT visual document retriever (#62237).
> * **PyTorch 2.14**: vLLM is upgraded to PyTorch 2.14.0, with torchvision 0.29.0 and Triton 3.8.0 (#52183).
> * **CUDA 12.9 dropped**: release wheels and images are CUDA 13.0 only. The CUDA 12.9 wheels and the `-cu129` / `-cu129-ubuntu2404` images are no longer published (#62575); use the default CUDA 13.0 artifacts instead.
> …

### [v0.32.0](https://github.com/vllm-project/vllm/releases/tag/v0.32.0)
<sub>2026-10-18 · 2mo ago</sub>

> **v0.32.0**
> **Highlights**
> This release features 814 commits from 363 contributors (121 new)!
> * **Structured decisions and generic parsers**: the new `POST /v1/systemone` endpoint answers `choice`, `noul` and `score` questions over a structured state (#59299), is served by default (#60677, #60696), and also runs on `Cloudflare/clef-omni` (#61064), `LiquidAI/d1-3B` (#60676) and DiffusionGemma (#60466). The new `hf` tool and reasoning parser (`--tool-call-parser hf`, `--reasoning-parser hf`) reads the checkpoint's `response_template`, so models that ship it need no model-specific parser (#58604, #58602), in both the Python and Rust frontends (#59005).
> * **Low-precision KV cache everywhere**: NVFP4 KV cache now runs on SM8x and SM12x (#46963), SM90 (#60620) and with XQA decode on SM12x (#60452), and on MiniMax-M3 sparse attention on SM100 (#59300); GLM-5.x defaults to an FP8 KV cache on SM100, halving KV memory per rank with 2.3-5.5% more throughput at a 7-11% TTFT cost in the PR's benchmark (#60140, #60281); `fp8_ds_mla` on SM90 gives GLM-5.3-Flash up to 31% more output throughput (#59246); ROCm gains the 4-bit `ultraquant_4bit` KV cache with about 2x the density of FP8 (#57057).
> * **Model Runner V2**: a GPU n-gram speculator with variable-length drafts (#40704), Elastic EP (#53934), pipeline parallelism with prefill context parallelism for MLA models (#59139), a stock torch.compile mode (#59079), and MRV2 is now the default on ROCm with the model-specific MRV1 exceptions removed (#56360).
> …

### [v0.31.0](https://github.com/vllm-project/vllm/releases/tag/v0.31.0)
<sub>2026-10-05 · 2mo ago</sub>

> **v0.31.0**
> **Highlights**
> This release features 717 commits from 307 contributors (96 new)!
> * **DeepSeek-V4.1-Flash performance**: FlashMLA mega attention with the V4.1 NVFP4 compressed KV cache is now the SM100 default (#56935); DeepGEMM sparse MQA logits for the indexer (#56254) and Mega-Gate fusing the gate GEMM with expert selection (#56266); decoder boundaries fuse the TP all-reduce, mHC input preparation (#57643) and the MoE finalize (#58586); a fused small-batch WO-A with inverse RoPE and MXFP8 quant on SM100/SM103 (#58634); the MXFP8 `wo_b` GEMM fused with the sequence-parallel reduce-scatter (#57428); Engram `wkv` sharded across TP ranks (#58678) and Engram host tables shared across co-located DP replicas by default (#57651); encoder CUDA graphs for the vision tower (#56625); and SWA bounded replay that keeps the sliding-window KV out of prefix caching (#56227).
> * **Fast restart**: the new `vllm preload` CLI launches the weight-cache daemon that keeps post-quantized weights resident in GPU memory across engine restarts (#56680), now with data parallelism (#57386), MTP draft models (#57312), a `/health` endpoint (#58552) and a readiness wait (#58370). Experimental initialized-engine snapshots (`vllm snapshot create/restore`) use CRIU to restore a fully initialized TP1 engine (#51360).
> * **Model Runner V2 and speculative decoding**: draft-model speculative decoding (#43091) and custom logits processors (#56497) on Model Runner V2; the new LiLiCorr drafter (#57934); async scheduling for DFlash (#58065) with the context K/V precompute captured in the draft CUDA graph (#57632); DSpark adaptive verification for Gemma4 (#57263) and variable-length decode for Kimi-K3 (#52988); a DCP target with a non-DCP DSpark draft (#56723); and MoE memory now counted during MRV2 profiling, avoiding OOMs on WideEP deployments (#57270, #58411).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [[Perf][Rust Frontend] Decode byte-level tokens incrementally from the…](https://github.com/vllm-project/vllm/commit/5a2f8102a2e5d344fe27bb241c90c01db7ba18cb) | BugenZhao |
| 2026-12-17 | [[Bugfix][Multimodal] Reject text fallback matches that change special…](https://github.com/vllm-project/vllm/commit/778527c5c04e4f0a69cd4760296a33ce92c48db9) | AndreasKaratzas |
| 2026-12-17 | [[CI/Build] Mirror nightly images to the Hugging Face container regist…](https://github.com/vllm-project/vllm/commit/1537105365d45c1003e7060b34d133aa9e021ff1) | LysandreJik |
| 2026-12-17 | [[Bugfix][Frontend] Preserve DeepSeek V4.1 grounding tokens in replaye…](https://github.com/vllm-project/vllm/commit/8d681637ea60939ec47110194cdafba08d0bdd1b) | BugenZhao |
| 2026-12-17 | [[Rust Frontend] Merge consecutive Kimi K3 text parts before encoding …](https://github.com/vllm-project/vllm/commit/d358e9685642e002b5fc248244e572eee25b28c5) | BugenZhao |
| 2026-12-17 | [[RL] Add stage_weights and trainer-managed pause APIs (#69034)](https://github.com/vllm-project/vllm/commit/a3e3e9e93a81e8e18d46b53f48e5da5a584fffc5) | hao-aaron |
| 2026-12-17 | [[Bugfix][KV Offload] Distinguish metrics from multiple secondary tier…](https://github.com/vllm-project/vllm/commit/9dbda01bbba490fa64b1f1b7681e7d9655478e5f) | guan404ming |
| 2026-12-17 | [[Bugfix][Rust Frontend] Leave the prompt out of echoed logprobs with …](https://github.com/vllm-project/vllm/commit/1bed5064fb68612543481a1b4b51e68850d7a1a6) | Woolgathererer |
| 2026-12-17 | [[CI][Tests] Lower ReplaySSM e2e memory gates from 40 GB to 24 GB (#74…](https://github.com/vllm-project/vllm/commit/45fe6b1aba65b357fa2b920860aee1ac323965f3) | Thangnguyenvn98 |
| 2026-12-17 | [[Perf][XPU] Expose per-token FP8 input quant key in XPU W8A8 kernel (…](https://github.com/vllm-project/vllm/commit/e9b9c5af91e8cafa76d1ba4e13e556778db7bc85) | tzielinski-habana |

[See all commits ↗](https://github.com/vllm-project/vllm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vllm-project/vllm.git
```
