---
layout: default
title: "The Best Local AI On 10GB VRAM"
permalink: /best-local-ai-10gb-vram/
date: 2026-12-24
---

# The Best Local AI On 10GB VRAM

{% raw %}
Every page read 24 December 2026. Nothing here was run by us: every speed and score belongs to the
project, company or person named beside it. "Our sum" marks figures worked out from sourced ones.
Loads are in GiB, the unit a graphics card's memory is counted in; download pages use the smaller GB.

## 177.5 tok/s on a 10GB RTX 3080
- Qwen 4 35B (GSQ-RCO Q3_K) in Strata 0.2.37 on an RTX 3080 10GB, 177.5 tok/s, thinking off, FP8 context memory and the MTP helper: https://x.com/PaulGug/status/2135326985052131779
- “I have a 3080 @ 10 G. I'm so sad” is a viewer's comment on one of our own videos.

## Your 10GB card really has 9GB to spend
- Windows 11, idle 8GB RTX 3060 Ti: 7,140 of 8,191 MiB offered to llama.cpp, so about 1GB held back. Said as seven of eight: https://github.com/ggml-org/llama.cpp/issues/30250
- Our sum: 10 - 1 = 9.

## Best overall on the card alone: Muse Glimmer 1.5
- Artificial Analysis Intelligence Index: Muse Glimmer 1.5 31, Qwen 4 35B 24 (highest thinking effort). Non-hallucination: 66.1 and 79.6: https://artificialanalysis.ai/leaderboards/models
- IQ2_XS: 7.73GB in graphics memory, the rest of the download in normal RAM; 95.9% of the full model's average, the lab's own figure; IQ3_XXS 99.7%: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Our sum: 9 - 7.73 = 1.27GB left. 32,768 tokens of context at the model's published layer settings is about 0.5GB: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- Strata 0.2.38, without and with the helper (drafter): RTX 3060 12GB 26 and 43 tok/s, RTX 2080 Ti 11GB 28 and 28, RTX 3090 53 and 95. Strata calls it a fit for 11GB to 32GB cards: https://github.com/Niko1221/Strata/releases/tag/v0.2.38
- Memory bandwidth, RTX 3080 10GB 760 GB/s, RTX 3060 360 GB/s: https://rigprice.com/gpu/rtx-3080-10gb/ · https://rigprice.com/gpu/rtx-3060-12gb/

## Best for long documents: Ternary Bonsai 2.5
- PTQ1_0 MTP, 5.80GB; needs PrismML's own llama.cpp; Q2_0 runs in the normal one: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
- RTX 3080 10GB, Ryzen 5 5600X, 32GB of RAM, Windows 11: 96K context with 4 bit context memory, all on the card, 128 tok/s in short chats, prompt reading 1,099 tok/s; at 128K, 12 tok/s; at 65K, 137 to 147: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/discussions/17
- Our sums: 96,000 tokens is about 70,000 words; 96,000 / 1,099 = 87 seconds of reading.

## Best for speed: MiniCPM5 15B
- Q4_K_M, 8.49GB: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF
- Five models on one RTX 3080 10GB at the same context: MiniCPM5 146 tok/s, Gemma 4 12B 72: https://x.com/PaulGug/status/2128947448051569036
- Our sum: 9 - 8.49 = 0.51GB, at most about 19,000 tokens.

## Best for coding: Qwen 4 35B, if you have 32GB of RAM
- GSQ-RCO Q3_K, 14.07GB wanted in graphics memory; lookup table 21.76GB or 40.96GB (recommended); same coding agent test, one run each, two points apart: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- 177.5 tok/s, prompt reading 3,318 tok/s, 51K context, 123.4 tok/s at default settings: https://x.com/PaulGug/status/2135326985052131779
- Our sum: 51,000 / 3,318 = 15 seconds.
- 32GB of system RAM on an earlier run of the same file: https://x.com/Oluwaphilemon1/status/2133755147582878199
- LiveCodeBench: Glimmer 85.90, Qwen 4 71.62: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- First answer after 31 seconds on low thinking and 86 on high, an earlier setup: https://x.com/PaulGug/status/2130044930433458204
- Strata 0.2.41 fixes a crash on 6GB to 16GB cards: https://github.com/Niko1221/Strata/releases/tag/v0.2.41
- Bonsai on an 8GB RTX 5060 laptop, 54,016 tokens of context, 75 of 78 small coding jobs: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/discussions/14

