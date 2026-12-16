---
layout: default
title: "Qwen 4 Air Is Coming (Don't Buy a GPU Yet)"
permalink: /qwen-4-air-buy-or-wait/
date: 2026-12-16
---

# Qwen 4 Air Is Coming (Don't Buy a GPU Yet)

{% raw %}
Qwen 4 Air has not been announced. Every size for it in this video is a guess, and the video says so.
We did not run any of these models ourselves. Speeds come from the owners and pages linked here.

## The leak: Qwen 4 Air in a GitHub test document
- The open computer use update of December 9, 2026 (version 0.30.0). Its test table lists qwen4-air at 80.47 on 57 of 100 tasks and GPT 6.1 Sol at 84.74 on 100 of 100: https://github.com/QwenLM/open-computer-use/pull/9
- A write up that reads Air as smaller than the 35B (the small guess): https://pasqualepillitteri.it/en/news/41236/qwen4-air-pull-request-open-computer-use

## What Qwen has confirmed
- Qwen's Hugging Face page, newest first. No Air model on December 16: https://huggingface.co/Qwen/models?sort=created
- Qwen 4 35B: 35 billion parameters, 3 billion active, Apache 2.0, and the line saying the open model series is now on its way: https://huggingface.co/Qwen/Qwen4-35B-A3B

## How big is Air? Both guesses
- GLM 4.5 Air, 106 billion parameters (GLM 4.5 has 355 billion): https://huggingface.co/zai-org/GLM-4.5-Air
- Ling 3.2 Air, 124 billion parameters: https://huggingface.co/inclusionAI/Ling-3.2-air
- The big guess is our own math: 124 billion at 4 bits is 124 / 2 = 62 GB before any extras.

## Memory math
- 12 GB card + 64 GB RAM = 76 GB. 32 GB card + 64 GB RAM = 96 GB.
- Flash Next (125 billion parameters) at 2 bits on an RTX 5070 12GB with 64 GB of RAM, 94 tokens a second. The 4 bit file asks for about 72 GB of RAM: https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md
- Strata, the free engine: https://github.com/Niko1221/Strata

## Prices
- RTX 5090 32GB, new at Newegg, $6,999.99: https://www.newegg.com/p/N82E16814932761
- RTX 5090 list price, $1,999: https://rigprice.com/gpu/rtx-5090/
- Used RTX 5090, eBay sold median over 30 days, $6,486: https://www.pcprice.watch/search/RTX5090/US/GPU
- Used RTX 3090, eBay sold median over 30 days, $1,672: https://www.pcprice.watch/search/RTX3090/US/GPU
- RTX 3060 12GB, new at Newegg, $399.99: https://www.newegg.com/p/N82E16814932658
- 32 GB DDR4 kit at Newegg, $183.99: https://www.newegg.com/p/N82E16820991076

## Will prices go up?
- TrendForce's 3 to 8% memory forecast, and Hardware Unboxed's estimate of 2 to 2.5 times launch price at the forecast peak: https://www.notebookcheck.net/Memory-crunch-could-double-GPU-prices-while-AMD-and-Nvidia-show-no-sign-to-ease-the-pain.1470965.0.html

## Qwen 4 35B, the one to run now
- Memory needed at 4 bits, 21 to 25 GB across the card and the RAM: https://unsloth.ai/docs/models/qwen4
- RTX 3070 8GB with 64 GB of RAM, a community 3 bit version: 64 tokens a second on llama.cpp, 113 on Strata: https://lowvramlab.com/notes/qwen4-35b-a3b-8gb-vram-guide
- RTX 3070 Ti 8GB with 32 GB of RAM, a 4 bit file: 30 tokens a second on llama.cpp, 51.22 on Strata: https://dev.to/8gblab/qwen4-35b-a3b-hits-5122-toks-on-8gb-vram-the-official-strata-release-beat-the-pr-trial-49ed
- Used RTX 3090 class card, 4 bit file on Strata, 143.7 tokens a second in a short chat: https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-12-04-community-rtx-3090-qwen4-35b-a3b/README.md
{% endraw %}
