---
layout: default
title: "Don't Buy a Mac Studio for Local AI (Do This)"
permalink: /dont-buy-mac-studio-128gb-local-ai/
date: 2026-12-14
---

# Don't Buy a Mac Studio for Local AI (Do This)

{% raw %}
## Kimi K3.1 Pro (intro, chapter Kimi, rent chapter)
- Files 1,561,355,732,732 bytes (usedStorage), params 2,780,110,363,392: https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro
- Created 2026-11-02 ("start of November"): https://huggingface.co/moonshotai/Kimi-K3.1-Pro
- Smallest GGUF KLX-IQ1_S 592,677,343,328 bytes, "about 1.7 bits per weight": https://huggingface.co/KarLexAI/Kimi-K3.1-Pro-GGUF
- Artificial Analysis index 47, output speed 29 tok/s, $2 in / $10 out per 1M tokens: https://artificialanalysis.ai/models/kimi-k3-1-pro

## MiniMax M4
- 2.74T total, 66B active, 1M context; MSA2 + MFlashKV offload the KV cache to SSDs ("To mitigate HBM capacity constraints across diverse hardware"); headline result on Ascend 950DT; "We will release the weights soon": https://github.com/MiniMax-AI/MiniMax-M4
- API $0.80 in / $3.10 out per 1M: https://platform.minimax.io/docs/guides/pricing
- Artificial Analysis MiniMax-M4 Max 47: https://artificialanalysis.ai/models/minimax-m4

## SSD streaming
- Amazon Ergo GGUF 368,112,467,968 bytes; decode 1.66 tok/s on M5 Max 128GB, streamed from SSD: https://github.com/antirez/ds4/tree/ergo

## What 128GB runs
- Qwen3.8 Flash Next: AA index 28 https://artificialanalysis.ai/models/qwen3-8-flash-next ; HF https://huggingface.co/Qwen/Qwen3.8-Flash-Next
- Flash Next size: HF API safetensors total 179,999,981,459 params (~180B); at 4.7 bpw that is 180e9 x 4.7 / 8 = 105.75 GB (derived; the bar in chapter F uses it, under the 128 GB line)
- Flash Next on M5 Max 128GB, mlx-serve 4.7 bpw, context grew to 100k-190k, ~68 tok/s average: https://llamaperf.com/report/c6dad20a-fe7c-4d10-b54d-37bbfa18699a
- Qwen4 35B A3B AA index 25: https://artificialanalysis.ai/models/qwen4-35b-a3b
- Qwen4 35B on M5 Max 128GB, oMLX oQ8e with MTP, 8K prompt, 149.4 tok/s: https://llamaperf.com/report/ccd3bec6-7eec-4a73-a06e-d3ea21d4aa5c

## Bandwidth
- M5 Max 40c 614GB/s, 32c 460GB/s, M5 Ultra 1.2TB/s, M5 Max 128GB only on the 40c chip: https://www.apple.com/mac-studio/specs/
- Mac mini M6 16GB 153GB/s, 24/32GB 170GB/s, M5 Pro 307GB/s: https://www.apple.com/mac-mini/specs/

## RTX 3060
- Used RTX 3060 12GB going rate $380 (median ask): https://rigprice.com/gpu/rtx-3060-12gb/
- Qwen4 35B, Strata UD-IQ4_XS with MTP, 128K context, 92 tok/s; stock llama.cpp 59 tok/s on the same card: https://llamaperf.com/report/a42c6373-d049-40b2-93bf-5b7dd3dd43eb
- About 90 tok/s with 32GB DDR4: https://llamaperf.com/report/c4697ea0-78fb-483d-8927-4f5e4907d9fe
- Flash Next Q2_0 (Magnitude engine), 32GB RAM, PCIe 3.0 SSD, 29 tok/s: https://llamaperf.com/report/44831b2e-5071-4ee4-8fa8-f14f0798ab6d
- Strata (MIT, free, Apple Silicon M1+ supported): https://github.com/Niko1221/Strata

## Macs and prices (Apple US store)
- Mac Studio M5 Max 18c/40c 128GB/512GB $5,099: https://www.apple.com/shop/buy-mac/mac-studio/m5-max-chip-18-core-cpu-40-core-gpu-128gb-memory-512gb-storage
- Mac Studio from $2,499 (M5 Max 18c/32c, 36GB, 512GB); M5 Ultra from $5,499 (30c/64c, 96GB, 1TB): https://www.apple.com/shop/buy-mac/mac-studio
- Mac Studio M5 Ultra 36c/80c 512GB/1TB $22,299: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-1tb-storage
- Mac mini from $899 (M6, 16GB, 256GB): https://www.apple.com/shop/buy-mac/mac-mini
- Mac mini M6 32GB/1TB $1,799: https://www.apple.com/shop/buy-mac/mac-mini/m6-chip-12-core-cpu-12-core-gpu-32gb-memory-1tb-storage
- Mac mini M5 Pro 18c/20c 64GB/1TB $3,199: https://www.apple.com/shop/buy-mac/mac-mini/m5-pro-chip-18-core-cpu-20-core-gpu-64gb-memory-1tb-storage
- MacBook Pro M6 32GB Qwen4 UD-Q4_K_M with DFlash2, 63 tok/s: https://llamaperf.com/report/3770424a-f267-473f-a1b6-5570fba42812
- M5 Pro 64GB Qwen4 MLX 4-bit + DFlash2, 161 tok/s: https://llamaperf.com/report/7f051216-b7ec-402a-913a-e41064b3d7af

## Viewer comment
- FScdAsv6XjI: "kimi k3 even at 4bit quantized is 1.5 terabytes"

## Our math
- 1,561 / 137.4 GB (128 GiB) = 11.36 ("more than eleven times"); 12 x 137.4 = 1,649 GB holds the files: 12 x $5,099 = $61,188.
- MiniMax at 4 bits: 2.74T x 0.5 byte = 1,370 GB. Ergo file / Kimi = 368 / 1,561 = 0.236.
- One page (~667 tokens) at 1.66 tok/s = 402 s, about 6.7 minutes.
- 47 / 28 = 1.68; 47 - 28 = 19 points.
- $/tok/s: Mac 5,099 / 149.4 = $34.13; 3060 380 / 92 = $4.13 (8.26x); mini M6 1,799 / 63 = $28.56; M5 Pro 3,199 / 161 = $19.87.
- Kimi: $5,099 / $10 per M = 509.9M output tokens; 29 x 3,600 = 104,400 tokens an hour = $1.04; 509.9M / 104,400 = 4,884 h = 203.5 days.
- Qwen4 35B at 4 bits: 35e9 x 0.5 byte = 17.5 GB minimum (> 16GB mini).
- 460 / 614 = 0.75; $5,099 - $2,499 = $2,600 for 92 GB = $28.26/GB. Ultra 1,200 / 614 = 1.95. $5,499 - $5,099 = $400.
- $/GB: 22,299 / 512 = $43.55; 5,099 / 128 = $39.84.
{% endraw %}
