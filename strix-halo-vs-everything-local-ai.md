---
layout: default
title: "The Best Local AI Machine You Can Buy Right Now"
permalink: /strix-halo-vs-everything-local-ai/
date: 2026-11-30
---

# The Best Local AI Machine You Can Buy Right Now

{% raw %}
Every figure the video states or shows, with where it comes from. Pages read 29-30 November 2026.
Prices, with every listing and formula, are in PRICES.md beside this file. Nothing here was tested by us:
every speed is someone else's published run, named below.

## Prices (summary; full table in PRICES.md)

- Bosgame M5 128GB + 2TB: $3,099 sale (regular $3,699), US pre-order, about 20 days.
  https://www.bosgame.com/products/bosgame-m5-ai-mini-desktop-ryzen-ai-max-395
- GMKtec EVO-X2 128GB + 1TB: $3,499.99 (also $3,499.99 on 2 Nov 2026).
  https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc
- Framework Desktop Max+ 395 128GB: $3,449, DIY Edition, no drive included.
  https://frame.work/products/desktop-diy-amd-aimax300/configuration/new?country=us
- Beelink GTR9 Pro 128GB + 2TB: $4,199 sale (was $4,699), pre-order about 35 days; Beelink claims 32 dB.
  https://www.bee-link.com/products/beelink-gtr9-pro-amd-ryzen-ai-max-395
- Cheapest 128GB (2x64GB) DDR5 desktop kit: V-COLOR Manta XFinity DDR5-6000 $3,599.99, Newegg, lowest first. On 7 Nov 2026 the cheapest was $3,799.99.
  https://www.newegg.com/p/pl?d=128gb+ddr5+2x64gb+desktop+memory&N=4131&Order=1
- 64GB DDR5 (Corsair Vengeance DDR5-6000): $989.99 ($999.99 on 7 Nov). A year before August 2026 64GB averaged $222.
  https://www.newegg.com/p/N82E16820982288 · https://www.buysellram.com/blog/ram-market-update/
- Used RTX 3090: median $1,699 of 293 listings; market average $1,715, up 9.8% in 30 days.
  https://resaleprices.com/gpu/nvidia-rtx-3090
- RTX 5090 (Gigabyte Gaming OC): $6,499.99, Newegg.
  https://www.newegg.com/p/N82E16814932761
- Base PC, Newegg: Ryzen 7 7700X $239, GIGABYTE B650E EAGLE WIFI6E $139.99, Corsair RM1000e $139.99, Lian Li V100 $74.99, WD_BLACK SN7100 2TB $309.00, Thermalright Peerless Assassin 120 SE V2 $45.90 = $948.87.
- Mac Studio M5 Max (40-core GPU) 128GB/512GB: $5,099, apple.com.
  https://www.apple.com/shop/buy-mac/mac-studio
- NVIDIA DGX Spark: $6,950, NVIDIA marketplace.
  https://marketplace.nvidia.com/en-us/developer/dgx-spark/

## Arithmetic used on screen

- Kit minus Bosgame: 3,599.99 - 3,099 = $500.99. Kit minus EVO-X2: $100.
- 64GB now against a year earlier: 989.99 / 222 = 4.46x ("nearly four and a half times").
- 3090 PC 128GB: 1,699 + 948.87 + 3,599.99 = $6,247.86; per GB over 152 GB (128 RAM + 24 VRAM) = $41.10.
- 3090 PC 64GB: 1,699 + 948.87 + 989.99 = $3,637.86; $538.86 more than the Bosgame.
- 5090 PC 128GB: 6,499.99 + 948.87 + 3,599.99 = $11,048.85; 3.57x the Bosgame; per GB over 160 GB = $69.06; $7,949.85 more than the Bosgame.
- Per GB: Bosgame 3,099 / 128 = $24.21.
- Dollars per tok/s on gpt-oss-120b: Bosgame 3,099 / 51.81 = $59.81; 3090 128GB PC 6,247.86 / 29.40 = $212.51 (3.55x).
- Qwen 3.8 27B: 41.3 / 11.5 = 3.59x (3090); 74.3 / 11.5 = 6.46x (5090). gpt-oss: 51.81 / 29.40 = 1.76 (76% faster).
- Prompt reading: 1,440.31 / 242 = 5.95x; 10,000 tokens at 242 t/s = 41 s, at 1,440 t/s = 7 s, at 550 t/s = 18 s.
- Flash Next: Strata 77.6 against the best Strix figure 38.5 = 2.0x; 118.9 / 38.5 = 3.1x; prompt reading 2,187 / 753 = 2.9x.