## Best for images: Qwen-Image 2.1 Turbo
- RTX 3080 10GB: Qwen-Image 2.1 Turbo 12.6 seconds of drawing, FLUX 3 Klein 18.8, loading and prompt reading extra. With prompt helpers FLUX won 26, Qwen 12, 80 ties; without, 22 and 18. Qwen peaked at 6.4GB; its prompt reader ran on the processor and took over 30GB of RAM; FLUX needed a code patch: https://hausmer.com/posts/flux-3-klein-vs-qwen-image/
- Licenses: Qwen's is non commercial; FLUX lets businesses under $5M of revenue sell the output. Linked from the same page.
- Our sum: 9 - 6.4 = 2.6GB, said as about two and a half.

## Qwen 27B or Qwen 35B on a 10GB card?
- A viewer's comment on one of our own videos, paraphrased.
- Qwen 3.8 27B, 4 bit, 15.43GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF

## Popular models that don't fit in 10GB
- Muse Glimmer 1.5, 4 bit, 14.6GB: https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF
- Nvidia Cascade 3: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B . 15.87GB: https://huggingface.co/Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF . Pruned, 12.19GB: https://huggingface.co/anik-jha/Nemotron-Labs-Cascade-3-30B-A3B-16GB-GGUF
- Mistral 5 Nano, smallest Unsloth file about 25GB: https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF . Index 33 against Glimmer's 31: https://artificialanalysis.ai/leaderboards/models
- Strata's support for Nano and its 12GB minimum for DeepSeek's Flash model: https://github.com/Niko1221/Strata

## Intel Arc B570: same 10GB, different rules
- Qwen 3.5 9B Q5_K_M, 25 to 35 tok/s, Windows, Vulkan: https://github.com/agentscope-ai/QwenPaw/issues/2487
- Strata's Intel guide lists the B570: https://github.com/Niko1221/Strata/blob/HEAD/docs/INTEL_ARC.md
- Bonsai Q2_0 and Intel support: https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF

## 8GB vs 10GB vs 12GB for local AI
- The Bonsai runs on the 8GB laptop and the RTX 3080, the Windows figure, IQ3_XXS and the 43 tok/s: all as above.

## Is it worth upgrading from an RTX 3080 10GB?
- Used asking prices, 23 December 2026: RTX 3080 10GB $575, RTX 3060 12GB $390, RTX 5060 Ti 16GB $829; bandwidth 760, 360 and 448 GB/s: https://rigprice.com/gpu/rtx-3080-10gb/ · https://rigprice.com/gpu/rtx-3060-12gb/ · https://rigprice.com/gpu/rtx-5060-ti-16gb/
- Our sums: 575 / 10 = $57.50 a GB, 390 / 12 = $32.50, $25 apart; 829 - 575 = $254.
- RTX 5060 Ti 16GB, Glimmer IQ3_S with the helper, 58 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.38

## Pictures
- Every photograph's author, license and site is on screen with it.

## Rechecked before the render, 2026-12-24

- Strata 0.2.41 is still the newest release: https://github.com/Niko1221/Strata/releases/tag/v0.2.41
- Bonsai's PTQ1_0 file still needs PrismML's llama.cpp on an Nvidia card: the CUDA support request is open: https://github.com/ggml-org/llama.cpp/pull/29676
- ISTA DASLab's Muse Glimmer 1.5 and Qwen 4 35B file pages are unchanged since they were read.
{% endraw %}
