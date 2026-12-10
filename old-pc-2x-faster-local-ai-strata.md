---
layout: default
title: "Your Old PC Just Got 2x Faster at Local AI (Strata)"
permalink: /old-pc-2x-faster-local-ai-strata/
date: 2026-12-10
---

# Your Old PC Just Got 2x Faster at Local AI (Strata)

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-10. We did not run Strata,
llama.cpp or any of these PCs ourselves: every speed, score and power figure is somebody else's
published measurement, and "our maths" marks arithmetic we did on published figures. Every price is
in PRICES.md with its listing and formula.

"Bailo" below is Gian Luca Bailo, Towards AI, 5 December 2026:
https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## An old PC just got 2x faster at local AI

- RTX 4070 in a 2014 Xeon X99 PC: 103.8 tok/s on Strata, 46.5 on llama.cpp, same card, same Q4_K_M file; the llama.cpp numbers are "of the day before": Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## The 2014 Xeon PC that runs Qwen 4 at 104 tok/s

- "€179 for the board with the CPU, €100 for 128 GB of used server RAM"; DDR3; the 13 GB n-gram lookup table stays in memory: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- Model file 36.0 GB, three times a 12 GB card (our maths).
- Used RTX 4070, median of completed eBay sales $654: https://www.pcprice.watch/gpu-buying-guide/rtx-4070-price-used-and-specs

## llama.cpp vs Strata on the same RTX 4070

- 46.5 against 103.8 tok/s; 98.3 with drafting off: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- 500 words is about 667 tokens: 14.3 s at 46.5 and 6.4 s at 103.8 (our maths).
- "Ollama runs GGUF models on llama.cpp": https://atomic.chat/blog/guides/strata-llm-inference-engine

## Why Strata is 2x faster: the expert cache

- 256 experts per layer, 8 used plus a shared one; 40 layers, -ncmoe 24 on one card; expert cache 7.3 GB, 90.9% found; 306 W of combined CPU, DRAM and GPU power against 210 W; 2.9 against 4.5 joules per token (36% less, our maths): Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## A faster GPU gives you 5.7 tok/s, Strata gives you 36.5

- RTX 3060 12GB in the same PC: 40.8 on llama.cpp, 77.3 on Strata: Bailo's table, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- Another RTX 3060 owner, same UD-IQ4_XS file at 128K: 92 tok/s on Strata, 59 on stock llama.cpp (report of 7 December 2026): https://llamaperf.com/gpu/rtx-3060-12gb
- Used RTX 3060, median of completed eBay sales $347: https://www.pcprice.watch/gpu-buying-guide/rtx-3060-price-used-and-specs
- 46.5 - 40.8 = 5.7; 77.3 - 40.8 = 36.5; 36.5 / 5.7 = 6.4; 103.8 - 77.3 = 26.5; $654 - $347 = $307 (our maths).

## One RTX 4070 beat two cards on Strata

- At 64K with drafting off, 98.3 on the RTX 4070 alone against 86.5 on both cards; each token goes through both cards in turn; RTX 3060 360 GB/s, RTX 4070 504 GB/s: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## Strata is only 11% faster when the model already fits

- Both cards, every expert in VRAM: llama.cpp 78.2, Strata 86.5 with drafting off (11%, our maths) and 88.7 with it; llama.cpp with the MTP head 91.9 at 20K of context; Strata ran without the MTP head: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## Strata keeps 40 to 52GB of system RAM busy

- "it keeps 40–52 GB of RAM busy"; "on a 32 GB desktop it would be" a problem: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- RTX 3060 owners: about 100 tok/s with 32GB of 4 channel DDR4-2666 (Strata, Q4); 119 average with 32GB DDR5-6000 (Strata, UD-Q4_K_XL); 30 with 16GB (IQ4_XS); PolyStrata with 16GB DDR4, UD-IQ4_XS "thrashed swap at 8–12.7", IQ3_XXS 65 to 70: https://llamaperf.com/gpu/rtx-3060-12gb
- Cheapest 64GB DDR4 kit tracked, $367.63, week of 30 November 2026: https://theramageddon.com/64gb-ddr4-ram-prices/
- The viewer's comment sits under our own video: https://www.youtube.com/watch?v=3fKTcu69ZvE

## Strata needs a CPU with AVX2

- "on a PC whose CPU has no AVX2 the engine stops at start"; "Sandy / Ivy Bridge: AVX, no AVX2"; a working build on two 2010 Xeon X5670: https://github.com/Niko1221/Strata/pull/8506
- Haswell is the 4th generation Core and the v3 suffixed Xeon, with AVX2: https://en.wikipedia.org/wiki/Haswell_(microarchitecture)
- Ivy Bridge is the v2 Xeon: https://en.wikipedia.org/wiki/Ivy_Bridge_(microarchitecture)

## Strata reads long prompts up to 5.9x faster

- RTX 4070, 17.7K token prompt: 503 tok/s on llama.cpp, 2,984 on Strata; on both cards llama.cpp reads it 10% faster; 248,000 tokens on both cards: 93 s then 75 tok/s, against 4 min 49 s then 21 tok/s; "I did not run the long-context tests on the RTX 4070 alone": Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- 17,000 tokens: 33.8 s and 5.7 s (our maths).

## Does Strata make Qwen 4 worse?

- Twelve Python exercises, 216 answers per engine, 86% against 87%, three answers apart; 24 of each engine's failures come from the same two exercises; starts in 24 to 33 s instead of 6: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d

## llama.cpp has its own expert cache now

- --moe-cache-mib, "(default: 0, disabled)": https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- RTX 4090, experts of 20 of 40 layers on the CPU: 33.5 to 143 tok/s, best case, 12.7 to 18.9 GB of VRAM; start at 2048 MiB: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/
- At 512K of context on an RTX 5090 the cache often slowed generation: https://mykolaaleksandrov.dev/posts/2026/12/running-qwen4-35b-a3b-locally/

## Which models and graphics cards run on Strata

- Models, GeForce RTX 20 to 50, Radeon RX 7000 and 9000, Apple silicon: https://github.com/Niko1221/Strata
- GTX 10 series, experimental: https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md
- Dense models do not run; the Mac comparison on Qwen3.8-Flash-Next: https://atomic.chat/blog/guides/strata-llm-inference-engine
- 2 bit Qwen 4 on an 8 core Xeon, 16GB, no card: 4.6 to 5.5 tok/s in the direct tests: https://hackernoon.com/i-ran-qwen4-on-a-cpu-with-16gb-ram-and-put-it-up-against-gemini-flash

## How to switch from llama.cpp to Strata

- "On first start the app downloads the engine for your graphics card"; Compact 11.49 GB for a 12 GiB card; Unsloth UD-Q4_K_XL, UD-IQ4_XS, UD-IQ3_XXS: https://github.com/Niko1221/Strata
- Compact "gives up some quality to fit fully on a 12 GB card": https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- 32 tasks on one RTX 3060: 29 right with Strata and Unsloth UD-IQ4_XS, 25 with Compact: https://llamaperf.com/gpu/rtx-3060-12gb

## Which old PCs get 2x faster local AI

- RTX 3060 with Strata 77.3 tok/s against RTX 4070 with llama.cpp 46.5: Bailo, https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
{% endraw %}
