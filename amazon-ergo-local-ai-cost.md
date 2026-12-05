---
layout: default
title: "Amazon Ergo Local AI Gets 1.02 Tok/s On 128GB"
permalink: /amazon-ergo-local-ai-cost/
date: 2026-12-05
---

# Amazon Ergo Local AI Gets 1.02 Tok/s On 128GB

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-05. We did not run Ergo on any
of these machines ourselves; every speed and power figure is somebody else's published measurement,
and "our maths" marks arithmetic we did on published figures. Every price is in PRICES.md with its
listing and formula.

## Amazon Ergo at home vs in a data centre

- Strix Halo 128GB: 1.02 tok/s decode on antirez's 2-bit Ergo GGUF, streaming experts from the SSD: DwarfStar (ds4) Ergo README, https://github.com/antirez/ds4/tree/ergo
- Bedrock: $1 input / $3 output per million tokens (Global cross-region inference, Standard tier): https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html

## Amazon Ergo runs at 1.02 tok/s on a 128GB mini PC

- Ergo: Amazon's open-weights model, 1.1 trillion parameters: https://huggingface.co/Amazon-FMR/Ergo
- antirez's 2-bit GGUF, 368,112,467,968 bytes (368 GB), larger than 128GB of memory: https://huggingface.co/antirez/ergo-gguf
- DwarfStar keeps the always-used weights in memory and streams the routed experts off the SSD; the README's Ergo table lists M5 Max 1.66, DGX Spark 1.60 and Strix Halo 1.02 tok/s decode, all 128GB machines, short prompts: https://github.com/antirez/ds4/tree/ergo
- Ergo writes its reasoning before the answer, and those tokens count toward output: https://computingforgeeks.com/run-amazon-ergo-locally/

## How long one Ergo answer takes at home

- Coding job (a small parser plus tests); one answer 4,155 output tokens, thinking included, 23.4 s on 8x H200: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/
- 4,155 / 1.02 = 4,074 s = 68 min; / 1.66 = 2,503 s = 42 min; / 1.60 = 2,597 s = 43 min (our maths).
- 8k-token prompt with --prefill-chunk 8192: M5 Max 70.11 tok/s, DGX Spark 55.61, Strix Halo 19.83 (default chunk 56.95 / 44.44 / 18.07): ds4 README, https://github.com/antirez/ds4/tree/ergo
- 8,000 / 70.11 = 114 s (under two minutes); 8,000 / 19.83 = 403 s (almost seven minutes) (our maths).

## What a year of Ergo at home is worth on Bedrock

- 1.02 x 31,536,000 s = 32.2 million tokens a year; x $3 per million = $96.50 (our maths).
- Bedrock $3 per million output tokens; Bedrock serves Amazon's model, the GGUF is a 2-bit requant (perplexity 4.753 against 4.563 for MXFP4): https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html, https://github.com/antirez/ds4/tree/ergo
- Bosgame M5, Ryzen AI Max+ 395, 128GB, 2TB, $3,199 sale (regular $3,699): https://www.bosgame.com/products/bosgame-m5-ai-mini-desktop-ryzen-ai-max-395-96gb-128gb-2tb
- $3,199 / $96.50 = 33.2 years (our maths).
- DGX Spark: 1.60 x 31,536,000 / 1,000,000 x 3 = $151.37 a year; $6,950 / $151.37 = 45.9 years (our maths). $6,950 on NVIDIA's store: https://marketplace.nvidia.com/en-us/enterprise/personal-ai-supercomputers/dgx-spark/

## The power bill per million tokens

- Viewer comment on our hidden-cost video (8DcNySDOOdw): "The payback math changes completely if you already own the card".
- Strix Halo system 112 W and DGX Spark 160 W at the wall under an LLM load: Tom's Hardware, https://www.tomshardware.com/pc-components/gpus/nvidia-dgx-spark-review/4
- US residential electricity, 2026 forecast 18.2 cents/kWh: EIA Short-Term Energy Outlook, https://www.eia.gov/outlooks/steo/report/elec_coal_renew.php
- 1,000,000 / 1.02 = 980,392 s = 11.3 days; x 0.112 kW = 30.5 kWh; x $0.182 = $5.55 per million tokens (our maths). Half the draw: $2.78. Spark: 1,000,000 / 1.60 s x 0.160 kW x $0.182 = $5.06 (our maths). These are ceilings: nobody has published the wall power while Ergo streams from the SSD.

