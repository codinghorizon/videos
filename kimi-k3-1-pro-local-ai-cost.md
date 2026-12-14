---
layout: default
title: "What Would It Cost to Run Kimi K3.1 Pro Locally?"
permalink: /kimi-k3-1-pro-local-ai-cost/
date: 2026-12-14
---

# What Would It Cost to Run Kimi K3.1 Pro Locally?

{% raw %}
## Kimi K3.1 Pro
- 2.8T total, 104B active, 1,048,576 context, text+image, MXFP4 weights / MXFP8 activations: https://huggingface.co/moonshotai/Kimi-K3.1-Pro (README spec table)
- Files 1,561,355,732,732 bytes (usedStorage), params 2,780,110,363,392 (safetensors.total): https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro
- First commit 2026-11-02T04:13:51Z "Initial commit": https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro/commits/main
- Licence (MIT-style; s.2 MaaS >$20M revenue/12 months needs agreement; s.3 >100M MAU or >$20M monthly revenue must display name; s.4 internal use exempt from s.2-3): https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE
- Config: 93 layers, 69 KDA + 24 DSA/MLA layers, kv_lora_rank 512, qk_rope 64, 896 experts, 16 per token, routed_expert_hidden_size 3584, moe_intermediate_size 3072, vocab 163840, hidden 7168: https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/config.json
- quantization_config ignore list (BF16 kept): self_attn, shared_experts, dense mlp, router gate, routed_expert_up/down (latent projections), lm_head, vision tower: same config / api JSON

