---
layout: default
title: "A 120B Model On An 8GB GPU"
permalink: /120b-model-on-8gb-gpu/
date: 2026-11-29
---

# A 120B Model On An 8GB GPU

{% raw %}
Every figure the video puts on screen, and where it comes from. Prices were read live on Newegg US on
29 November 2026 (Cyber Monday deals live), new items only, cheapest first; the full table with each
listing's exact configuration is in PRICES.md. Nothing in this video was run on our own hardware: every
speed is someone else's measurement, named on screen. Figures marked "our maths" or "our estimate" are
ours and are labelled so in the video.

## Sources

- **gpt-oss-120b on an 8GB RTX PRO 2000**: about 2 tok/s cold, 12 to 14 tok/s once the expert cache is
  warm, 0.5 to 1 tok/s without the cache; a Python prototype whose author asked llama.cpp to add the idea.
  https://github.com/ggml-org/llama.cpp/issues/20757
- **llama.cpp's own guide for gpt-oss**: 8GB is about the minimum for gpt-oss-120b with most of it in
  system RAM; `--n-cpu-moe` moves the experts of some layers back to RAM, and the right number takes
  some experimenting. https://github.com/ggml-org/llama.cpp/discussions/15396
- **MOE L2**: DeepSeek V4 Flash (157B) fits in about 9GB of VRAM; its speed column reads N/A because of
  an upstream llama.cpp bug, so it is not counted. https://github.com/yalun753/moe-l2
- **BigMoeOnEdge**: gpt-oss-120b (117B, 58GB file) on a 12GB Android phone with 11.3GB usable, 2.19 tok/s
  at its fastest setting (2.191); Qwen3.8 Flash Next 125B (6B active) on an 8GB desktop card with 31GB
  RAM at 16 tok/s, against 49 tok/s in Strata on the same machine and file.
  https://github.com/Helldez/BigMoeOnEdge ·
  https://github.com/Helldez/BigMoeOnEdge/blob/master/docs/benchmarks-gpt-oss.md
- **DeepSeek V4.1 Flash 552B (16B active)** runs, all from llamaperf community reports:
  - GMKtec K12 (Radeon 780M, 80GB DDR5), 1 bit file streamed from SSD, Strata with its draft model and
    speed switch: 11.0 tok/s; both off: 6.5. https://llamaperf.com/report/91612930-e7ec-44e2-a90c-7c560ab94ec2
  - RTX 5060 8GB with a 16GB RAM cache: 2.4 tok/s. https://llamaperf.com/report/d47df887-a981-4584-8f51-7460ac987ac0
  - RTX 5070 12GB with 64GB DDR4 in Strata: short chat decode 10.0 tok/s.
    https://llamaperf.com/report/35797508-7f8a-4b89-903a-c96f900d3a37
  - Radeon RX 9060 XT 16GB, six core Ryzen 5 doing the expert maths: 6.23 tok/s.
    https://llamaperf.com/report/eaa7bb63-e322-47be-aad9-27c58c7f602a
  - Used RTX 3060 12GB with 64GB DDR4: 7.4 tok/s on a custom unreleased engine with a draft head; plain
    decoding 2.14 tok/s. https://llamaperf.com/report/6703fbd4-b5f6-4ad1-9a63-d673239359d2
- **RTX 3050 6GB**: largest published run is a 35B model. https://llamaperf.com/gpu/rtx-3050-6gb
- **RTX 5060 Ti 16GB in Strata**: Qwen3.8 Flash Next at 60.5 tok/s decode on short chat, experts
  streaming from 64GB of DDR3 on a 2014 Xeon. https://llamaperf.com/gpu/rtx-5060-ti-16gb
- **Kimi K2.5 (1T, 32B active) on one RTX 3060** with 768GB of Intel Optane in the RAM slots, roughly
  four tokens per second (Reddit user APFrisco); no build price given.
  https://cryptobriefing.com/kimi-k2-5-rtx-3060-optane-memory-local-inference/
- **SSD-LLaMA**: Kimi K2.7 Code (1T) with 32GB of RAM, the rest streamed from NVMe, 1.03 tok/s on an
  RTX 5090. https://arxiv.org/abs/2609.18110
- **128GB DDR5-6400 kit listed at $3,399 in August 2026**, ten times its record low.
  https://hwbusters.com/news/ddr5-memory-prices-are-up-500-in-a-year-and-a-128gb-kit-now-lists-at-3399/
- **Strata**, the free engine. https://github.com/Niko1221/Strata

## Prices (Newegg US, 29 Nov 2026, full table in PRICES.md)

- GMKtec K12 32GB $869.99 · 96GB DDR5 SO-DIMM kit $1,619 · RTX 5060 PC with 32GB $1,149
- 128GB DDR5 kit $2,399.99 · RTX 5060 8GB $439.99 · 32GB DDR5 kit $439.99 · 64GB DDR5 kit $989.99
- 64GB DDR4 kit $370 · RTX 5070 12GB $899.99 · RTX 5070 PC with 32GB DDR4 $1,679.99

## Our arithmetic

- 16B of 552B active = 2.9%; 32B of 1T = 3.2%; 58GB file / 11.3GB usable = about 5x.
- $1,149 / 49 tok/s = about $23 per tok/s.
- $3,399 / $2,399.99 against the $329 record low: 10x then, more than 7x now.
- 64GB DDR5 $989.99 against an RTX 5060 at $439.99: more than 2x.
- RTX 5070 $899.99 + 64GB DDR4 $370 = $1,269.99, $127 per tok/s at 10 tok/s.
- RTX 5070 PC $1,679.99 + $370 = $2,049.99, $205 per tok/s.
- Our estimate (labelled): a 4GB card runs the same giants at about the same speed as the integrated chip.
{% endraw %}
