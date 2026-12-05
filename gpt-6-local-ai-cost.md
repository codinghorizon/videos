---
layout: default
title: "How Much GPT 6 Costs To Run As Local AI"
permalink: /gpt-6-local-ai-cost/
date: 2026-12-05
---

# How Much GPT 6 Costs To Run As Local AI

{% raw %}
Every figure the script says, with its source (all read 2026-12-04) or its derivation.
Nothing here was run or tested by us; GPT-6 sizes and speeds are our arithmetic on published estimates.

## GPT-6 family (OpenAI)
- Astra / Sol / Luna; API ids gpt-6-astra, gpt-6-sol, gpt-6-luna; "Update on November 17, 2026: ... GPT-6.2 Astra and Sol": https://openai.com/index/introducing-gpt-6-sol-and-luna/
- Astra announcement, no parameter or architecture figures: https://openai.com/index/gpt-6-astra/
- gpt-6-astra: context 1,050,000, max output 128,000, $10 in / $50 out per 1M: https://developers.openai.com/api/docs/models/gpt-6-astra
- gpt-6.2-astra: context 1,050,000, $8 in / $40 out per 1M, labelled Latest: https://developers.openai.com/api/docs/models/gpt-6.2-astra
- API pricing table (gpt-6-astra $50 output, gpt-6.2-astra $40 output): https://developers.openai.com/api/docs/pricing
- ChatGPT pricing: Pro "Pro reasoning powered by GPT-6 Astra"; GPT-6 Astra Plus "Yes", Pro "Expanded": https://chatgpt.com/pricing
- Pro tiers: Pro 100 $100, Pro 200 $200, Pro 500 $500 (three monthly Pro plans): https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers
- Plus $20/month: https://techcrunch.com/2026/04/09/chatgpt-pro-plan-100-month-codex/ (Plus remains $20) and https://chatgpt.com/pricing

## Size estimates (labelled as estimates)
- 10T parameters (Astra), "AI insider reporter ChrisGPT", 36Kr 2026-08-10: https://eu.36kr.com/en/p/3932942117682567
- 5-6T total MoE, ~500-600B active per inference (DGM News, Harry Wills): https://dgmnews.com/gpt-6-the-complete-guide-2026/
- Transformer layers 128-256, planner uses 192 (happyrock planning estimate): https://happyrock.cloud/blog/2026-08-10_gpt6_astra_10_en/
- MXFP4 = 4.25 bits per parameter, the format OpenAI shipped gpt-oss in: https://huggingface.co/openai/gpt-oss-120b (model card / OpenAI gpt-oss announcement)

## Our maths (scratchpad math.mjs; assumptions stated)
- Weights 10T x 4.25 / 8 = 5,312.5 GB. FP16 (2 bytes) = 20 TB.
- 512 / 5,312.5 = 9.6% ("about a tenth").
- KV cache per token, ASSUMED layout: 192 layers x 2 (K,V) x 8 KV heads x 128 dim x 1 byte (FP8) = 393,216 B; x 1,050,000 = 412.88 GB.
- Total 5,725.4 GB. 5.5T estimate: 2,921.9 + 412.9 = 3,334.8 GB. 10T at 2 bits: 2,500 + 412.9 = 2,912.9 GB -> 6 Macs = $133,794.
- Active read per token: 600B (top of DGM 500-600B) x 4.25/8 = 318.75 GB; at full context + 412.88 = 731.63 GB.
- Ceiling = bandwidth / bytes per token (single stream). Boxes split by layers run one after another, so one box's bandwidth sets the pace; 8 GPUs in one server share each token (tensor parallel) so their bandwidth adds.
- 500-word answer ~ 667 tokens (0.75 words/token): 0.37 tok/s -> 1,803 s (30 min); 1.64 -> 407 s (6.8 min).
- $/M tokens = (price + 3 yrs power at 8 h/day) / (ceiling x 8 x 3600 x 365 x 3 / 1e6).
- Power at EIA US residential 18.17 c/kWh (Sept 2026), 8 h/day.

