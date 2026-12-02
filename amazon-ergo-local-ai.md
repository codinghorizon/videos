---
layout: default
title: "Amazon Just Gave Away A 1.1 Trillion Parameter AI"
permalink: /amazon-ergo-local-ai/
date: 2026-12-02
---

# Amazon Just Gave Away A 1.1 Trillion Parameter AI

{% raw %}
Every figure read on 2 Dec 2026. Prices are in PRICES.md.

## Amazon just gave away a 1.1 trillion parameter model
- Model card: 1.1T total, 55B active, 256 routed experts (8 active) + 1 shared per layer, 1M context, 128K max output, knowledge cutoff June 2026, text only, always reasons. https://huggingface.co/Amazon-FMR/Ergo (the Bedrock card says May 2026 for the cutoff; we say the HF model card's June)
- config.json: 64 layers, num_dense_blocks 1 (so 63 MoE layers), 256 experts, 8 per token, hidden 8,192, vocab 262,144. https://huggingface.co/Amazon-FMR/Ergo/blob/main/config.json
- Bytes per token (our count from config.json, a shard header and the DwarfStar README; working in PRICES.md): about 60 GB MXFP4, about 52 GB 2-bit, because attention, shared expert and output head stay BF16.

## Why Amazon gave Ergo away
- TechCrunch (Julie Bort, 1 Dec 2026): "context exhaust", Ron Diamant (AWS chips VP): "they want to make sure that their prompts are private and no one sees their prompts"; runs on Trainium3. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- StockAnalysis citing CNBC: Peter DeSantis (leads Amazon's AGI unit): customers want US open-weight models "given all the uncertainty around security and regulation and supply chain access". https://stockanalysis.com/news/amazon-ergo-open-weight-ai-model/
- Amazon launch post comparison grid: Kimi K3.1 Pro, GLM 5.3, Nemotron 3 Ultra DeepSWE 3.7 vs Ergo 74.2. https://www.aboutamazon.com/amazon-ergo

## What the Ergo licence lets you do
- Licence text: grant to "any person"; conditions: AUP (Exhibit A), $20M MaaS clause (section 3, excludes internal use and own-product features), no reconstructing training data (section 4). No country clause. https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
- Bedrock regions: no cn-* region; ap-east-1 (Hong Kong) not available. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html

## How big is Amazon Ergo on Hugging Face?
- Hugging Face API file sums: Amazon-FMR/Ergo 626.10 GB; Ergo-mxfp8 1,167.27 GB; Ergo-bf16 2,215.78 GB. https://huggingface.co/api/models/Amazon-FMR/Ergo?blobs=true
- antirez/ergo-gguf Ergo-IQ2_XXS-Q2_K.gguf 368,112,467,968 bytes (368.11 GB). https://huggingface.co/antirez/ergo-gguf
- No Ergo repo under unsloth or bartowski (HF API author search, 2 Dec 2026).
- llama.cpp PR #33485 merged 2 Dec 2026. https://github.com/ggml-org/llama.cpp/pull/33485

## Can a 128GB machine run Ergo?
- DwarfStar `ergo` branch README: full 368 GB GGUF streamed from SSD on 128 GB machines; decode M5 Max 1.66, DGX Spark GB10 1.60, Strix Halo Radeon 8060S 1.02 tok/s (after a one-token prompt); 8,000-token prefill at the default chunk 56.95 / 44.44 / 18.07 tok/s (70.11 / 55.61 / 19.83 with --prefill-chunk 8192; we say the defaults). https://github.com/antirez/ds4/tree/ergo
- Framework Desktop Max+ 395 128GB: $3,449, "(Out of stock)" on 2 Dec 2026; the ds4 run was on an unnamed Strix Halo Radeon 8060S machine, so the script says "a Strix Halo mini PC". https://frame.work/products/desktop-diy-amd-aimax300/configuration/new?country=us
- DwarfStar main docs/PERFORMANCE.md: DeepSeek V4 Flash Q2 on M5 Max 128 GB, generation 39.35 tok/s at 2,048 context. https://github.com/antirez/ds4/blob/main/docs/PERFORMANCE.md
- No published Ergo run on a 256 GB machine (searched 2 Dec 2026).

## The used server that holds all of Ergo in RAM
- Xeon Platinum 8168: 6 memory channels, DDR4-2666 (Intel ARK). https://www.intel.com/content/www/us/en/products/sku/120504/intel-xeon-platinum-8168-processor-33m-cache-2-70-ghz/specifications.html
- Bandwidth ceiling is our estimate (PRICES.md derived lines); no published Ergo CPU run.

## Mac Studio 512GB: one or two?
- M5 Ultra 1.2TB/s memory bandwidth; 256GB or 512GB configurable. https://www.apple.com/mac-studio/specs/
- No published Ergo run across two Macs.

## Three DGX Sparks or eight RTX PRO 6000s
- antirez: "should also run in pipelined mode across 3 machines once pipelined execution is implemented" (AGI Hunt summary, 2 Dec 2026). https://agihunt.info/en/p/1a236ca367b79f0178b8414ed64
- DGX Spark 128 GB LPDDR5x, 256-bit, 273 GB/s. https://docs.nvidia.com/dgx/dgx-spark/hardware.html
- The llama.cpp PR names an "rtx-pro-6000x8 sandbox" without the edition; the price said is the 96GB Max-Q card's.
- llama.cpp PR #33485: rtx-pro-6000x8 sandbox, untuned, tg128 23.3 t/s, pp512 993 t/s. https://github.com/ggml-org/llama.cpp/pull/33485

## Is Ergo better than Qwen, DeepSeek or Kimi?
- Artificial Analysis Intelligence Index v5.0.2: Ergo 38, Kimi K3.1 Pro 47, DeepSeek V4.1 Flash 1017 (Max) 32, GLM-5.3 (Max) 32, Inkling 2 Small 31, Qwen3.8-Flash-Next 28, Qwen3.8 27B (Xhigh) 20, gpt-oss-120b (High) 4; Ergo 171M output tokens vs 107M median; Bedrock output speed 277 tok/s. https://artificialanalysis.ai/models/amazon-ergo https://artificialanalysis.ai/models/open-source https://artificialanalysis.ai/models/glm-5-3 https://artificialanalysis.ai/models/gpt-oss-120b https://artificialanalysis.ai/models/qwen3-8-flash-next
- Amazon's tables: DeepSWE Ergo 74.2, Kimi K3.1 Pro 77.9, Opus 5.5 71.3; Terminal-Bench 4.0 Ergo 46.2, Kimi 63.3; internal tests FrontierSWE v2 31.5 vs 29.3, Ultra Long Horizon 20.5 vs 13.1, Code Quality 32.1 vs 28.1 (Ergo wins all three). https://www.aboutamazon.com/amazon-ergo https://huggingface.co/Amazon-FMR/Ergo
- Bedrock US CRIS $1.10 / $3.30 / $0.033 (10% over Global). https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
- Licence: AUP bans include compromising system security and "intentionally circumvent safety measures or model alignment"; no reverse engineering; licensee entity is Amazon Media EU for EEA/CH/UK, Amazon.com Services elsewhere; no country restriction. https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
- Not found on Arena (lmarena) text/webdev top tables or SWE-bench, 2 Dec 2026.
- Qwen 3.8 27B Q4_K_M 16.8 GB. https://locallyexplains.site/prices/
- Strata v0.2.24 released 2 Dec 2026; model list has no Ergo; Qwen3.8-Flash-Next Q2_0 needs 37.6 GB RAM + VRAM. https://github.com/Niko1221/Strata https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md

## Bedrock at $1 per million tokens versus a home rig
- Bedrock: $1 in, $3 out, $0.03 cached per million tokens. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
- AI SWE task: $1.41 and 14.3 minutes per task (launch post). https://www.aboutamazon.com/amazon-ergo
- Break-even maths: PRICES.md.
{% endraw %}
