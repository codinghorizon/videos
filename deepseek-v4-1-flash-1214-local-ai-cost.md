---
layout: default
title: "What Would It Cost to Run DeepSeek V4.1 Flash Locally?"
permalink: /deepseek-v4-1-flash-1214-local-ai-cost/
date: 2026-12-16
---

# What Would It Cost to Run DeepSeek V4.1 Flash Locally?

{% raw %}
"1214" is the December release, "1017" the October one. Figures from 1017 are called the October version
in the script wherever they are used.

## DeepSeek V4.1 Flash 1214
- Released 14 Dec 2026, licence MIT, 763B params in safetensors, Terminal Bench 4.1: 61.1 (1017: 39.2): https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- 552B backbone, 16B active per token, Engram table (about 196B params), small drafter: https://unsloth.ai/docs/models/deepseek-v4.1-flash
- Artificial Analysis index 41, output tokens per index task 208k (Max), time per task 14.7 min, 235 tok/s, Terminal Bench 53%: https://artificialanalysis.ai/models/deepseek-v4-1-flash
- API output $0.60 off peak, $1.20 peak per 1M: https://api-docs.deepseek.com/quick_start/pricing

## Unsloth's files
- Full file 515GB, 1 bit IQ1_M 250GB, Engram 208.9GB of the full file, about 192GB RAM plus VRAM for the full file, 64GB to start the 1 bit (about 128GB suggested further down): https://unsloth.ai/docs/models/deepseek-v4.1-flash and https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF
- 91.2% kept, Unsloth's figure: https://x.com/UnslothAI/status/2132648900880445531 . It is top 1 token agreement, so about 1 pick in 11 differs (1 / 0.088 = 11.4).
- Six benchmark average on 1017: full 87.68, this size 85.55. Unsloth's own runs. Squeezed versions tend to think longer (Unsloth).

## Home speeds
- Mac Studio M5 Ultra 256GB, original 1214 files: 31.03 tok/s warm, 23.96 first run, 50% of experts resident; 40% / 60% resident gave 13.43 / 11.06; coding tests passed per the owner: https://llamaperf.com/report/d01c52c5-6d4e-402f-a0ec-cdccc91c18cb
- Same Mac, custom MLX build sized to 256GB: 129 tok/s, one X post, quoted by https://atomicagent.io/blog/run-deepseek-locally/
- AMD Strix Halo 128GB, 1017 IQ1_M, Gufo: 24.5 tok/s, 23.1 at 128K context, reading over 1,000 tok/s: https://llamaperf.com/report/4c8cda33-07b4-446f-b27f-057fdf0e3bc9
- RTX 5090 + 128GB DDR5, 1214 IQ1_M, Basalt, warm: 67.8 tok/s at 128K: https://thomaswildetech.com/blog/2026-12-15/deepseek-v41-flash-1214-five-ladders/
- One DGX Spark, full 1017 files from SSD, own software: 14.59 tok/s: https://llamaperf.com/report/adcdda94-b483-4eac-abb3-1a363f4466f2
- EVO-X2 64GB: 3.3 to 3.9 tok/s, prompt 33 to 34 tok/s: https://llamaperf.com/report/c23d51be-0787-40fd-a026-9f6be22d1ac8
- Atomic Chat's own build and figures: 29 (RTX 5090 + 64GB), 9 (RTX 3060 + 64GB): https://atomicagent.io/blog/run-deepseek-locally/
- 64GB + 16GB card, 1017 IQ1_S: 4.37 stock, 8.80 patched, about 11.5 with faster RAM and a Gen5 drive: https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1017-GGUF/discussions/16

## Strata and Qwen
- Strata no longer runs DeepSeek V4.1 Flash: https://github.com/Niko1221/Strata/blob/main/docs/DEEPSEEK41.md
- Qwen3.8 Flash Next Q2_0, RTX 3060 12GB + 64GB DDR4 3200, Strata: 38.6 tok/s at 128K: https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-10-09-community-rtx-3060-0141/README.md
- Qwen4 35B on the same card with Strata: 92 tok/s: https://llamaperf.com/report/a42c6373-d049-40b2-93bf-5b7dd3dd43eb
- Artificial Analysis index: Qwen3.8 Flash Next 28, Qwen4 35B 25: https://artificialanalysis.ai/models/qwen3-8-flash-next

## Our maths
- Dollars per tok/s: 9,499 / 31.03 = 306; 9,499 / 129 = 74; 3,499.99 / 24.5 = 143; 2,199.99 / 3.9 = 564. 564 / 143 = 3.9, "almost four times".
- Hours for 208,000 tokens: at 3.9, 14.8; at 24.5, 2.36; at 31.03, 1.86.
- 30,000 tokens read at 34 a second = 882 s = 14.7 minutes, "almost fifteen".
- Mac flat out: 31.03 x 86,400 = 2.68M tokens = $1.61 a day at $0.60. 9,499 / 1.61 / 365 = 16.2 years.
- Engram 209 of 515 = 41%. 1TB drive: 515 / 1,000 = about half.
- 38.6 / 9 = 4.3, "four times". 67.8 / 24.5 = 2.8, "nearly three times". 6,950 / 3,500 = 1.99.

## Prices
PRICES.md, all listings opened 2026-12-16.

## Pages that refused a capture (bot checks), so their figures are drawn
llamaperf.com, newegg.com, gmktec.com.
{% endraw %}
