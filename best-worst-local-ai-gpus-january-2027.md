---
layout: default
title: "The Best And Worst Local AI GPUs (January 2027)"
permalink: /best-worst-local-ai-gpus-january-2027/
date: 2026-12-24
---

# The Best And Worst Local AI GPUs (January 2027)

{% raw %}
Every figure in the video, with the page it comes from. Prices were read on 24 December 2026, before CES 2027 opened.
Speeds are other people's published runs. We did not test any of these cards.

## Prices, read 24 December 2026

- **$7,000**, RTX 5090 32GB, cheapest new: $6,999.99 https://www.newegg.com/p/pl?d=geforce+rtx+5090&N=4131&Order=1
- **$16,000**, RTX PRO 6000 Blackwell 96GB Max-Q, cheapest new (show $16,300 on screen): $16,299.99 https://www.newegg.com/p/pl?d=rtx+pro+6000+blackwell+96gb&N=4131&Order=1
- **$300**, the first budget, a round limit: 300
- **$275**, used Tesla P100 16GB, starts at: $275 https://gpudojo.com/tesla-p100
- **$17**, P100 dollars per GB: our arithmetic, 275 / 16
- **$80**, P100 lowest listing on 4 September 2026: $79.97 https://gpudojo.com/tesla-p100
- **$295**, used RTX 3060 8GB, starts at: $295 https://gpudojo.com/rtx-3060
- **$344**, used RTX 3060 12GB, starts at: $344 https://gpudojo.com/rtx-3060-12gb
- **$49**, used 12GB over used 8GB: our arithmetic, 344 - 295
- **$60**, used Tesla K80, starts at: $60 https://gpudojo.com/tesla-k80
- **$60**, new RTX 3060 12GB, cheaper than 14 October 2026: our arithmetic, 459.99 - 399.99
- **$400**, RTX 3060 12GB Gigabyte Windforce OC, new: $399.99 https://www.newegg.com/p/N82E16814932658
- **$390**, used RTX 3060 12GB, going rate: $390 https://rigprice.com/gpu/rtx-3060-12gb/
- **$10**, new 3060 over the typical used one: our arithmetic, 399.99 - 390
- **$33**, RTX 3060 12GB dollars per GB: our arithmetic, 399.99 / 12
- **$472**, used Tesla P40 24GB, going rate: $472 https://rigprice.com/gpu/tesla-p40/
- **$500**, RTX 5060 8GB, cheapest new: $499.99 https://www.newegg.com/p/pl?d=rtx+5060+8gb&N=4131&Order=1
- **$500**, used RTX 3090 over used RX 7900 XTX: our arithmetic, 1899 - 1400
- **$500**, RTX 5070 over RTX 3060 12GB: our arithmetic, 909.99 - 399.99
- **$500**, RTX 5080 over used RX 7900 XTX: our arithmetic, 1899.99 - 1400
- **$100**, RTX 5060 over new RTX 3060 12GB: our arithmetic, 499.99 - 399.99
- **$62.50**, RTX 5060 dollars per GB: our arithmetic, 499.99 / 8
- **$1,400**, used RX 7900 XTX 24GB, going rate: $1,400 https://rigprice.com/gpu/rx-7900-xtx/
- **$58**, RX 7900 XTX dollars per GB: our arithmetic, 1400 / 24
- **$1,900**, used RTX 3090 24GB, going rate: $1,899 https://rigprice.com/gpu/rtx-3090/
- **$1,900**, RTX 5080 16GB, cheapest new: $1,899.99 https://www.newegg.com/p/pl?d=geforce+rtx+5080+graphics+card&N=4131&Order=1
- **$959**, Intel Arc Pro B60 24GB, new: $959 https://www.newegg.com/p/pl?d=arc+pro+b60+24gb&N=4131&Order=1
- **$960**, used Tesla V100 32GB, starts at: $960 https://gpudojo.com/tesla-v100
- **$910**, RTX 5070 12GB, cheapest new: $909.99 https://www.newegg.com/p/pl?d=geforce+rtx+5070+12gb&N=4131&Order=1
- **$1,450**, RTX 5070 Ti 16GB, cheapest new: $1,449.99 https://www.newegg.com/p/pl?d=geforce+rtx+5070+ti&N=4131&Order=1
- **$830**, RTX 5060 Ti 16GB, cheapest new: $829.99 https://www.newegg.com/p/pl?d=rtx+5060+ti+16gb&N=4131&Order=1
- **$600**, RTX 5070 Ti over RTX 5060 Ti 16GB ("about"): our arithmetic, 1449.99 - 829.99
- **$1,500**, the third budget, a round limit: 1500
- **$2,000**, Radeon AI PRO R9700 32GB, cheapest new: $1,999.99 https://www.newegg.com/p/pl?d=radeon+ai+pro+r9700&N=4131&Order=1
- **$180**, R9700 over Arc Pro B70: our arithmetic, 1999.99 - 1819.99
- **$1,820**, Intel Arc Pro B70 32GB, new: $1,819.99 https://www.newegg.com/p/pl?d=arc+pro+b70+32gb&N=4131&Order=1
- **$219**, RTX 5090 dollars per GB, new: our arithmetic, 6999.99 / 32
- **$203**, RTX 5090 dollars per GB, cheapest used: our arithmetic, 6500 / 32
- **$170**, RTX PRO 6000 dollars per GB: our arithmetic, 16299.99 / 96
- **$1,000**, one RTX 5090 less three R9700s: our arithmetic, 6999.99 - 3 * 1999.99
- **$5,000**, RTX 5090 on eBay in October 2026, one listing: $4,920.99 https://www.ebay.com/itm/800402829841
- **$6,500**, RTX 5090 on eBay, cheapest used: $6,500 https://gpudojo.com/rtx-5090
- **$27**, RTX 5090 dollars per token a second (Vulkan board): our arithmetic, 6999.99 / 263.63
- **$5**, RTX 3060 12GB dollars per token a second (Vulkan board): our arithmetic, 399.99 / 75.94