| tier | units | price | ceiling full ctx | short ctx | kW | power/yr | $/M |
|---|---|---|---|---|---|---|---|
| GIGABYTE AI TOP ATOM 128GB $5,999.99, 273 GB/s, 240 W PSU | 45 (44.73) | $269,999.55 | 0.37 | 0.86 | 10.8 | $5,730 | $24,406 |
| Mac Studio M5 Ultra 512GB $22,299, 1.2 TB/s, 480 W max | 12 (11.18) | $267,588 | 1.64 | 3.76 | 5.76 | $3,056 | $5,351 |
| 48 x 128GB DDR4-2666 $1,040 (6,144 GB), 4 sockets x 6 ch x 21.33 GB/s = 511.9 GB/s | 48 sticks | $49,920 RAM only | 0.70 | | | | |
| RTX PRO 6000 Max-Q 96GB $16,499.99, 1,792 GB/s x 8 per machine, 300 W | 60 (59.64) | $989,999.40 cards | 19.59 | 44.98 | 18.0 | $9,550 | $1,648 (cards only) |
| HGX A100 8x80GB from $95,000, 2,039 GB/s x 8, 400 W/GPU | 9 (8.95) | $855,000 | 22.30 | 51.17 | 28.8 (GPUs) | $15,280 | $1,281 |
| rent 4x 8x B200 (1,440 GB/node, 8 TB/s/GPU) Lambda $7.69/GPU-hr | 4 (spare 34.6 GB) | $246.08/hr | 87.5 | | | | $781 (one user) |

- 5.5T: 7 Macs (6.51) $156,093; 27 Sparks (26.05) $161,999.73.
- Mac cluster 24 h/day max: 1.64 x 86,400 = 141,712 tokens; x $50/M = $7.09.
- $5,351 / $50 = 107x.
- Break-even: $267,588 / $200 = 1,337.9 months = 111.5 years; / $20 = 13,379 months = 1,115 years; 2026 + 1,115 = 3141.
- A100 vs RTX: $989,999.40 - $855,000 = $134,999.40.
- RAM route vs Mac: 49,920 / 267,588 = 18.7% (under a fifth); 0.70 / 1.64 = 43% (under half).
- Kimi trimmed 5.5 / 1.64 = 3.35x.

## Hardware prices and specs (2026-12-04)
- GIGABYTE AI TOP ATOM 128GB/1TB, Newegg $5,999.99 (Best Sellers: Newegg, new): https://www.newegg.com/gigabyte-atagb10-9002-thin-client/p/N82E16859252049
- DGX Spark: 273 GB/s, 240 W power supply: https://www.nvidia.com/en-us/products/workstations/dgx-spark/
- Mac Studio M5 Ultra 36-core/80-core 512GB/1TB: configurator (96GB base on that chip -$15,500) https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-1tb-storage ; $22,299: https://www.macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/ ; base M5 Ultra $5,499 + $1,300 chip = $6,799 + $15,500 = $22,299
- Mac Studio specs: M5 Ultra 1.2TB/s, max continuous power 480 W: https://www.apple.com/mac-studio/specs/
- Mac Studio M5 Ultra 256GB: $5,499 + $4,000 = $9,499: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-30-core-cpu-64-core-gpu-96gb-memory-1tb-storage
- RTX PRO 6000 Blackwell Max-Q 96GB, $16,499.99 sold and shipped by Newegg: https://www.newegg.com/nvidia-900-5g153-2200-000-rtx-pro-6000-96gb-graphics-card/p/N82E16814132105
- RTX PRO 6000 1,792 GB/s: https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/ ; Max-Q 300W (Newegg listing title "300W" on the Max-Q workstation rows; NVIDIA Max-Q page)
- NVIDIA HGX 8x A100 80GB SXM4 (ZT Systems) "Starting at $95,000.00", The Server Store: https://www.theserverstore.com/nvidia-hgx-8x-a100-80gb-sxm4-nvlink-gpu-server-zt-systems
- A100 80GB SXM 2,039 GB/s, 400 W TDP: https://www.nvidia.com/en-us/data-center/a100/
- 128GB DDR4 PC4-21300 2666MHz ECC $1,040 each, NewServerLife: https://newserverlife.com/configure/dell-poweredge-r740_8sff/
- Lambda HGX B200 180 GB/GPU $7.69 per GPU-hour: https://lambda.com/pricing
- DGX B200: 1,440 GB total, 64 TB/s total (8 TB/s per GPU): https://www.nvidia.com/en-us/data-center/dgx-b200/
- EIA Table 5.6.A, US residential Sept 2026 18.17 c/kWh: https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a

