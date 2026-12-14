---
layout: default
title: "Don't Buy a New PC for Local AI (Do This)"
permalink: /dont-buy-new-pc-local-ai-ram/
date: 2026-12-14
---

# Don't Buy a New PC for Local AI (Do This)

{% raw %}
Pages read on 14 December 2026 unless noted. Prices and their sums are in PRICES.md. Every speed is a figure
its own author published; none is ours. "Our maths" marks arithmetic on published figures.

## 32GB of DDR5 now costs $444.99
- Cheapest 32GB (2x16GB) DDR5-6000 kit on Newegg, sorted by lowest price: Patriot Viper Venom VV532G60C36AK, $444.99: https://www.newegg.com/p/N82E16820225430
- Tom's Hardware tracker (updated 3 Dec 2026): DDR5-6000 32GB best US price $439, lowest ever $72; DDR5-6000 64GB $947 (low $159); DDR4-3200 32GB $189; DDR4-3200 64GB $454; "a conventional 32GB (2x16GB) DDR5-6000 memory kit sold for around $100 to $200 in October 2025": https://www.tomshardware.com/gift-guides-seasonal-sales/the-lowest-priced-ram-in-2026-price-tracking-on-ddr5-and-ddr4-memory-of-all-capacities
- 444.99 / 72 = 6.18x; 444.99 / 200 = 2.2x; markup 444.99 - 72 = $372.99 (our maths)
- Used RTX 3060 12GB going rate $380 (92 listings; asking prices); launch price $329: https://rigprice.com/gpu/rtx-3060-12gb/ ; 380 - 372.99 = $7.01 (our maths)

## When will RAM prices go down?
- TrendForce, 27 Nov 2026: base case "contract prices declining across all product categories beginning in 1Q28"; bear case (server OEMs scale back procurement) prices "begin declining in 4Q27": https://www.trendforce.com/presscenter/news/20261127-13327.html
- PC DRAM contract prices "projected to rise another 13 to 18 percent in Q4 2026" (TrendForce, as reported 6 Dec 2026): https://www.notebookcheck.net/DDR5-RAM-stays-near-440-as-TrendForce-sees-2028-drop.1470130.0.html ; https://www.ebee.com/blog/pc-dram-contract-prices-forecast-st-price-reports-nov-12-2026/
- Counterpoint Research: shortage "will not ease before the second half of 2027"; production growth "will not be sufficient to ease the supply-demand imbalance before the second half of 2027": https://abit.ee/en/ddr-ram/memory-shortage-dram-nand-ddr5-hbm-counterpoint-research-memory-prices-2026-2027-en
- Apacer CEO C.K. Chang (investor call, July 2026): "severe shortages will persist into at least the middle of 2027": https://www.tomshardware.com/pc-components/ram/dram-chip-supply-to-module-makers-could-drop-by-more-than-70-percent-year-on-year-in-2027-says-apacer-ceo-demand-for-hbm-and-server-ram-continues-to-devour-manufacturing-capacity

## Why more RAM doesn't make local AI faster
- RTX 3060 12GB owner, Strata, 16GB system RAM, 3.25-bit file: 125 tok/s short chat, about 70 at 240K context; 20 coding tasks, 17 passed in 3h13m against 16 in 5h50m on llama.cpp: https://x.com/DogukanUrker/status/2130286285990625316
- RTX 3060 12GB owner, 32GB DDR4, Windows 11, Strata, Unsloth UD-Q4_K_XL: around 90 tok/s (13 Dec 2026): https://llamaperf.com/gpu/rtx-3060-12gb
- Adults read 238 words a minute (review of 190 studies): https://biblio.ugent.be/publication/8647789 ; a token is about 0.75 words: https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens ; 125 x 0.75 x 60 / 238 = 23.6x reading speed (our maths)