## The matched speeds (llama.cpp scoreboards, Llama 2 7B Q4_0 on every card)

Vulkan board: https://github.com/ggml-org/llama.cpp/discussions/10879

| card | reading, tok/s | writing, tok/s |
|---|---|---|
| RTX 5090 | 10381.64 | 263.63 |
| RTX 5080 | 7444.99 | 185.10 |
| RX 7900 XTX | 3726.99 | 182.63 |
| RTX 3090 | 4666.15 | 164.05 |
| Radeon AI PRO R9700 | 5609.82 | 145.67 |
| RTX 5070 Ti | 6213.63 | 135.63 |
| Arc Pro B70 | 4724.21 | 113.59 |
| RTX 3060 12GB | 1815.70 | 75.94 |
| Arc Pro B60 | 729.87 | 65.25 |
| Tesla P100 | 678.14 | 63.16 |
| Tesla P40 | 488.06 | 59.36 |
| Tesla K80 | 89.46 | 9.39 |

CUDA board, used only for RTX 5070 against RTX 3060 (the 5070 has no Vulkan row):
https://github.com/ggml-org/llama.cpp/discussions/15013

| card | reading, tok/s | writing, tok/s |
|---|---|---|
| RTX 5070 | 5184.75 | 127.54 |
| RTX 3060 12GB | 2137.50 | 75.57 |
| Tesla K80 | 133.14 | 13.80 |

## Strata's Qwen 4 35B packs

- Compact 11.49 GB (12 GiB cards), Balanced 22.64 GB (24 GiB), Ultra 28.08 GB (32 GiB): https://github.com/Niko1221/Strata

## Single owner runs on Qwen 4 35B (never ranked against each other)

- RTX 3060 12GB range, "ten to more than a hundred": 7 to 10 tok/s (16 Dec 2026, Q4_K_XL, 32GB RAM) up to 104.3 tok/s: https://llamaperf.com/gpu/rtx-3060-12gb?page=2
- Tesla P100, 100 tok/s; RTX 3060 12GB, 104.3 tok/s; RTX 5060 8GB, 20 to 25 tok/s (llamaperf, links below).

## Every source