## Real runs
- Kimi K3 (2.8T total, 104B active), 4x M3 Ultra 512GB, ~2.0 tok/s, 1M ctx (Sep 28, 2026); M3 Ultra 512GB mlx-lm mxfp4 pruned REAP73 (242 of 896 experts) 5.5 tok/s, 1,000,000 ctx: https://llamaperf.com/model/kimi-k3/reports
- DeepSeek V4.1 Flash, Mac Studio M5 Ultra 256GB, oQ2.5e-mtp (oMLX), 8,192 ctx, 65.6 tok/s (Nov 1, 2026): https://llamaperf.com/model/deepseek-v4-1-flash/reports
- Qwen 4 35B-A3B on RTX 3090, Strata, UD-Q4_K_M 143.65 tok/s (community benchmark): https://raw.githubusercontent.com/Niko1221/Strata/main/docs/COMMUNITY_BENCHMARKS.md
- Strata compact pack 11.49GB for 12GB cards; Strata keeps experts on the GPU and computes the rest on the CPU: https://github.com/Niko1221/Strata
- Qwen 3.8 27B on RTX 3090 40.31 tok/s at 4K (Hardware Corner): https://www.hardware-corner.net/qwen3-8-27b-hardware-tests/
- Qwen 4 35B-A3B: 35B total, 3B active: https://huggingface.co/Qwen/Qwen4-35B-A3B

## Scores (Artificial Analysis Intelligence Index v5.0.2)
- GPT-6.2 Astra 62; Kimi K3.1 Pro 47 (top open-weights); DeepSeek V4.1 Flash 1017 Max 32; Qwen4 35B A3B 25; Qwen3.8 27B 20: https://artificialanalysis.ai/models/gpt-6-2-astra , https://artificialanalysis.ai/leaderboards/models , https://artificialanalysis.ai/models/qwen4-35b-a3b , https://artificialanalysis.ai/models/qwen3-8-27b , https://artificialanalysis.ai/models/kimi-k3-1-pro

## Red-team fixes (2026-12-04)
- Plus $20/month in USD: https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus ("Price: $20/month (billed monthly)")
- DGX Spark 273 GB/s and "240W external power supply": https://docs.nvidia.com/dgx/dgx-spark/hardware.html
- Lambda 1-Click Clusters HGX B200, 2 weeks to 1 year, 16 GPUs $9.86/GPU/hr: https://lambda.com/pricing. 32 x 9.86 = $315.52/hr; x 336 h = $106,014.72. Full ctx $/M = 315.52 / (87.5 x 3600 / 1e6) = $1,002.
- API: prompts over 272K input are 2x input / 1.5x output, so $/M now compares at SHORT context: Mac 3.76 tok/s -> $2,331/M (46.6x $50); Sparks 0.86 -> $10,633; RTX 44.98 -> $718; A100 51.17 -> $558. Mac 24 h short ctx 325,271 tokens = $16.26.
- 600B active sits inside HappyRock's 10T "Active Parameters 500B-800B" and DGM's 500-600B.
- DeepSeek V4.1 Flash on M5 Ultra 256GB, oMLX oQ4e (4-bit), 16,384 ctx, 25.5 tok/s (Oct 22, 2026): https://llamaperf.com/model/deepseek-v4-1-flash/reports?page=6 (the 65.6 run was an abliterated 2.5-bit MTP build; dropped). Score 32 is the 1017 Max setting.
- Kimi 4-Mac run: tensor parallel over TB5 RDMA, user blames ~170 ms/token dispatch overhead. Trimmed K3 5.5 tok/s is short prompts on M3 Ultra; vs our 3.76 short-ctx ceiling = 1.46x.
- GPT-6.2 Astra 62 is its (Max) setting.

## Used GPU prices
- Used RTX 3060 12GB $400 (RigPrice): https://rigprice.com/gpu/rtx-3060-12gb/
- Used RTX 3090 $1,997 (RigPrice): https://rigprice.com/gpu/rtx-3090/
{% endraw %}
