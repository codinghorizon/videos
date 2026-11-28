---
layout: default
title: "Local AI On A $150 Mini PC"
permalink: /local-ai-on-a-150-mini-pc/
date: 2026-11-28
---

# Local AI On A $150 Mini PC

{% raw %}
Every figure the video quotes, and where it comes from. Prices were read live on 28 November 2026
(the full price table, with each listing's exact configuration, is in PRICES.md). Nothing in this
video was run on our own hardware: every speed is someone else's measurement, named on screen, and
the Dell's own speed is never claimed.

## Prices

- **Dell OptiPlex 7070 Ultra, used, $149.95** (i5-8365U, 16GB DDR4, 256GB NVMe, eBay US, Buy It Now
  or Best Offer). https://www.ebay.com/itm/327316987671
- **Beelink on Newegg**: Mini S13 (N150, 16GB LPDDR5, 512GB) $349.00; Mini S12 Pro-LP (N100, 12GB,
  512GB) $309.00, the cheapest N-series Beelink option listed on the page.
  https://www.newegg.com/p/1VK-01TK-001X8
- **Used Beelink Mini S12 Pro (N100, 16GB, 480GB SSD), $269** on eBay (cheapest used 16GB N100 with
  an SSD in the lowest-price-first Buy It Now search).
  https://www.ebay.com/sch/i.html?_nkw=n100+mini+pc+16gb&LH_BIN=1&_sop=15
- **HP EliteDesk 705 G4 Mini 8GB, $139.95** on eBay. https://www.ebay.com/itm/205962617975
- **Raspberry Pi 5 16GB, $385** at PiShop US, in stock. https://www.pishop.us/product/raspberry-pi-5-16gb/
- **Raspberry Pi 16GB price rise of $80**, Eben Upton, 2 November 2026, citing "lack of alternative
  supply for 16GB DRAM".
  https://www.raspberrypi.com/news/price-rises-for-some-16gb-raspberry-pi-products/
- **ChatGPT Plus, $20 a month** ("Price: $20/month (billed monthly)").
  https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus

## Our arithmetic

- Dollars per GB: $149.95 / 16 = $9.37; $349 / 16 = $21.81 (2.33x the Dell); $385 / 16 = $24.06.
- Gap: $349 - $149.95 = $199.05. EliteDesk saving: $149.95 - $139.95 = $10.
- Subscription payback: $149.95 / $20 = 7.5 months (before electricity).
- $149.95 is 43% of $349 ("well under half").
- A 300-token answer: 300 / 2.13 = 141 s; 300 / 8.03 = 37 s.
- 10.6 / 4.9 = 2.16x.
- Memory for Qwen3 30B A3B (config: 48 layers, 4 KV heads, head size 128, 16-bit cache):
  2 x 48 x 4 x 128 x 2 bytes = 98,304 bytes per token; 4,096 tokens = 0.40 GB, total 10.70 GB with
  the 10.3 GB file; 8,192 tokens = 0.81 GB, total 11.11 GB. 16 - 10.70 = 5.3 GB, "about six" left
  rounds the cache-free headroom of the 16GB box to the nearest GB said in narration.
- One stick: 37.5 / 2 = 18.75 GB/s.
- N150 on LPDDR5-4800, one 64-bit channel: 4,800 MT/s x 8 bytes = 38.4 GB/s.

## Memory speed

- **Intel Core i5-8365U** (ARK): 4 cores, 15 W, 2 memory channels, DDR4-2400, 37.5 GB/s max
  bandwidth. https://www.intel.com/content/www/us/en/products/sku/193555/intel-core-i58365u-processor-6m-cache-up-to-4-10-ghz/specifications.html
- **Intel N150** (ARK): 4 cores, 1 memory channel, DDR4-3200 / DDR5-4800 / LPDDR5-4800, 16 GB max.
  https://www.intel.com/content/www/us/en/products/sku/241636/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html
- **Beelink Mini S13 memory**: "12GB LPDDR5 4800MT/s" (the 12GB spec; the 16GB option is the same
  part family). Newegg page above.

## Measured speeds

- **Jeff Geerling, GMKtec G3 Plus (Intel N150), High Performance mode**: Llama 3.2 3B 9.06 tok/s,
  DeepSeek R1 14B 2.13 tok/s, peak draw 30.3 W (on the 14B run).
  https://github.com/geerlingguy/ai-benchmarks/issues/12
- **InventiveHQ, i7-8700 (6 cores), 64GB DDR4-2400 dual channel, CPU only, llama.cpp, Q4_K_M**:
  Qwen2.5-Coder 3B 11.8 tok/s (1 of 10), Qwen2.5-Coder 7B 4.9 tok/s (5 of 10),
  Qwen3-VL-30B-A3B 10.6 tok/s (8 of 10, 18.56 GB file), Qwen2.5-Coder 1.5B 22.4 tok/s (1 of 10),
  Llama 3.1 8B 4.2 tok/s (1 of 10); a dense 30B "works out" to about 1.16 tok/s (their estimate).
  https://inventivehq.com/blog/moe-on-cpu-benchmark
- **ByteShape, Qwen3-30B-A3B-Instruct-2507 Q3_K_S 2.70bpw**: 8.03 tok/s on a Raspberry Pi 5 16GB,
  94.18% of BF16 quality, "feels real-time once it reaches roughly 8 TPS".
  https://byteshape.com/blogs/Qwen3-30B-A3B-Instruct-2507/
- **File size 10.3 GB**: https://huggingface.co/byteshape/Qwen3-30B-A3B-Instruct-2507-GGUF
- **Model config**: https://huggingface.co/Qwen/Qwen3-30B-A3B-Instruct-2507/raw/main/config.json
- **Patshead, Intel N100**: a small Qwen 2.5 answered short questions at about 5 tok/s, about 1 tok/s
  with 2,500 tokens of context (the author's own observations, not a benchmark).
  https://blog.patshead.com/2024/12/should-you-run-a-large-language-model-on-an-intel-n100-mini-pc.html

## Models and engines

- **Qwen3.8 27B** is a dense model (hybrid attention, no mixture of experts).
  https://huggingface.co/Qwen/Qwen3.8-27B
- **Strata** supported hardware: NVIDIA RTX, AMD Radeon (listed models), Intel Arc on Linux, Apple
  Silicon, Strix Halo, DGX Spark; no CPU-only support. https://github.com/Niko1221/Strata

## Viewer question

- A comment under "local-ai-your-pc-can-run-with-no-gpu" (uZ5l8bGDcdg): "CPU: i5-3450, RAM: 1333MHz
  DDR3 12 GB, No GPU. Need LLM for analysing a lot (100+) of documents". Shown without the name.

### Not checked

- The OptiPlex listing does not say whether its 16GB is one stick or two; the video tells the
  buyer to ask the seller.
{% endraw %}