## Qwen 3.8 27B (dense), UD-Q4_K_XL, llama.cpp

- Ryzen AI Max+ 395 (64GB version of the chip), Windows Vulkan: 11.5 tok/s, 23.7 with MTP. RTX 3090: 41.3, 63.5 with MTP. RTX 5090: 74.3, 179.7 with MTP. One benchmark page.
  https://github.com/sudoingX/qwen38-mtp
- Strata's supported model list does not include this dense model.
  https://github.com/Niko1221/Strata

## Prompt reading

- RTX 3090, Qwen 3.8 27B UD-Q4_K_XL, pp512: 1,440.31 t/s (the page warns its prompt figures are noisy).
  https://insiderllm.com/guides/qwen-3-8-27b-vs-3-6-27b-rtx-3090/
- Strix Halo, Qwen2.5 32B Q4_K_M, pp512: 242 t/s.
  https://github.com/visorcraft/strix-halo-llm-perf
- One Strix owner's custom engine: over 550 t/s prompt reading on Qwen 3.8 27B at 32K depth, "about 2x the next closest engine".
  https://forum.level1techs.com/t/making-qwen-3-8-27b-fast-on-strix-halo-gfx1151/

## gpt-oss-120b

- Strix Halo (ROCm): 51.81 tok/s empty, 19.81 at 32K; prompt pp2048 1,008.28. DGX Spark: 48.51 empty, 34.46 at 32K; pp2048 1,608.25.
  https://forum.level1techs.com/t/one-spark-two-spark-red-strix-blue-arc/240937
- RTX 3090 + Ryzen 9 7950X + 64GB RAM, llama.cpp --n-cpu-moe 24: 29.40 tok/s on a short prompt (one owner's run).
  https://github.com/ollama/ollama/issues/11772
- RTX 5090 with the experts in system RAM (--n-cpu-moe 21): about 30 tok/s reported; "speed is set by RAM bandwidth, not the GPU".
  https://gpuwerk.com/blog/moe-cpu-offload-llama-cpp/
- Mac Studio M5 Max 128GB (oMLX): 79.7 at 1K, 41.4 at 32K.
  https://omlx.ai/benchmarks/d8dnhh1k

## Qwen 3.8 Flash Next (125B, 6B active)

- Strix Halo 128GB, one owner: 15-20 tok/s in llama.cpp after a fix; 28-38 (peak 38.5) with EngramHalo + MTP.
  https://sleepingrobots.com/dreams/engramhalo-qwen38-flash-next-strix-halo/
- RTX 3090 + 64GB DDR4, IQ3_XXS: llama.cpp 19.1; Strata 77.6 with drafting off, 118.9 as shipped; prompt reading 2,187 against 753.
  https://insiderllm.com/guides/strata-vs-llama-cpp-rtx-3090/
- Strata lists Strix Halo as supported hardware; no published Strix Flash Next figure found.
  https://github.com/Niko1221/Strata

## Power and noise

- Bosgame M5 (ServeTheHome, Aug 2026): realistic system maximum 160-170 W in performance mode; about 38 dBA in normal mode, about 45 in performance mode.
  https://www.servethehome.com/bosgame-m5-amd-ryzen-ai-max-395-128gb-ai-desktop-review/4/
- RTX 3090 rated 350 W, RTX 5090 rated 575 W (NVIDIA board power).

## Memory on Windows and Linux

- AMD: on Windows the 128GB Ryzen AI Max+ allows up to 96GB of dedicated graphics memory, enough for a 4-bit model of about 128B parameters.
  https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html
- AMD ROCm Strix Halo guide: raise the shared (TTM) limit with a kernel setting; keep the BIOS reservation small.
  https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html

## Viewer comment

- On our 7 Nov video (hnvZlLMSliQ): "hi, i have 4090 +32gb ddr4. is it worth to add 32gb ddr4 (same vendor sticks) for 250$?"

## Not checked

- Bosgame's US price is read from its USD sale page; its store geolocates to GBP from here.
- The Strix 27B figures are from a 64GB version of the chip; the 128GB part was not measured on that page.
- The 3090 and 5090 gpt-oss figures are single owners' runs on different hosts, not one controlled test.
- The 3090 prompt figure is flagged noisy by its own page; the Strix prompt figure is a slightly larger model (Qwen2.5 32B).
- The 350 W and 575 W board-power ratings are NVIDIA's published specs; their spec pages did not render headless today.
{% endraw %}
