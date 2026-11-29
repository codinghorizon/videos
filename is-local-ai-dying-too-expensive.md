---
layout: default
title: "Is Local AI Dying? (It's Getting Too Expensive)"
permalink: /is-local-ai-dying-too-expensive/
date: 2026-11-29
---

# Is Local AI Dying? (It's Getting Too Expensive)

{% raw %}
Every figure the video puts on screen, and where it comes from. Prices were read live on 29 November
2026 (the full price table, with each listing's exact configuration, is in PRICES.md). Nothing in this
video was run on our own hardware: every speed is someone else's measurement, named on screen.

## Prices

- **Used RTX 3090 24GB, $1,921 going rate** (RigPrice median ask over 85 screened eBay listings, data
  exported 20 Nov 2026); cheapest screened pick $1,800; 13 listings delisted in a day, "typically
  delisted at $1,699" (assumed sold, so shown as asking prices, never as sales); launch MSRP $1,499.
  https://rigprice.com/gpu/rtx-3090/
- **Stale guide price "$600 to $800"** for a used 3090 (2025 figure still quoted).
  https://jds5.com/posts/gpu-prices-local-ai-2026-shortage/
- **Used RTX 3060 12GB, $380 going rate**; launch MSRP $329. https://rigprice.com/gpu/rtx-3060-12gb/
- **Newegg, new, sorted by lowest price**: RTX 5060 8GB $439.99 (list $299, NVIDIA newsroom);
  RTX 5060 Ti 8GB $519.99 (list $379); RTX 5060 Ti 16GB $799.99 (list $429, Tom's Hardware);
  RTX 5090 $6,499.99, was $6,599.99 (list $1,999, CES 2025); 64GB DDR5-6000 kit $949.99, was $1,099.99.
  URLs in PRICES.md.
- **"No current card is within 10% of its MSRP"**, ComputingForGeeks, 11 Nov 2026 (listings, not sales).
  https://computingforgeeks.com/gpu-prices/
- **DGX Spark**: 128GB launched at $3,999, now $6,950; new 64GB model $4,999 (ServeTheHome).
  https://servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases
- **Crucial Pro 32GB DDR5-6000: $90 on Prime Day 2025, $459 a year later** (Tom's Hardware; drawn,
  not captured, because the page's consent wall would not dismiss headless).
  https://www.tomshardware.com/pc-components/ram/one-year-into-the-ai-induced-ram-apocalypse-how-much-does-memory-actually-cost-and-is-there-hope-for-a-more-affordable-future
- **Runpod**: RTX 3090 $0.50/hr, RTX 4090 $0.89/hr, RTX 5090 $1.39/hr. https://www.runpod.io/pricing
- **Qwen3.8 27B on OpenRouter, $1.25 per 1M output tokens** (Chutes, cheapest regular provider); more
  than a dozen providers listed. https://openrouter.ai/qwen/qwen3.8-27b
- **Mac mini from $899, M6 24GB $1,299**, 170 GB/s memory bandwidth (Apple spec page).
  https://www.apple.com/mac-mini/specs/

## Forecast

- **TrendForce via Hardware Busters, 27 Nov 2026**: DRAM contract prices keep rising more slowly through
  2027, start falling in Q1 2028; the bear case turns at the end of 2027. Contract prices take months to
  reach shelves; memory makers talk of tight supply toward the end of the decade.
  https://hwbusters.com/news/trendforce-sees-dram-contract-prices-peaking-in-2027-and-falling-from-early-2028-or-sooner-if-servers-stall/
- TrendForce on consumer electronics: "little room left to absorb more increases" (same article).

## Speeds and sizes

- **Strata on an RTX 3060 12GB** (old Intel i7, 32GB DDR4), InsiderLLM: 21.1 tok/s vs llama.cpp 9.1
  tok/s like for like, 30.2 tok/s with drafting; a 1 bit, code only cut of the 125B Qwen3.8 Flash Next
  (58GB file); used 22 of 32GB system RAM. https://insiderllm.com/guides/strata-vs-llama-cpp-rtx-3060/
- **Strata**: free, open source, 49k GitHub stars. https://github.com/Niko1221/Strata
- **RTX 5060 Ti 16GB, Qwen3.8 27B 3 bit, median 28.8 tok/s** (llamaperf, 29 Nov 2026).
  https://llamaperf.com/gpu/rtx-5060-ti-16gb
- **Qwen3.8 27B 3 bit file, 10.9GB.** https://github.com/L4TN/qwen3.8-27B-MTP-rtx5060ti
- **RTX 3090 memory bandwidth 936 GB/s** (RigPrice spec block).

## Our arithmetic

- $ per GB: 3090 used 1921 / 24 = $80.04; launch 1499 / 24 = $62.46 (1.28x). 3060 380 / 12 = $31.67.
  5060 Ti 16GB 799.99 / 16 = $50.00. Mac mini 1299 / 24 = $54.13. Spark 3999 / 128 = $31.24, 6950 / 128
  = $54.30 (1.74x). DDR5 90 / 32 = $2.81; 949.99 / 64 = $14.84 (5.28x).
- Times launch: 5060 439.99 / 299 = 1.47x; 5060 Ti 8GB 519.99 / 379 = 1.37x; 5060 Ti 16GB 799.99 / 429
  = 1.86x; 5090 6499.99 / 1999 = 3.25x.
- Markups: 5060 $140.99; 5060 Ti 16GB $370.99; 5090 $4,500.99 (two used 3090s = $3,842). 3060 +$51,
  3090 +$422. Black Friday cut on the 5090: $100 = 2% of its markup.
- Rent break-even: 1921 / 0.50 = 3,842 hours; at 4 h/day = 960.5 days = 2.63 years ("more than two and
  a half").
- Cloud payback: 799.99 / 1.25 = 640M tokens. At 1M/day 640 days; 5M/day 128 days; 20M/day 32 days.
  Around the clock at 28.8 tok/s = 2.49M/day, 640M in 257 days = 8.5 months (electricity aside).
- Strata vs llama.cpp: 21.1 / 9.1 = 2.32x ("more than twice"). Bandwidth: 936 / 170 = 5.51x.
- Calendar: December 2026 to the start of 2028 = 13 months.
{% endraw %}