## Which 128GB machine is best for Ergo

- M5 Max fastest at decode (1.66) and at 8k prompts (70.11 tok/s); the README names the chip, not the Mac model: https://github.com/antirez/ds4/tree/ergo
- Mac Studio M5 Max 18-core CPU, 40-core GPU, 128GB, 1TB, $5,399 (the MacBook Pro 14 M5 Max 128GB starts at $6,699 with 2TB): https://www.apple.com/shop/buy-mac/mac-studio/m5-max-chip-18-core-cpu-40-core-gpu-128gb-memory-1tb-storage
- $5,399 - $3,199 = $2,200; $6,950 - $5,399 = $1,551 (our maths).

## Can a 512GB Mac make Ergo worth it at home?

- Mac Studio M5 Ultra 36-core CPU, 80-core GPU, 512GB, 1TB: $6,799 base + $15,500 memory = $22,299 on Apple's configurator: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-96gb-memory-1tb-storage
- M5 Ultra memory bandwidth 1.2 TB/s: https://www.apple.com/mac-studio/specs/
- About 52 GB read per token for the 2-bit file (our maths, amazon-ergo-local-ai, red-teamed 2026-12-02); 1,200 / 51.5 = 23.3 tok/s ceiling, not a measured run (our maths).
- 23 x 31,536,000 = 725 million tokens a year; x $3 per million = $2,176; $22,299 / $2,176 = 10.2 years (our maths).

## 8x H200 runs Ergo at 158 to 178 tok/s

- 8x NVIDIA H200 141GB node, vLLM, Amazon's 626GB MXFP4 checkpoint, with a speculative draft model; single-user runs 158, 178 and 168 tok/s; first token 0.08 to 0.10 s; 4,155-token answer in 23.4 s; download 8 min 40 s on a 9 Gbps link; server ready in 6 min 28 s; 16 of 64 layers keep full context, about 2 million tokens of KV cache per rank: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/
- 158 / 1.66 = 95x, 178 / 1.66 = 107x ("roughly a hundred times") (our maths).

## What a rented H200 node costs per million tokens

- $42.11 an hour paid; cheapest standard 8x H200 listing $29.14 an hour on a 97 Mbps uplink: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/
- 626 GB at 97 Mbps is over 14 hours (our maths).
- 158 x 3,600 = 568,800 tokens an hour; $42.11 / 0.5688 = $74.03 per million; at 178 tok/s $65.71; $74.03 / $3 = 24.7x, $65.71 / $3 = 21.9x (our maths).
- 30 days x 24 h x $42.11 = $30,319; / $3 per million = 10.1 billion output tokens (our maths).

## 64 users at 802 tok/s is still twice Bedrock

- Concurrency sweep: 64 concurrent requests 802 output tok/s total (about 15 each), 16 requests 405: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/
- $42.11 / (802 x 3,600 / 1,000,000) = $14.59 per million output tokens (our maths).
- Bedrock equivalent for that hour's input and output: $20.24 (global); 8x H200 NVL (PCIe) offer $26.67 an hour, not tested: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/

## Bedrock at $1 per million tokens is the cheapest Ergo

- $1 / $3 global, $1.10 / $3.30 US-only, cache read $0.03 per million, "over 400 output tokens per second": Amazon Bedrock model card, https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html
- 400 / 1.66 = 241x the M5 Max; 1,000,000 / 4,155 = 240 answers (our maths).

## When running Ergo yourself is worth it

- Bedrock returns Ergo's reasoning redacted or summarised: ComputingForGeeks, https://computingforgeeks.com/run-amazon-ergo-locally/
- Licence: fine-tuning permitted; acceptable use policy; a separate agreement for model-as-a-service businesses over US$20,000,000 a year in revenue: https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
- Strata 0.2.28 does not list Ergo; its Hy4-Flash SQ-128 pack targets 128 GiB RAM and an 8 or 12 GiB card: https://github.com/Niko1221/Strata

## Who should bother running Amazon Ergo

- Every figure here repeats one sourced above.

### Not checked

- Wall power while Ergo streams from the SSD: no published measurement; the power figures are ceilings from the measured LLM-load draw.
- The 512GB Mac's ~23 tok/s is a bandwidth ceiling we worked out, not a published run.
{% endraw %}
