---
layout: default
title: "Is a 2.74T Model Finally Possible on Local AI?"
permalink: /minimax-m4-2-74t-local-ai/
date: 2026-12-14
---

# Is a 2.74T Model Finally Possible on Local AI?

{% raw %}
We did not run MiniMax M4 (its weights are not public). Every speed below is someone else's
measurement or a bandwidth ceiling of ours ("our maths"), never a run.

## MiniMax M4: what it is, and whether it is out
- MiniMax-M4: "open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window"; Release Status: "We will release the weights soon."; repo created 2026-12-03: https://github.com/MiniMax-AI/MiniMax-M4 (README), GitHub API created_at 2026-12-03T07:05:26Z
- "To mitigate HBM capacity constraints across diverse hardware, we introduce MiniMax Sparse Attention 2 (MSA2) alongside MFlashKV, enabling runtime KV caches to be offloaded directly to SSDs without compromising latency": same README / tech report p.1
- Ascend 950DT: "higher throughput and lower latency than many smaller open-weight models running on GB300"; 950DT has 0.50x GB300's HBM capacity (144 vs 288 GB); 1,589 tps/chip at 100 tps/user: tech report p.1-2, https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf
- VentureBeat, Dec 3 2026: "optimized for non-Nvidia chips"; "the model weights and formal license file are not yet public"; X post "Open weights to follow"; Alibaba T-Head Zhenwu M890 too; API $0.80 in / $3.10 out / $0.05 cached, flat across 1M: https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come
- Weights after "internal and third-party safety evaluations", MiniMax "hopes to finish within the next few weeks" (Dec 7): https://letsdatascience.com/news/minimax-restricts-m4-cryptanalysis-access-and-delays-open-so-3d34fc47
- Dec 10: safety head Atum Li restricting "advanced cryptanalysis capabilities to 'qualified researchers and institutions'"; "the open-weight release it originally promised is delayed"; "gave no date for the weights": https://hwbusters.com/news/minimax-m4-weights-go-on-hold-as-the-lab-fences-off-its-codebreaking-skills-and-deepseek-weighs-the-same-move/
- Checked on the day (2026-12-14 05:30 UTC): huggingface.co/MiniMaxAI newest repo is MiniMax-H3-Image-PE (2026-11-08); https://huggingface.co/MiniMaxAI/MiniMax-M4 returns 401 (no such public repo); search "MiniMax-M4" finds only third-party distills (RoosterGroup 1B). https://huggingface.co/api/models?author=MiniMaxAI&sort=createdAt&direction=-1
- Artificial Analysis: released Dec 3 2026, Intelligence Index 47 (Max), output 78 tok/s, $0.80/$3.10, 1M context; FAQ "The model weights are not publicly available": https://artificialanalysis.ai/models/minimax-m4
- MiniMax pricing: MiniMax-M4 $0.80 / $3.10 / $0.05 cache read; M4-Highspeed $1.60 / $6.20: https://platform.minimax.io/docs/guides/pricing

