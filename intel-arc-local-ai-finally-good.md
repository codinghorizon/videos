---
layout: default
title: "Intel Arc For Local AI: Is It Finally Good?"
permalink: /intel-arc-local-ai-finally-good/
date: 2026-11-30
---

# Intel Arc For Local AI: Is It Finally Good?

{% raw %}
Every figure the video states or shows, with where it comes from. Pages read 29-30 November 2026.
Prices, with every listing and formula, are in PRICES.md beside this file.

## Prices (summary; full table in PRICES.md)

- Arc Pro B60 24GB: cheapest new $959 (GUNNIR, ships from China); US seller $999.99 (ASRock). Newegg, lowest first, in stock.
  https://www.newegg.com/p/pl?d=arc+pro+b60&N=4131&Order=1
- Arc B580 12GB: cheapest new $599.99 (ASRock Challenger); launch MSRP $249.
  https://www.newegg.com/p/pl?d=intel+arc+b580+12gb&N=4131&Order=1
- Arc Pro B50 16GB: $599.99 Cyber Monday sale, regular $699.99.
  https://www.newegg.com/p/pl?d=arc+pro+b50&N=4131&Order=1
- RTX 3060 12GB: $413.99 Cyber Monday sale, regular $491.99.
  https://www.newegg.com/p/pl?d=rtx+3060+12gb&N=4131&Order=1
- RTX 5060 Ti 16GB $819.99; RX 9060 XT 16GB $729.99; RX 7900 XTX refurbished $1,449.99 (Newegg, lowest first).
- Used RTX 3090: $1,715 eBay average (293 listings); used Arc A770 16GB: $359 average (17 listings).
  https://resaleprices.com/gpu/nvidia-rtx-3090 · https://resaleprices.com/gpu/intel-arc-a770-16gb
- Arc Pro B60 Dual 48GB: cheapest tracked live listing $3,074 this week; 12-month median $2,049; reported launch price about $1,200.
  https://gpuprix.com/us/gpus/arc-pro-b60-dual-48gb · https://videocardz.com/newz/maxsun-arc-pro-b60-dual-with-48gb-memory-reportedly-starts-shipping-next-week-priced-at-1200
- MSI Prestige 16 AI+ (Core Ultra X7 358H, 32GB): $1,594.
  https://www.newegg.com/p/pl?d=core+ultra+x7+358h+32gb+laptop&N=4131&Order=1

## Specs

- Arc Pro B60: 24 GB GDDR6, 192-bit, 456 GB/s.
  https://www.intel.com/content/www/us/en/products/sku/243916/intel-arc-pro-b60-graphics/specifications.html
- Arc Pro B50: 16 GB GDDR6, 128-bit, 14 Gbps, 224 GB/s (under half the B60's).
  https://www.intel.com/content/www/us/en/products/sku/242615/intel-arc-pro-b50-graphics/specifications.html
- RTX 3090: 936 GB/s, more than twice the B60's.

## Small-model speeds (llama-bench, Llama 2 7B Q4_0, tg128)

- B580 SYCL FA on: 80.02 t/s. B60 SYCL: 84.32; B60 Vulkan, same owner and host: 68.06 (SYCL 24% faster). A770 (fixed 2000 MHz GT clock, PCIe 3.0 x4, not a stock card) SYCL 73.66 vs Vulkan 46.90 (57%).
  https://github.com/ggml-org/llama.cpp/discussions/23313 · https://github.com/ggml-org/llama.cpp/discussions/10879
- CUDA: RTX 3060 76.92, RTX 5060 Ti 93.46, RTX 3090 161.89.
  https://github.com/ggml-org/llama.cpp/discussions/15013
- RX 9060 XT Vulkan FA on: 74.01.
  https://github.com/ggml-org/llama.cpp/discussions/10879

## gpt-oss-20b on the B60

- 30.88 to 77.49 t/s with PR #29809 (SYCL MXFP4 MoE), merged 10 October 2026 (2.51x).
  https://github.com/ggml-org/llama.cpp/pull/29809

## Qwen 3.8 27B

- Q4_K_M file about 17 GB.
- B60 SYCL Q4_K_M llama-bench: 20.82 t/s (discussion #23313). RX 9060 XT UD-IQ4_XS: 20.1 (discussion #10879).
- RTX 5060 Ti 3-bit median 28.8 (llamaperf). B60 with a draft model (DFlash2, Vulkan): 53.3.
  https://llamaperf.com/gpu/intel-arc-pro-b60-24gb · https://llamaperf.com/gpu/rtx-5060-ti-16gb
- B390 iGPU: Vulkan 5.89, SYCL 6.06 t/s.
  https://grigio.org/llama-cpp-1-0-qwen3-8-27b-vulkan-vs-sycl-on-intel-arc-b390/
- B60 under WSL2 segfaulted in llama.cpp; native Windows build ran (llamaperf).

## Big MoE with Strata

- Qwen 3.8 Flash Next: 125B total, 6B active.
- RTX 3060 12GB + 64GB RAM, Strata 0.1.41 on Windows: 45.5 t/s IQ2_XS at 4,096 tokens (MTP on).
  https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-10-09-community-rtx-3060-0141/README.md
- 2x B60 (64GB RAM), Strata SYCL on Linux: Flash Next IQ2_XS 58.6-61.3 t/s, all experts in VRAM. Intel has no Windows path; MTP is not built for Intel cards. B390 (X9 388H, 62 GiB): 26.3 t/s decode on a big MoE at 3 bit (Swift 1.5 IQ3_XXS).
  https://github.com/Niko1221/Strata/blob/main/docs/INTEL_ARC.md
- B390 Qwen 3.8 35B-A3B: 30.47 t/s, llama.cpp Vulkan underneath.
  https://grigio.org/strata-vulkan-native-expert-streaming-vs-llama-cpp-vulkan-on-an-intel-arc-b390-igpu/

## Software

- llama.cpp releases ship win-sycl, ubuntu-sycl, win-openvino and ubuntu-openvino builds; OpenVINO backend merged March 2026 (#15307).
  https://github.com/ggml-org/llama.cpp/releases
- Ollama: Vulkan enabled by default when the backend is installed.
  https://docs.ollama.com/gpu
- OpenVINO 2026.4 (16 Sep 2026): "Added support for the Qwen3.8-27B model."
  https://docs.openvino.ai/releasenotes
- IPEX-LLM archived 28 January 2026, no longer developed or supported.
  https://github.com/intel/ipex-llm
- LM Studio: no SYCL runtime (feature request open); a March 2026 comment reports 0.4.6 crashing on Vulkan on a B580.
  https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/171

## Arithmetic used on screen

- 959 / 24 = $39.96/GB; 599.99 / 16 = $37.50/GB; 359 / 16 = $22.44/GB; 1715 - 959 = $756; 599.99 - 413.99 = $186; 599.99 / 249 = 2.41x.
- 1918 / 58.6 = $32.73 per t/s; 413.99 / 45.5 = $9.10 per t/s; 32.73 / 9.10 = 3.60x.

## Not checked

- Strata's 3060 and 2x B60 runs are community reports, not same-model same-settings pairs (the 3060 used MTP).
- The 27B comparison mixes llama-bench runs (B60, 9060 XT) and a llamaperf median (5060 Ti, 3-bit).
{% endraw %}
