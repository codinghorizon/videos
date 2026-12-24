---
layout: default
title: "Your 6GB GPU Can Run Qwen 4 35B"
permalink: /qwen-4-35b-6gb-gpu-local-ai/
date: 2026-12-24
---

# Your 6GB GPU Can Run Qwen 4 35B

{% raw %}
Every page read 24 December 2026. Nothing here was run by us: every speed belongs to the owner, project or
page named beside it. "Our sum" marks a figure worked out from sourced ones.

## A 6GB card running a 35B model
- GTX 1660 Ti 6GB, Strata, UD-IQ4_XS: average 58.3 tok/s: https://youtu.be/O0GKHdyq9Ho
- Reading at five to ten tokens a second is our rounding of ordinary reading speed.

## Why a 35B model runs on a 6GB card
- 35B parameters in total, 3B activated; 256 experts per layer, 8 routed for each token (plus one shared part that is always on), 40 layers: https://huggingface.co/Qwen/Qwen4-35B-A3B
- UD-IQ4_XS: 20.52GB of model plus an 11.52GB lookup table (Unsloth calls it the engram), 32.04GB in all: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Our sum: about 2.7GB of that file is the part every token uses; the experts are the other 17.8GB.
- The lookup table is read from the SSD as needed: https://unsloth.ai/docs/models/qwen4

## The 70 tokens a second claim, explained
- Red Stapler: GTX 1660 Ti 6GB in an external dock, Linux, Strata, UD-IQ4_XS, 128K context, average 58.3 tok/s, peak almost 70, 24 to 25GB used of 30GB of RAM, video memory reserve set to 0, three switches changed: https://youtu.be/O0GKHdyq9Ho

## RTX 2060 6GB: 21 or 47 tokens a second
- One owner, Q4_K_M, 21 tok/s: https://youtu.be/cSuALWny4Go
- Another owner, 17 to about 40 tok/s on code over eight days (settings, a newer build, Linux, a draft file): https://youtu.be/i4lRy0u8P7A
- 16 public runs, middle result 47.6 tok/s; 14 of them from one PC, 15 in PolyStrata, IQ3_XXS file from ISTA (our sum from the runs listed): https://llm-bench.io/hardware/rtx-2060

## GTX 1660: the card nobody expected
- GTX 1660 Super, Windows, rustingstrata, UD-IQ4_XS: 6,273 tokens in 117.85 seconds, 53.2 tok/s: https://youtu.be/sI4XmBIa6_I
- GTX 1650 4GB, llama.cpp, Q4_K_M: 17.42 tok/s: https://insiderllm.com/guides/qwen-4-35b-4gb-gpu-cpu-only/
- GTX 1660 has GDDR5 memory; the Super and the Ti have GDDR6: https://en.wikipedia.org/wiki/GeForce_GTX_16_series