## Our maths
- Routed expert params: 3 x 3584 x 3072 = 33,030,144 per expert; x 896 x 92 MoE layers = 2,722,740,830,208 params; at MXFP4 4.25 bits = 1,446.5 GB.
- Non-routed: 2,780,110,363,392 - 2,722,740,830,208 = 57.37B params at BF16 = 114.7 GB. Sum 1,561.2 GB = file size (check).
- Per token: 16 x 33,030,144 x 92 = 48.62B routed at 4.25 bits = 25.8 GB; non-routed minus embedding (163840 x 7168 = 1.17B, one row read) minus vision (0.40B) = 55.8B x 2 bytes = 111.6 GB. Total 137.4 GB/token. Active = 48.6 + 55.8 = 104.4B (matches card's 104B).
- Naive: 104B x 4.25/8 = 55 GB.
- KV at 1M (BF16): 24 layers x 576 x 2 bytes = 27,648 B/token x 1,048,576 = 29.0 GB. MLX discussion: "Full 1,048,576 tokens fits (29 GB KV cache)" https://github.com/ml-explore/mlx/discussions/3939 ; SGLang ~18.9 KB/token (FP8): https://docs.sglang.io/cookbook/autoregressive/Moonshotai/Kimi-K3.1-Pro
- Ceilings (pipeline, one machine reads whole token): M5 Max 614/137.4 = 4.47 tok/s; M5 Ultra 1200/137.4 = 8.73; DGX Spark 273/137.4 = 1.99; EPYC 12ch DDR5-6400 614.4/137.4 = 4.47.
- 13 x $5,099 = $66,287 (13 x 128 = 1,664 GB vs 1,561 + 29 = 1,590 GB). 4 x $22,299 = $89,196. 16 x $8,532 = $136,512 (16 x $6,950 = $111,200).
- 5090s: 1,590/32 = 49.7 -> 50; 50 x $7,099.99 = $354,999.50; 50 x 575 W = 28.75 kW (= 19.2 x 1,500 W space heaters); 50/8 per server = 7 servers.
- RAM: 12 x 128 = 1,536 GB (25 GB short of 1,561); 16 x $5,849.99 = $93,599.84; 12 x 64GB x $2,899.99 = $34,799.88 holds the 592.7 GB file.
- PRO 6000: 8 x $16,499.99 = $131,999.92 + Supermicro AS-4125GS-TNRT $20,941.81 = $152,941.73.
- $/tok/s: Macs $66,287/4.47 = $14,834; PRO $152,941.73/113.06 = $1,353. Ratio 10.96.
- API value of PRO rig flat out: 113.06 x 86,400 x 365 = 3.565B tokens x $10/M = $35,654.60/yr. Power 8 x 456.5 W x 8,760 h = 31,992 kWh x $0.182 = $5,822.46. Payback $152,941.73 / ($35,654.60 - $5,822.46) = 5.13 years.
- Macs: 4.47 x 86,400 x 365 x $10/M = $1,409/yr; power 13 x 200 W x 8,760 h x $0.182 = $4,145/yr.
- API hour at 28 tok/s: 100,800 tokens x $10/M = $1.01.
- 3090 vs PRO rig: $152,941.73 / $1,900 = 80.5; 143.65 > 113.06. Qwen4 25 / Kimi 47 = 53%.
- Two-bit MLX 816.95 GB / 1,561 GB = 52% ("about half").

## Corrections after the red-team (2026-12-14)
- Memory sizes are GiB: a 128GB Mac or RDIMM holds 137.4 GB. KV at 1M per SGLang (MLA + indexer, ~18.9 KB/token) = 19.8 GB. Need = 1,561 + 20 = 1,581 GB.
- Macs: 13 x 137.4 = 1,786 GB (fewest by memory); layer-wise pipeline needs 14 ($71,386). Ceiling 4.47 kept. Power line dropped (only one Mac busy at a time in a pipeline). Payback on tokens alone: $66,287 / $1,409 = 47 years. $/tok/s = $66,287 / 4.47 = $14,829 ("about $14,800").
- RAM: 12 x 128GB = 1,649 GB holds 1,581 GB on a normal 12-slot board: 12 x $5,849.99 = $70,199.88 (> $66,287 Macs).
- Sparks: 12 x 137.4 = 1,649 GB -> simple stack of 12 = 12 x $6,950 = $83,400. 16-Spark thread: ~15 tok/s plain (v1/v2), 51 tok/s coding with speculative decoding ("nst 6 adaptive") in v3 (updated Dec 12; first posted Nov 26). 16 x $6,950 = $111,200; Newegg cheapest seller $8,532.
- 5090: 1,581 / 34.36 GB = 46 + overhead -> "about fifty". 575 W rated each (board power).
- PRO 6000 rig priced on the Workstation card used in the run: 8 x $16,399 = $131,192 + $20,941.81 = $152,133.81; / 113.06 = $1,345.60 per tok/s. 113.06 is the "3-seed Rust C1 decode" (coding). Sparks with drafts at list: $111,200 / 51 = $2,180. Macs / PRO = 11.0x.
- AA Kimi API speed now 29 tok/s: 113.06 / 29 = 3.9 ("about four times"); hour = 104,400 tokens x $10/M = $1.04.

## Hardware prices and specs
- Mac Studio M5 Max 18c/40c 128GB/512GB $5,099: https://www.apple.com/shop/buy-mac/mac-studio/m5-max-chip-18-core-cpu-40-core-gpu-128gb-memory-512gb-storage
- Mac Studio M5 Ultra 512GB/1TB $22,299: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-1tb-storage
- Bandwidth M5 Max (40c GPU) 614 GB/s, M5 Ultra 1.2 TB/s: https://www.apple.com/mac-studio/specs/ ; max power M5 Max 200 W: https://support.apple.com/en-us/102027
- DGX Spark: NVIDIA price $6,950 https://hwbusters.com/news/nvidia-dgx-spark-64gb-arrives-at-4999-as-the-128gb-model-jumps-to-6950/ ; cheapest for sale $8,532 https://www.newegg.com/p/N82E16883986001 ; 273 GB/s, up to 4 linked: https://www.nvidia.com/en-us/products/workstations/dgx-spark/
- RTX 5090: $1,999 launch https://nvidianews.nvidia.com/news/nvidia-blackwell-geforce-rtx-50-series-opens-new-world-of-ai-computer-graphics ; $7,099.99 sold by Newegg https://www.newegg.com/asus-tuf-gaming-tuf-rtx5090-32g-gaming-geforce-rtx-5090-32gb-graphics-card-triple-fans/p/N82E16814126752 ; 1,792 GB/s https://www.nvidia.com/en-us/geforce/graphics-cards/compare/ ; 575 W https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/
- EPYC 9005: 12 channels DDR5-6400, 614 GB/s: https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9355.html ; H13SSL-N 12 slots https://www.newegg.com/p/N82E16813183819
- 128GB DDR5-6400 RDIMM $5,849.99 sold by Newegg: https://www.newegg.com/p/N82E16820242918 ; 64GB $2,899.99: https://www.newegg.com/p/N82E16820242919
- RTX PRO 6000 Max-Q 96GB $16,499.99: https://www.newegg.com/p/N82E16814132105 ; Workstation $16,399: https://www.newegg.com/p/N82E16814132106 ; Max-Q 300 W https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/ ; Workstation 600 W https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/
- Supermicro AS-4125GS-TNRT from $20,941.81: https://store.supermicro.com/us_en/4u-gpu-superserver-amd-epyc-genoa-as-4125gs-tnrt.html
- Used RTX 3090 median $1,900: https://rigprice.com/gpu/rtx-3090/ ; used RTX 3060 12GB median $380: https://rigprice.com/gpu/rtx-3060-12gb/
- EIA 2026 residential 18.2 c/kWh: https://www.eia.gov/outlooks/steo/report/elec_coal_renew.php

## Runs
- 4x M3 Ultra 512GB, 2.35 bpw MLX 816.9 GB, tensor-parallel own engine (not published): 18.6 tok/s chat: https://huggingface.co/AinsleyMarkov/Kimi-K3.1-Pro-2bit-UVMAX
- 16x GB10 (DGX Spark class) Kimi K3.1 Pro, v3 posted 2026-12-12: 51 tok/s coding, ~30 tok/s prose, 524,288 context: https://forums.developer.nvidia.com/t/full-kimi-k3-1-running-on-16x-gb10-cluster/390316
- KLX-IQ1_S 592.7 GB, stock llama.cpp, AIME 2025 80.0%: https://huggingface.co/KarLexAI/Kimi-K3.1-Pro-GGUF
- 8x RTX PRO 6000 Blackwell Workstation, EXL3 2-bit (742.235 GiB = 797 GB), C1 decode 113.06 tok/s, 456.5 W mean per GPU: https://huggingface.co/local-inference-lab/Kimi-K3.1-Pro-EXL3-2bit
- Argonaut Labs: one 96GB RTX PRO 6000, 70-80 GiB RAM, four NVMe drives; ~2 tok/s short chat (1.97), 3.79 with Qwen drafter on predictable raw text, 5.55 on two cards; experimental port; sparse attention measured up to 16,384 tokens: https://argonautlabs.ai/research/kimi-k31-single-gpu.html
- Artificial Analysis: Kimi K3.1 Pro 47 (top open), 28 tok/s output, $2/$10: https://artificialanalysis.ai/models/kimi-k3-1-pro ; Claude Fable 5.2 Max 65: https://artificialanalysis.ai/leaderboards/models ; Qwen4 35B A3B 25: https://artificialanalysis.ai/models/qwen4-35b-a3b
- Kimi API $2 in / $10 out per M: https://platform.kimi.ai/docs/pricing/chat
- Strata: model list has no Kimi; Qwen4 Compact pack 11.49 GB for a 12 GiB card: https://github.com/Niko1221/Strata ; RTX 3090 Qwen4-35B-A3B UD-Q4_K_M 143.65 tok/s decode, "Speed only — no correctness checks": https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- REAP80 coding-pruned Kimi MLX: 179 of 896 experts kept, 300 GiB, q4 "noticeably degraded" (+53.7% ppl): https://huggingface.co/pipenetwork/Kimi-K3.1-Pro-REAP80-code-MLX-mxfp4-q4
- Viewer comment under "Local AI: Kimi K3 2.8T Parameters (1M Context)" (FScdAsv6XjI): "kimi k3 even at 4bit quantized is 1.5 terabytes what everyday consumer can even run that these days?"
{% endraw %}
