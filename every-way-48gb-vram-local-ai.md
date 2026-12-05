---
layout: default
title: "Every Way To Get 48GB VRAM For Local AI"
permalink: /every-way-48gb-vram-local-ai/
date: 2026-12-05
---

# Every Way To Get 48GB VRAM For Local AI

{% raw %}
Every figure on screen and in the voice, and where it comes from. Every page was opened on 2026-12-04.
Prices were checked on the day; PRICES.md holds each spoken price against its listing.
None of these figures is our own test. Each one is published by the source named. Where the script
says "by our maths" or "we worked out", the arithmetic is shown here.

## Prices (US listings, 2026-12-04)
- Tesla P40 24GB, used going rate $400 (cheapest $390, 9 listings); 250W, 347GB/s, passive cooling. https://rigprice.com/gpu/tesla-p40/
- Intel Arc Pro B60 24GB (ASRock B60 CT 24G, sold by Newegg): $999.99. https://www.newegg.com/p/pl?d=arc+pro+b60&N=4131&Order=1
  Board power 200W, 456GB/s: https://www.intel.com/content/www/us/en/products/sku/243916/intel-arc-pro-b60-graphics/specifications.html
- GMKtec EVO-X2 (Ryzen AI Max+ 395) 64GB + 1TB: $2,199.99 sale (regular $2,599.99). https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc
- RTX 5060 Ti 16GB (Gigabyte WindForce, sold by Newegg): $789.99. https://www.newegg.com/p/pl?d=rtx+5060+ti+16gb&N=100007709%204131&Order=1
  448GB/s: https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5060-family/
- Mac mini M5 Pro (15-core CPU, 16-core GPU), 64GB, 512GB: $2,699. https://www.apple.com/shop/buy-mac/mac-mini/m5-pro-chip-15-core-cpu-16-core-gpu-64gb-memory-512gb-storage
- RTX 3090 24GB used: 90-day average $1,720 over 307 listings, fair range $1,631-1,769, up 27.7% in 90 days. https://resaleprices.com/gpu/nvidia-rtx-3090
  RigPrice going rate $1,997; 350W, 936GB/s. https://rigprice.com/gpu/rtx-3090/
- Radeon AI Pro R9700 32GB: $1,999.99 (PowerColor, Gigabyte AI TOP). https://www.newegg.com/p/pl?d=radeon+ai+pro+r9700&N=4131&Order=1
- RTX 4090 48GB blower (rebuilt): $4,099.00, no NVIDIA warranty. https://millionminer.com/product/ai-hardware/nvidia-rtx-4090-48gb-blower
- GPU Lab 48GB upgrade of your own RTX 4090: $1,699; the original cooler does not come back (ShiftDelete, 2026-12-02). https://shiftdelete.net/en/gpu-lab-rtx-4090-48gb-vram-upgrade
- Radeon Pro W7900 48GB: $4,242.99. https://www.cdw.com/product/amd-radeon-pro-w7900-graphic-card-48-gb-gddr6-full-height/7724708
- RTX A6000 48GB used, going rate $4,699 (cheapest screened $4,300); 300W, 768GB/s. https://rigprice.com/gpu/rtx-a6000/
- RTX 5090 (MSI Gaming Trio OC, sold by Newegg): $6,999.99. https://www.newegg.com/p/pl?d=rtx+5090+32gb&N=100007709%204131&Order=1
- RTX 6000 Ada 48GB new: $9,770.00. https://www.newegg.com/pny-vcnrtx6000ada-pb/p/N82E16814133886
- AMD MI50 32GB: no live price on 2026-12-04 (eBay pages would not load). Last priced 2026-11-15 at $629.99: https://www.ebay.com/itm/960133609137

## Our maths: dollars per gigabyte
Price divided by 48GB (64GB for the R9700 pair; 48GB usable for the Mac and Strix Halo):
P40 pair 800/48 = $16.67; B60 pair 1,999.98/48 = $41.67; EVO-X2 2,199.99/48 = $45.83; three 5060 Ti 2,369.97/48 = $49.37;
Mac mini 2,699/48 = $56.23; R9700 pair 3,999.98/64 = $62.50; 3090 pair 3,440/48 = $71.67; 4090 48GB 4,099/48 = $85.40;
W7900 4,242.99/48 = $88.40; A6000 4,699/48 = $97.90; 5090 + 5060 Ti 7,789.98/48 = $162.29; RTX 6000 Ada 9,770/48 = $203.54.
Top over bottom: 9,770 / 800 = 12.21x.

## Usable memory
- Mac: macOS lets the GPU use about 75% of memory by default (48GB of 64GB); sysctl iogpu.wired_limit_mb raises it (55296 = 54GB) until restart.
  https://llmconfigurator.com/en/guides/troubleshooting/increase-metal-vram-limit-apple-silicon
- Strix Halo 64GB: up to 48GB dedicated graphics memory through Variable Graphics Memory; 256GB/s.
  https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html

## Our maths: the KV cache
- Llama 3.3 70B: 80 layers, 8 KV heads, head dim 128 (config.json, https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct/blob/main/config.json).
  FP16 cache per token = 2 (K and V) x 80 x 8 x 128 x 2 bytes = 327,680 bytes. At 131,072 tokens: 42,949,672,960 bytes = 42.95GB.
  Q4_K_M file 42.52GB (https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-GGUF). 42.52 + 42.95 = 85.47GB.