## Architecture (tech report §4.2) and our maths
- Hidden 7,168; 68 layers, first four dense; 384 routed experts, top-4, plus one shared expert; expert FFN intermediate 5,120; attention: 128 query heads, a single KV head of dim 256; KV block 16 tokens; FP8 KV; 16-token block "exactly" one 4 KiB SSD page: tech report §4.2, §3.1
- Routed experts in block-scaled FP4; attention projections and shared-expert linears FP8: tech report §2 (quantization)
- Per routed expert: 3 x 7,168 x 5,120 = 110,100,480 params. Routed total: 384 x 64 x 110,100,480 = 2,705,829,396,480 (2.706T). Rest: 2.74T - 2.706T = about 34B.
- File estimate: 2.706T x 4.25/8 = 1,437.5 GB (+34 GB FP8) = 1,471 GB; at 4.5 bits 1,522 + 34 = 1,556 GB. "About one and a half terabytes" (1.47-1.56 TB).
- Per token: routed 4 x 64 x 110,100,480 = 28.19B x 4.25/8 = 14.97 GB; non-routed active 66 - 28.19 = 37.81B x 1 byte = 37.81 GB. Total 52.8 GB ("about fifty three gigabytes"). Naive 66B x 4/8 = 33 GB.
- KV at 1M: 68 layers x 256 bytes = 17,408 B per token; report's 1M = 1,048,576 tokens -> 18.25 GB; plus the indexer key cache (128 dims, 4x compressed, FP4: ~16 B/token/layer = ~1.1 KB/token) -> about 19.4 GB ("about nineteen gigabytes"; "about eighteen thousand bytes" a token).
- RTX 5090: 32 GiB = 34.36 GB; upper estimate 1,560 + 19.4 = 1,579 GB = 46 cards with no working space -> "about forty eight"; 48 x $7,099.99 = $340,799.52 ("$340,800"); 48 x 575 W = 27.6 kW = 18.4 x 1,500 W heaters. $340,800 / $66,897 = 5.1x.
- Agent task (AA): M4 31.9 min x 3.44 = 109.7 min (1 h 50) if all writing; Kimi 42.2 min x 29 / 8.73 = 140 min (2 h 20).
- Red-team 2026-12-14 corrections: Atum Li quote not dated (reported Dec 7-10); "and institutions"; "if the files land"; 64 expert layers (first 4 dense); EPYC 614 GB/s needs DDR5-6400 (OEM-enabled; 576 at DDR5-6000); RigPrice $1,900 is asking price; Qwen4 35B 25 is Xhigh; MFlashKV needs Linux + Hopper-class or Ascend 950.
- Ceilings (one token's read / bandwidth): M5 Ultra 1,200 / 52.8 = 22.7 tok/s; EPYC 12ch DDR5-6400 614.4 / 52.8 = 11.6; SSD 14.8 GB/s / 14.97 GB (every routed expert off the drive) = 0.99.
- Kimi K3.1 Pro on the same Mac: 1,200 / 137.4 = 8.73 (kimi-k3-1-pro-local-ai-cost, red-teamed 2026-12-14). 22.7 / 8.73 = 2.6.
- Three 512GB (GiB) Macs = 3 x 549.8 = 1,649 GB > 1,556 + 17.4 = 1,573 GB. 3 x $22,299 = $66,897.
- RAM server: 12 x 128GB = 1,649 GB; 12 x $5,849.99 = $70,199.88.
- Payback, Macs flat out at the ceiling: 22.7 x 31,536,000 = 715.9M tokens x $3.10/M = $2,219.19 a year; $66,897 / $2,219.19 = 30.1 years.
- $66,897 / $3.10 per M = 21,579M = 21.58 billion output tokens. At 78 tok/s: 21.58e9 / 78 = 276.7M s = 8.77 years nonstop.
- One hour of API output at 78 tok/s: 280,800 tokens x $3.10/M = $0.87.

## MFlashKV (the SSD trick)
- "MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD"; target module "takes exclusive control of the selected NVMe controller"; "Linux loses block-device access to those namespaces"; CUDA local needs "Linux x86-64, Hopper or newer GPU"; open-sourced 2026-12-06: https://github.com/MiniMax-AI/MFlashKV
- SSD-backed: "complete histories reside on local or remote SSDs, while HBM holds active sessions' compressed indices ..." tech report §3.3

## Hardware (prices checked 2026-12-14)
- Mac Studio M5 Ultra 512GB/1TB $22,299: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-1tb-storage ; 1.2 TB/s: https://www.apple.com/mac-studio/specs/
- 128GB DDR5-6400 RDIMM $5,849.99 sold by Newegg: https://www.newegg.com/p/N82E16820242918 ; EPYC 9005 12 channels DDR5-6400, 614 GB/s: https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9355.html
- Samsung 9100 PRO 4TB: 14,800 MB/s read (spec; out of stock at Samsung $1,359.99 today, so no price is said): https://www.samsung.com/us/computing/memory-storage/solid-state-drives/9100-pro-4tb-ssd-nvme-m-2-mz-vap4t0b-am
- Used RTX 3090 $1,900 (RigPrice going rate): https://rigprice.com/gpu/rtx-3090/

## Kimi K3.1 Pro and Amazon Ergo
- Kimi K3.1 Pro 2.8T, 104B active, 1,561,355,732,732 bytes, created 2026-11-02: https://huggingface.co/moonshotai/Kimi-K3.1-Pro (API usedStorage)
- 4x M3 Ultra 512GB, 2.35 bpw MLX, own unreleased engine: 18.6 tok/s: https://huggingface.co/AinsleyMarkov/Kimi-K3.1-Pro-2bit-UVMAX
- Kimi API $2 / $10: https://platform.kimi.ai/docs/pricing/chat ; AA index 47, 29 tok/s: https://artificialanalysis.ai/models/kimi-k3-1-pro
- Amazon Ergo 1.1T (1,105,550,933,760), 55B active, usedStorage 626,100,459,794 bytes: https://huggingface.co/Amazon-FMR/Ergo ; AA index 38, 333 tok/s, $1 / $3: https://artificialanalysis.ai/models/amazon-ergo
- Ergo 2-bit GGUF 368 GB streams experts off the SSD; Strix Halo 128GB 1.02 tok/s, M5 Max 1.66, DGX Spark 1.60 (short prompts): https://github.com/antirez/ds4/tree/ergo
- Two 512GB Macs for Ergo: 2 x 549.8 = 1,099.5 GB > 626 GB; 2 x $22,299 = $44,598.

## Strata
- Strata model list: Qwen4-35B-A3B, Qwen3.8-Flash-Next, Tencent Hy4-Flash, Qwen3.6-35B-A3B, Inkling 2 Mini; no MiniMax: https://github.com/Niko1221/Strata
- RTX 3090, Qwen4-35B-A3B UD-Q4_K_M, 143.65 tok/s decode ("Speed only"): https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- Qwen4 35B A3B AA index 25: https://artificialanalysis.ai/models/qwen4-35b-a3b

## Viewer comment
- Under "Local AI: Kimi K3 2.8T Parameters (1M Context)" (FScdAsv6XjI): "kimi k3 even at 4bit quantized is 1.5 terabytes what everyday consumer can even run that these days?"
{% endraw %}
