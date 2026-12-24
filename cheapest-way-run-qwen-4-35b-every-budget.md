---
layout: default
title: "The Cheapest Way To Run Qwen 4 35B At Every Budget"
permalink: /cheapest-way-run-qwen-4-35b-every-budget/
date: 2026-12-24
---

# The Cheapest Way To Run Qwen 4 35B At Every Budget

{% raw %}
Every page read 24 December 2026. Nothing here was run by us: every speed belongs to the project, site or
person named beside it. "Our sum" marks figures worked out from sourced ones. Used prices are asking prices.

## How a 35B model fits on a cheap card
- Qwen 4 35B A3B, 35 billion parameters with about 3 billion active per token, file sizes, and the 4 bit version as the starting point: https://unsloth.ai/docs/models/qwen4
- 24GB for the 4 bit file, a lookup table that can stay on an SSD, 35GB for the whole download; repetition on the smallest files: https://unsloth.ai/docs/models/qwen4 · https://insiderllm.com/guides/qwen-4-35b-4gb-gpu-cpu-only/

## $0: Qwen 4 35B on the PC you already own
- Lenovo mini PC, Core i7-6700T (four cores, 2015), 16GB of RAM, no graphics card: 6.3 tok/s, 73 seconds before the first word on about three pages, 4K context, the no-repack setting: https://insiderllm.com/guides/qwen-4-35b-4gb-gpu-cpu-only/
- A different PC with a 4GB GTX 1650 and more RAM: 17.4 tok/s: https://insiderllm.com/guides/qwen-4-35b-4gb-gpu-cpu-only/

## Free speed first: try Strata before you buy
- Open source engine, card and processor requirements: https://github.com/Niko1221/Strata
- Rechecked 24 December 2026: the newest release is 0.2.41 (23 December). Releases 0.2.38 to 0.2.41 leave the writing speeds quoted here unchanged.
- 30 to 50 tok/s on an 8GB RTX 3060 at 128K context is a viewer's own report in a comment on this channel, translated from Portuguese.

## RAM upgrade: $184 for DDR4, $431 for DDR5
- 32GB DDR4-3200, $183.99: https://www.newegg.com/p/N82E16820991076
- 32GB DDR5-6000, $430.99, cheapest listed: https://www.newegg.com/p/pl?d=32gb+ddr5+6000+2x16gb&N=100007611&Order=1
- Core i5 from 2022, no graphics card, 2 bit file, 16K context: 14 tok/s on short questions, about 12 on a longer document: https://www.rakibulinux.com/blogs/qwen4-35b-a3b-self-host-cpu-llama-cpp

## RTX 3060 12GB: the $400 step that matters most
- New, $399.99 on sale; the next new offer $482.46: https://www.newegg.com/p/N82E16814932658
- Used, $390: https://rigprice.com/gpu/rtx-3060-12gb/
- 16GB of RAM and a Ryzen from 2019, smallest pack, after a 16K prompt: 72 tok/s; the 4 bit file, 119 to 128 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.32
- The later pack in the fifties, on a different machine: https://github.com/Niko1221/Strata/releases/tag/v0.2.37
- Our sum: 399.99 / 119 = $3.36 per token per second.

## Tesla P100: the $224 card I'd skip
- $224.00, cheapest single card on eBay: https://pergb.com/gpu/p100-pcie-16/
- 95 tok/s on a coding test and 71 on a math test, 38GB of system RAM: https://www.youtube.com/watch?v=WdmcMlgWvmQ
- Fan and shroud kit for passive Tesla cards: https://www.amazon.com/dp/B0DLTKF4DJ
- Dropped from Nvidia's current tools; the last supporting driver branch and its end date: https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers/

## RTX 5060 Ti 16GB: $430 more for a shorter wait
- New, $829.99: https://www.newegg.com/p/N82E16814932790
- Same 4 bit file and settings as the RTX 3060 (128K context, after a 16K prompt): 139 to 144 tok/s, and reading speeds: https://github.com/Niko1221/Strata/releases/tag/v0.2.32
- Our sums: 2,000 / 119 = 16.8 seconds, 2,000 / 139 = 14.4 seconds, 829.99 - 399.99 = $430.

## Used RTX 3090 24GB: fast, and $1,899
- Used $1,899, launch price $1,499: https://rigprice.com/gpu/rtx-3090/
- Same file and settings: 211 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.32
- Our sums: 2,000 / 211 = 9.5 seconds, about 5 sooner than the RTX 5060 Ti; 1,899 - 829.99 = $1,069.

## No PC yet? The $926 build
- Dell Precision T5810, 12 core Xeon, 64GB, small SSD, no Windows, $525.88: https://www.newegg.com/p/pl?d=dell+precision+t5810+64gb&Order=1
- 64GB of DDR4 on its own, $399.16: https://www.newegg.com/p/pl?d=64gb+ddr4+3200&N=100007611&Order=1
- RTX 3060 in a 2014 Xeon system with twice the memory: 77 tok/s on short prompts: https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d
- Our sums: 525.88 - 399.16 = $127; 525.88 + 399.99 = $926.

## Mac mini M6 or a mini PC: $1,299 and up
- Mac mini M6 32GB, $1,299: https://www.apple.com/shop/buy-mac/mac-mini · https://www.apple.com/mac-mini/specs/
- Owners' reports: about 50 tok/s at 150K context using under 18GB, and about 30 with Ollama: https://llamaperf.com/gpu/m6-32gb
- GMKtec EVO-X2 64GB, $2,199.99: https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc
- EVO-X2, 4 bit file, empty chat: about 52 tok/s: https://lilting.ch/en/articles/qwen4-35b-a3b-evo-x2-m1max-test

## What each one costs in electricity
- US average home price, 18.64 cents a kWh: https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a
- Mac mini power: https://support.apple.com/en-us/103253
- A $20 a month plan: https://claude.com/pricing
- Our sums, four hours a day for a year: 170W is $46, 350W is $95, 70W is $19. 399.99 / (20 - 46 / 12) is about 25 months.
- Our sum: 2,000 / 72 = 28 seconds.

## Viewers quoted on screen
- Each is a real public comment on this channel, quoted without a name: "rtx3060 de 8gb" and "pelo strata" (30 to 50 tok/s, 128K context), "I can't even afford 32gb of ddr5", and "at current prices nobody can afford 24GB VRAM".
{% endraw %}