## RTX 3050 6GB: fine to own, wrong to buy
- 70W and no supplementary power connector on the 6GB card (some makers' versions add one): https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3050/
- Qwen 3.6 35B, Q4_K_M, 24GB of RAM: 30 tok/s, 22 at the full 64K context: https://llamaperf.com/gpu/rtx-3050-6gb
- $249.99 new: https://www.newegg.com/p/pl?d=geforce+rtx+3050+6gb&N=100007709%204814&Order=1
- $390 used RTX 3060 12GB, asking price: https://rigprice.com/gpu/rtx-3060-12gb/
- Our sum: 249.99 / 6 = 41.67 a gigabyte, 390 / 12 = 32.50, a gap of about 9.

## 6GB laptops might be the best surprise
- RTX 4050 laptop 6GB, 32GB of RAM, Basalt, a modified 3 bit file, 100,000 tokens of context: 36.5 tok/s: https://llamaperf.com/gpu/rtx-4050-laptop
- RTX A1000 laptop 6GB, 64GB of RAM, Strata: 33.64 tok/s at 8K, 31.07 at 128K, 151 seconds to read 128K: https://github.com/TowakaSyobo/qwen4-35b-on-6gb-vram-30toks
- The viewer's words, "speeds I'd consider fair", are from a comment under our own video on running AI on your own hardware.

## 32GB of RAM is the comfortable setup
- Accuracy: full model 95.3%, UD-IQ4_XS 95.2%: https://unsloth.ai/docs/models/qwen4
- 3 bit file from ISTA: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- GTX 1660 Ti with the 3 bit file: 49.7 tok/s; the 16 series has no tensor cores: https://youtu.be/O0GKHdyq9Ho

## Can you run Qwen 4 35B with 16GB of RAM?
- UD-IQ2_XXS is 11.88GB without the table; accuracy 93.6%; drift from the original (mean KLD) 0.1935 against 0.0569 for the 3 bit UD-Q3_K_XL, 3.4 times; smaller files "sometimes loop", with two settings to stop it: https://unsloth.ai/docs/models/qwen4
- RTX 5060 laptop 8GB, 16GB of RAM, UD-IQ2_XXS: 37.23 tok/s with the experts in RAM, 13.01 the usual way, 3.73GB of video memory at most, 11.74GiB of RAM: https://github.com/ggml-org/llama.cpp/discussions/33665
- RTX 2060, RAM capped, cold start, 4 bit: 10.9 tok/s with no cap, 9.8 at 12GB, 5.5 at 8GB: https://youtu.be/cSuALWny4Go

## The exact llama.cpp settings for 6GB
- Every flag, on the current page: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- The owner of the A1000 laptop leaves MTP off, because it does not fit: https://github.com/TowakaSyobo/qwen4-35b-on-6gb-vram-30toks

## Strata is worth it if you have an RTX card
- Free, open source, one-click install: https://github.com/Niko1221/Strata
- "Every pack starts on a graphics card with 6 GB of memory": https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- Supported cards start at the RTX 20 series; older ones are experimental: https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md

## How much context is realistic on 6GB
- Our sum from the model's settings: about 10.7KiB a token at 8 bits, so 32K is 0.36GB and 128K about 1.46GB: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Our sum for 128K: 2.7 + 1.46 + a 1.0GB cache + about 1GB for Windows is over 6GB.

## Reading is where 6GB really gets slow
- GTX 1660 Ti reads about 120 tok/s: https://youtu.be/O0GKHdyq9Ho . Our sums: 20,000 / 120 = 2 minutes 47 seconds; 128,000 / 120 = 17.8 minutes.
- RTX 2060 with the 4 bit file reads about 105 tok/s: https://youtu.be/cSuALWny4Go
- RTX 2060 in PolyStrata reads at 307 to 382 tok/s, so 20,000 tokens take 52 to 65 seconds: https://llm-bench.io/hardware/rtx-2060
- RTX A1000 laptop, 128K in 151 seconds: https://github.com/TowakaSyobo/qwen4-35b-on-6gb-vram-30toks

## Coding agents are the wrong job for this card
- The same creator moved to a faster card after three to four hours, over reading speed: https://youtu.be/O0GKHdyq9Ho
- Our sum: 3,000 / 21 = 2 minutes 23 seconds.

## What to run if your PC can't manage it
- Qwen 3.5 9B, UD-IQ3_XXS, 4.02GB: https://huggingface.co/unsloth/Qwen3.5-9B-GGUF
- Qwen 3.5 4B, Q4_K_M, 2.74GB: https://huggingface.co/unsloth/Qwen3.5-4B-GGUF
- Pack of Pups, its own llama.cpp build, full speed on an RTX 2060 with 8GB of RAM: https://huggingface.co/LoyalAI/Pack-of-Pups

## What I'd do with your 6GB card
- $183.99, 32GB DDR4 kit: https://www.newegg.com/p/N82E16820991076
- $474.99, 32GB DDR5 kit: https://www.newegg.com/p/pl?d=32gb+ddr5+5600+2+x+16gb+desktop+memory&Order=1

## Photos
- RTX 2060 and RTX 3050: ITEagle Europe, Sebastiaan Broekhoven, CC BY-SA 4.0, Wikimedia Commons
- RTX 3060: Geekerwan, CC BY 3.0, Wikimedia Commons
- GTX 1660: Solomon203 and Pittigrilli, CC BY-SA 4.0, Wikimedia Commons
- GTX 1660 Ti: ASUS product image
- DDR4 memory: Bretwa, CC BY-SA 4.0, Wikimedia Commons
- Laptop: Kurtkaiser, CC0, Wikimedia Commons

## Rechecked before the render

24 December 2026, before the render:
- llama.cpp server page: every flag in the command is still listed (`--cpu-moe`, `--moe-cache-mib`, `-ctk`, `-ctv`, `-c`, `-ngl`).
- Hugging Face file list: UD-IQ4_XS is 20.52GB plus 11.52GB, UD-IQ2_XXS is 11.88GB plus 11.52GB. Unchanged.
- llm-bench.io, RTX 2060: 16 runs, middle result 47.6. Unchanged.
- rigprice.com, used RTX 3060 12GB: $390. Unchanged.
- Newegg refused the automated recheck, so $183.99, $249.99 and $474.99 stand as read earlier the same day.
{% endraw %}