- RTX 5090 32GB, cheapest new $6,999.99 (Newegg, December 24, 2026): https://www.newegg.com/p/pl?d=geforce+rtx+5090&N=4131&Order=1
- RTX PRO 6000 Blackwell 96GB Max-Q, cheapest new $16,299.99 (Newegg): https://www.newegg.com/p/pl?d=rtx+pro+6000+blackwell+96gb&N=4131&Order=1
- Used Tesla P100 16GB from $275, and $79.97 on September 4, 732 GB/s, 250W (GPUDojo, December 23, 2026): https://gpudojo.com/tesla-p100
- Tesla P100 PCIe product brief (NVIDIA): https://images.nvidia.com/content/tesla/pdf/NV-tesla-p100-pcie-PB-08248-001-v01.pdf
- Qwen 4 35B at 100 tok/s on one Tesla P100, one owner (llamaperf): https://llamaperf.com/gpu/tesla-p100-16gb
- Used RTX 3060 8GB from $295, 240 GB/s (GPUDojo): https://gpudojo.com/rtx-3060
- Used RTX 3060 12GB from $344, 360 GB/s, 170W (GPUDojo): https://gpudojo.com/rtx-3060-12gb
- Used Tesla K80 from $60, two 12GB GPUs on one board (GPUDojo): https://gpudojo.com/tesla-k80
- RTX 3060 12GB, Gigabyte Windforce OC, $399.99 new (Newegg): https://www.newegg.com/p/N82E16814932658
- Used RTX 3060 12GB, going rate $390 (RigPrice): https://rigprice.com/gpu/rtx-3060-12gb/
- Qwen 4 35B at 104.3 tok/s on an RTX 3060 12GB, one owner (llamaperf): https://llamaperf.com/gpu/rtx-3060-12gb
- Used Tesla P40 24GB, going rate $472 (RigPrice): https://rigprice.com/gpu/tesla-p40/
- RTX 5060 8GB, cheapest new $499.99 (Newegg): https://www.newegg.com/p/pl?d=rtx+5060+8gb&N=4131&Order=1
- Qwen 4 35B at 20 to 25 tok/s on an RTX 5060 8GB, one owner (llamaperf): https://llamaperf.com/gpu/rtx-5060-8gb
- Used RX 7900 XTX 24GB, going rate $1,400, 960 GB/s, 355W (RigPrice): https://rigprice.com/gpu/rx-7900-xtx/
- Used RTX 3090 24GB, going rate $1,899 (RigPrice): https://rigprice.com/gpu/rtx-3090/
- Intel Arc Pro B60 24GB, $959 new (Newegg): https://www.newegg.com/p/pl?d=arc+pro+b60+24gb&N=4131&Order=1
- Used Tesla V100 32GB from $960 on eBay (GPUDojo): https://gpudojo.com/tesla-v100
- RTX 5070 12GB, cheapest new $909.99 (Newegg): https://www.newegg.com/p/pl?d=geforce+rtx+5070+12gb&N=4131&Order=1
- RTX 5070 Ti 16GB, cheapest new $1,449.99 (Newegg): https://www.newegg.com/p/pl?d=geforce+rtx+5070+ti&N=4131&Order=1
- RTX 5060 Ti 16GB, cheapest new $829.99 (Newegg): https://www.newegg.com/p/pl?d=rtx+5060+ti+16gb&N=4131&Order=1
- Radeon AI PRO R9700 32GB, cheapest new $1,999.99 (Newegg): https://www.newegg.com/p/pl?d=radeon+ai+pro+r9700&N=4131&Order=1
- Radeon AI PRO R9700, 300W and 640 GB/s: https://tech.yahoo.com/computing/articles/amd-launches-radeon-ai-pro-030000324.html
- Intel Arc Pro B70 32GB, ASRock, $1,819.99 new (Newegg): https://www.newegg.com/p/pl?d=arc+pro+b70+32gb&N=4131&Order=1
- RTX 5080 16GB, ASUS Prime, cheapest new $1,899.99 (Newegg): https://www.newegg.com/p/pl?d=geforce+rtx+5080+graphics+card&N=4131&Order=1
- The same RTX 3060 12GB at $459.99 on October 14, 2026 (Newegg): https://www.newegg.com/p/N82E16814932658
- RTX 5090 eBay listing at $4,920.99 (our October 2026 list): https://www.ebay.com/itm/800402829841
- RTX 5090 today, used from $6,500 on eBay ($203.13 per GB), 575W (GPUDojo, December 23, 2026): https://gpudojo.com/rtx-5090
- RTX 5080, 960 GB/s (GPUDojo): https://gpudojo.com/rtx-5080
- llama.cpp Vulkan scoreboard, Llama 2 7B Q4_0: https://github.com/ggml-org/llama.cpp/discussions/10879
- llama.cpp CUDA scoreboard, Llama 2 7B Q4_0 (RTX 5070 against RTX 3060, and the K80): https://github.com/ggml-org/llama.cpp/discussions/15013
- Strata, supported cards and Qwen 4 35B pack sizes: https://github.com/Niko1221/Strata
- Strata on older GPUs (P100, P40, V100, MI50): https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md
- Strata on AMD, tested cards and the MI50 build: https://github.com/Niko1221/Strata/blob/main/docs/AMD_HIP.md
- Strata on Intel Arc, no draft layer yet: https://github.com/Niko1221/Strata/blob/main/docs/INTEL_ARC.md
- CUDA 13 release notes, Maxwell, Pascal and Volta removed: https://docs.nvidia.com/cuda/archive/13.0.3/cuda-toolkit-release-notes/index.html
- CES 2027, January 6 to 9: https://www.ces.tech/
- ASUS ROG event on January 5 with no chip named, the RTX 60 rumor and the RDNA 5 leak: https://tech-insider.org/ces-2027-gaming-hardware-asus-rog-jan-5-zero-gpu-models-named/
- 24GB RTX 5080 reportedly shelved: https://www.guru3d.com/story/nvidia-reportedly-shelves-the-geforce-rtx-5080-24gb/

## Preflight recheck, 24 December 2026

- Strata v0.2.41, published 2026-12-23 20:07 UTC, is still the newest release. docs/OLDER_GPUS.md last changed 2026-11-17.
{% endraw %}
