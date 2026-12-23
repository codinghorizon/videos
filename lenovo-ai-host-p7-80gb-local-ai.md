---
layout: default
title: "China's 80GB AI Mini PC Is Coming For Your Local AI"
permalink: /lenovo-ai-host-p7-80gb-local-ai/
date: 2026-12-23
---

# China's 80GB AI Mini PC Is Coming For Your Local AI

{% raw %}
Every source, opened 23 Dec 2026, by chapter. Prices are in PRICES.md. Nobody here tested any machine: each speed belongs to the source named beside it.

## 80GB for $2,684, and no Nvidia chip

- Taken down, no price, 80GB = 32GB + 48GB, technical preview: https://item.lenovo.com.cn/product/1058928.html
- Sales had stopped by 17 Dec 01:53; reason not given: https://www.gdm.or.jp/pressrelease/2026/1217/665385
- $2,684; host computer needed; availability uncertain: https://www.notebookcheck.net/Ultra-compact-Lenovo-mini-PC-launches-with-80-GB-system-RAM-and-powerful-dNPU.1480034.0.html

## What the Lenovo AI Host P7 gets right

- 300 g, 30 W, 1TB, chips: https://item.lenovo.com.cn/product/1058928.html

## Is the Lenovo P7 really 80GB?

- Hot and cold diagram: https://item.lenovo.com.cn/product/1058928.html

## What fits in 48GB, and what needs all 80GB?

- Qwen3.8 27B sizes: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- Qwen3.6 35B sizes: https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF
- Qwen3.5 122B sizes: https://huggingface.co/unsloth/Qwen3.5-122B-A10B-GGUF
- Flash Next sizes: https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF
- Flash Next 3 bit, main part and lookup table: https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF
- Flash Next listed for the P7: https://news.mydrivers.com/1/1160/1160231.htm

## The chip maker uses two chips for the 122B model

- One M50 up to 120B, claimed: https://houmoai.com/60/ProductType.html
- ndevice 1 (35B), 2 (122B, w4a8): https://github.com/houmo-ai/postmo-modelzoo/tree/release_xh2_v1.5.0/models/llm/qwen3.5
- Laguna 118B needs 2 x 48GB or 4 x 24GB: https://github.com/houmo-ai/postmo-modelzoo/blob/release_xh2_v1.5.0/models/llm/laguna-s-2.1/README.MD

## How fast is the Lenovo P7 for local AI?

- 20 to 65 tok/s, lab data: https://item.lenovo.com.cn/product/1058928.html
- 50 tok/s with accelerators (CIX): https://www.cixtech.com/list_6/233.html
- 21.34 and 19.11 tok/s logs: https://github.com/houmo-ai/postmo-modelzoo/tree/release_xh2_v1.5.0/models/llm/qwen3.5
- Other ranges in the press: https://post.smzdm.com/p/ak8ov8l9/

## The P7's memory bandwidth is 153.6GB/s

- M50: 160 TOPS, 153.6 GB/s max: https://houmoai.com/60/ProductType.html

## Which software and models does the Lenovo P7 support?

- Model menu, Token Hub, auto mode: https://item.lenovo.com.cn/product/1058928.html
- Houmo's llama.cpp: https://github.com/houmo-ai/llama.cpp
- Strata hardware list: https://github.com/Niko1221/Strata/releases/tag/v0.2.36

## Lenovo already took the P7 off sale

- 11 reviews, no 14 day return, OTA for wireless: https://item.lenovo.com.cn/product/1058928.html
- 19,999 yuan regular price: https://post.smzdm.com/p/ak8ov8l9/

## Mac mini M5 Pro 64GB: $15 more, and it's one pool

- $2,699: https://www.apple.com/shop/buy-mac/mac-mini/m5-pro-chip-15-core-cpu-16-core-gpu-64gb-memory-512gb-storage
- 32.1 tok/s Flash Next, 1.6K context, one owner: https://llamaperf.com/gpu/m5-pro-64gb

## 128GB AMD mini PC: the one for the biggest models

- $3,199, US preorder ships est. January 5: https://www.bosgame.com/products/bosgame-m5-ai-mini-desktop-ryzen-ai-max-395
- $3,499.99: https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc
- 53.1 and 31.70 tok/s NemoChonk Nano 95B: https://github.com/Niko1221/Strata/releases/tag/v0.2.36

## Used RTX 3090 PC: the fastest for $2,499

- $1,899 asking, 350 W, 936 GB/s, 2020: https://rigprice.com/gpu/rtx-3090/
- $599.95 HP Z4 G4 64GB: https://www.ebay.com/sch/171957/i.html?_nkw=hp+z4+g4+workstation+64gb+ssd&LH_BIN=1
- 119.7 tok/s NemoChonk Nano 95B, Linux: https://github.com/Niko1221/Strata/releases/tag/v0.2.36

## Who should buy the Lenovo P7, wait or skip it

- Every figure repeats one above: PRICES.md

Not found: any independent P7 benchmark with a model name, settings and prompt, in English or Chinese; the P7 memory bandwidth on Lenovo's own page; a reason for the delisting.

## Recheck before the render, 2026-12-23 (evening)
- Lenovo's Chinese store page still says 商品已下架 (item taken down). No change to the words.
- Prices: every spoken price was read today, see PRICES.md. Bosgame's page answered this recheck with a
  bot check, so its $3,199 and January 5 shipping date rest on the reading taken earlier the same day.
{% endraw %}