## What to run on a PC with no GPU
- 2-bit Qwen 4 on an 8-core Intel Xeon, 16GB RAM, no GPU: 4.6 to 5.5 tok/s: https://hackernoon.com/i-ran-qwen4-on-a-cpu-with-16gb-ram-and-put-it-up-against-gemini-flash
- 5 tok/s x 0.75 x 60 = 225 words a minute, just under 238 (our maths)

## What to run on an 8GB GPU
- Tech With Hayden: Qwen 4 35B on an RTX 5060 Ti held to 8GB, llama.cpp: 4-bit 36 tok/s, 1-bit 34 tok/s: https://youtu.be/eJT4aG2ebTE
- Unsloth GGUFs: UD-Q4_K_M weights 23.66GB; UD-IQ1_S weights 9.75GB; the Engram table can be offloaded to SSD: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF , https://unsloth.ai/docs/models/qwen4
- The Dark Factory, 136 graded jobs: 1-bit UD-IQ1_S 98, 4-bit Q4_K_M 106: https://youtu.be/hiKaZa2NZjY

## What to run on a 12GB GPU
- Strata, free and open source, MIT; Qwen4-35B-A3B support; Apple Silicon supported, packs start at 16 GiB on a Mac; v0.2.30 released 2026-12-12: https://github.com/Niko1221/Strata , https://github.com/Niko1221/Strata/releases
- Compact pack (11.49GB) for 12GB cards, trades some quality: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata

## What to run on a 16GB or 24GB GPU
- Magnitude's developer: RTX 5060 Ti 16GB at 125 tok/s on Qwen 4 (developer's own early figure): https://wccftech.com/alibabas-free-qwen4-ai-now-runs-at-a-blistering-710-tokens-per-second-on-an-rtx-5090-while-even-the-rtx-3060-manages-77/
- Strata community benchmark: RTX 3090 24GB, Unsloth UD-Q4_K_M, 262,144 context, decode 143.65 tok/s, "Speed only — no correctness checks were run": https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md

## Upgrade your GPU before your RAM
- Viewer comment under "VRAM: 128GB Or 192GB For Local AI" (QJB_cUitaHc): "I can't even afford 32gb of ddr5"
- 380 / 12 = $31.67 per GB; 444.99 / 32 = $13.91 per GB (our maths)

## If you must buy RAM, check DDR4 first
- GeIL Orion 32GB (2x16GB) DDR4-3200, $183.99 on sale (was $229.99): https://www.newegg.com/p/N82E16820991076 ; 183.99 / 444.99 = 41% (our maths); 454 / 947 = 48% (our maths, Tom's tracker)

## The used RTX 3090 costs more than it did in 2020
- Used RTX 3090 going rate $1,900 (143 listings); launch price $1,499: https://rigprice.com/gpu/rtx-3090/ ; 1900 - 1499 = $401; 1900 / 24 = $79.17 per GB (our maths)
- RTX 5060 Ti 16GB, $799.99 at Newegg: https://www.newegg.com/p/N82E16814137958 ; 799.99 / 16 = $50 per GB (our maths)

## When buying a new PC still makes sense
- Mac mini M6 from $899; 32GB / 256GB $1,299 at Apple: https://www.apple.com/shop/buy-mac/mac-mini , https://www.apple.com/shop/buy-mac/mac-mini/m6-chip-12-core-cpu-12-core-gpu-32gb-memory-256gb-storage ; (1299 - 899) / 16 = $25 per GB; 1299 / 444.99 = 2.92x (our maths)
- DGX Spark 128GB at $6,950: https://hwbusters.com/news/nvidia-dgx-spark-64gb-arrives-at-4999-as-the-128gb-model-jumps-to-6950/

## Not checked
- The 125 tok/s RTX 3060 run and the 90 tok/s DDR4 run are single owner reports.
- Magnitude's 125 tok/s on the RTX 5060 Ti is the developer's own early figure.
- The 13 to 18% Q4 figure comes from reports of a TrendForce update; TrendForce's own 1 Dec release gives conventional DRAM +10-15%.
- RigPrice figures are asking prices, not completed sales.
{% endraw %}