- Context on two 24GB 3090s: ComputingForGeeks measured 22,074 MiB per card with 8K context filled (tensor split).
  Spare = (24,576 - 22,074) x 2 = 5,004 MiB = 5,247,074,304 bytes; plus the 8,192 tokens already held (2,684,354,560 bytes)
  = 7,931,428,864 bytes of cache budget. At 327,680 bytes per token: about 24,200 tokens. At q8_0 (8.5 bits, 174,080 bytes per token): about 45,600.
- Qwen 3.8 27B: 64 layers, full attention every 4th (16 layers), 4 KV heads, head dim 256 (https://huggingface.co/Qwen/Qwen3.8-27B).
  2 x 16 x 4 x 256 x 2 = 65,536 bytes per token; x 131,072 = 8.59GB, a fifth of the 70B's 42.95GB. Q8_0 file 29GB (https://huggingface.co/unsloth/Qwen3.8-27B-GGUF).
- Qwen4-35B-A3B: 10 Qwen Sparse Attention layers with 2 KV heads of dim 256 (https://huggingface.co/Qwen/Qwen4-35B-A3B).
  2 x 10 x 2 x 256 x 2 = 20,480 bytes per token; x 131,072 = 2.68GB, plus the indexer key cache (about 0.34GB): about 3GB.
  UD-Q4_K_M 35.2GB (https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF; Unsloth: "Qwen4's Engram offloads to SSD").
  The n-gram (PLE) tables are 11.5GB (llamaperf report, https://llamaperf.com/model/qwen4).
- Prompt reading: Hardware Corner measured 512.63 tok/s prompt processing at 128K on two RTX 5060 Ti; 131,072 / 512.63 = 256 seconds, over four minutes.

## Published speeds (not ours)
- Hardware Corner, Qwen 3.8 27B Q4_K_S, llama.cpp, MTP off: 26GB used at 128K; RTX 3090 40.31 tok/s at 4K; RTX 5090 74.83 at 4K, 22.79 at 128K;
  two RTX 5060 Ti 15.55 at 128K. https://www.hardware-corner.net/qwen3-8-27b-hardware-tests/
- ComputingForGeeks, two RTX 3090 (host-set 290W cap), Llama 3.3 70B Q4_K_M: layer split 19.5 tok/s, tensor split 31.9, 29.9 with 8K filled. 31.9/19.5 = 1.64 (64% faster).
  https://computingforgeeks.com/build-dual-rtx-3090-llm/
- Level1Techs (Wendell), RTX 4090 48GB vs RTX A6000, vLLM: Qwen3.6-35B-A3B FP8 32.1 vs 37.2 tok/s; 40-45% faster on dense models up to 14B; "a real A6000 competitor".
  https://forum.level1techs.com/t/4090-48g-upgrade-vs-rtx-a6000-ampere-in-2026/253302
- llamaperf RTX A6000: Qwen4-35B-A3B UD-Q6_K_XL, q8_0 KV, full 1,048,576 context, engram in system RAM, 46.8GB VRAM; 49.9 tok/s at 139K. https://llamaperf.com/gpu/rtx-a6000-48gb
- llamaperf Qwen4: RTX 3090 + Strata, DFlash2, int8 KV, 262K configured: 203 tok/s at 249K, 22.8 GiB. A different RTX 3090 owner's stock llama.cpp run failed to load at 128K (KV OOM). Strix Halo 128GB median 61.0 tok/s. https://llamaperf.com/model/qwen4
- Strata added Qwen4-35B-A3B in 0.2.26: https://github.com/Niko1221/Strata
- llamaperf Arc Pro B60: two B60s, Qwen3.8 27B Q4_K_M, 131,072 context: 24.00 tok/s with MTP, 16.13 stock. https://llamaperf.com/gpu/intel-arc-pro-b60-24gb
- llamaperf M5 Pro 64GB: 18.5 tok/s llama.cpp UD-IQ4_XS; a different owner 77.3 tok/s in Splash with DFlash2 at an 88,535-token prompt. 77.3/18.5 = 4.18. https://llamaperf.com/gpu/m5-pro-64gb
- llamaperf W7900: one owner reports 100-104C junction on long prefills at a 241W cap. https://llamaperf.com/gpu/radeon-pro-w7900
- llamaperf RTX 6000 Ada: 45.4 tok/s Qwen3.8 27B. https://llamaperf.com/gpu/rtx-6000-ada
- llamaperf Llama 3.3 70B: Strix Halo 128GB 5.1 tok/s. https://llamaperf.com/model/llama-3-3-70b
- llamaperf Tesla P40: two P40 + Strata 0.2.17, Qwen3.8 Flash Next IQ3_S, 262,144 context: 43.30 tok/s. https://llamaperf.com/gpu/tesla-p40-24gb
- llamaperf MI50 32GB: Qwen3.8 27B Q8_0 22.8 tok/s (MI50 llama.cpp fork); a different owner needed a 140mm fan. https://llamaperf.com/gpu/amd-mi50-32gb
{% endraw %}
