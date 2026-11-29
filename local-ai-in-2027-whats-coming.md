---
layout: default
title: "Local AI In 2027: What's Coming"
permalink: /local-ai-in-2027-whats-coming/
date: 2026-11-29
---

# Local AI In 2027: What's Coming

{% raw %}
Every figure the narration says, with the page it comes from. Pages read 2026-11-29; prices read the
same day on Newegg US (new items, sorted by lowest price). Nothing here was run by us. Rumours and
estimates are labelled.

## Models shrinking

- Bonsai 2.5 27B (base Qwen3.8-27B): GGUF PTQ1_0 5.93 GB; "fits in 5.93 GB instead of ~54 GB at FP16,
  matches the FP16 model on agentic tool calling, and keeps 90% of its agentic coding score"; about 1.7
  bits per weight; "replaces Ternary Bonsai 2 27B". https://docs.prismml.com/models/bonsai-27b.md
- Ternary Bonsai 2 27B (Sept 2026, base Qwen3.8-27B): F16 53.8 GB; "98.2% of FP16 intelligence retained:
  84.78 average across 14 thinking-mode benchmarks" (FP16 86.32); ternary {-1, 0, +1} with FP16
  group-wise scaling (g128). PTQ1_0 and PQ2_0 need PrismML's llama.cpp kernels ("Stock llama.cpp rejects
  them as unknown types"); "a Q2_0 packing (2.25 bits/weight, 7.63 GB) runs in mainline llama.cpp from
  release b11556 onward, no fork needed". https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf
- Ternary Bonsai 27B (July 2026, base Qwen3.6-27B): 80.49 vs 85.07 over 15 benchmarks, 94.6%. The two
  generations use different parent models and benchmark sets (15 vs 14), as the narration says.
  https://huggingface.co/prism-ml/Ternary-Bonsai-27B-gguf
- Gap to full model: 100 - 94.6 = 5.4 points; 100 - 98.2 = 1.8 points; 1.8 / 5.4 = 0.33 (shrank by about
  two thirds).
- Largest gaming card memory: RTX 5090, 32GB (53.8 GB file is larger).
  https://www.tomshardware.com/pc-components/gpus/nvidia-announces-rtx-50-series-at-up-to-usd1-999

## Expert offload and speed

- GPT-OSS-120B on an 8GB RTX PRO 2000 "works today via --cpu-moe"; author's Python proof-of-concept cache:
  steady state 12-14 tok/s; "Pure CPU offload with no cache on the same hardware: ~0.5-1 tok/s". Issue
  opened 19 Mar 2026. https://github.com/ggml-org/llama.cpp/issues/20757
- gpt-oss-120b: 117B total, 5.1B active. https://huggingface.co/openai/gpt-oss-120b
- Strata: "Free, open source"; model packs paired with GPU and RAM sizes; v0.2.23 released 27 Nov 2026.
  https://github.com/Niko1221/Strata
- Strata, Qwen3.8 Flash Next IQ3_S on RTX 5060 Ti 16GB (community run, 2026-10-06): 56.6 tok/s at 4,096
  prompt tokens, 57.2 at 128,000; whole-system memory in use (MemTotal - MemAvailable) peaked at 55.26 GiB
  = 59.3 GB. https://github.com/Niko1221/Strata/tree/main/docs/bench-results/2026-10-06-community-rtx-5060ti
- InsiderLLM, RTX 3060 12GB, ISTA-DASLab Qwen3.8 Flash Next Coder IQ1_M (256 of 512 experts per layer), at
  4,096 tokens: Strata as shipped 30.2 tok/s, Strata with drafting off 21.1, llama.cpp 9.1.
  https://insiderllm.com/guides/strata-vs-llama-cpp-rtx-3060/
- MTP: Qwen3.8 27B on RTX 5090, 242.6 tok/s (one owner's report, Shifter engine, SQ4, MTP3); median of
  plain 4-bit runs for that model and card 80.0. Different engine and weights: not a matched test, as the
  narration says. https://llamaperf.com/model/qwen3-8-27b
- Qwen3.8 Flash Next scores 28 on the AA index. https://artificialanalysis.ai/models/qwen3-8-flash-next

## Prices (Newegg US, 2026-11-29)

- RTX 5060 8GB $439.99, ZOTAC AMP, Cyber Monday deal (was $519.99); list $299:
  https://www.newegg.com/p/pl?d=rtx+5060+8gb&N=100007709&Order=1 ·
  https://nvidianews.nvidia.com/news/nvidia-blackwell-geforce-rtx-arrives-for-every-gamer-starting-at-299
- RTX 5060 Ti 16GB $819.99, MSI Ventus 3X OC (was $900.99):
  https://www.newegg.com/p/pl?d=rtx+5060+ti+16gb&N=100007709&Order=1
- RTX 5090 $6,499.99, GIGABYTE Gaming OC, deal (was $6,599.99); list $1,999:
  https://www.newegg.com/p/pl?d=rtx+5090+graphics+card&N=100007709%204131&Order=1 ·
  https://www.tomshardware.com/pc-components/gpus/nvidia-announces-rtx-50-series-at-up-to-usd1-999
- 64GB DDR5 kit $989.99, Corsair CMK64GX5M2D6000Z40 (was $1,039.99):
  https://www.newegg.com/p/pl?d=ddr5+64gb+2x32gb+desktop+memory&N=100007611&Order=1
- Crucial Pro 32GB DDR5-6000: "reduced from $119 to just $90" on Prime Day 2025; "One year later, that very
  same kit now costs $459" (Tom's Hardware):
  https://www.tomshardware.com/pc-components/ram/one-year-into-the-ai-induced-ram-apocalypse-how-much-does-memory-actually-cost-and-is-there-hope-for-a-more-affordable-future

## Forecasts and roadmaps

- TrendForce note of 27 Nov 2026 (conventional DRAM): increases fade through 2027, declines "beginning in
  1Q28"; bear case "begin declining in 4Q27". GPU prices are our inference from shared memory supply, said
  as "I don't expect".
  https://hwbusters.com/news/trendforce-sees-dram-contract-prices-peaking-in-2027-and-falling-from-early-2028-or-sooner-if-servers-stall/
- TrendForce 25 Nov 2026: "Mass production of the RTX 60 series, originally targeted for late 2027, could be
  delayed"; "As NVIDIA prioritizes production capacity for AI products", and memory makers prioritising
  server DRAM; a September TechSpot report: could be pushed to 2028 (REPORT, not NVIDIA).
  https://www.trendforce.com/news/2026/11/25/news-nvidia-b300-lead-times-reportedly-hit-40-weeks-rtx-60-may-face-delays-as-memory-supply-tightens/
- AMD Financial Analyst Day, 11 Nov 2025: slide with "Gorgon" and "Medusa" 2026 and 2027 processors (OFFICIAL).
  https://www.pcworld.com/article/2968903/amd-confirms-zen-7-cpu-plans-offers-look-at-gpu-and-npu-roadmap.html
- Medusa Halo: LPDDR6 "expected", "realistically about 2027 to 2028" (LEAK/ESTIMATE).
  https://www.igorslab.de/en/amd-medusa-halo-ryzen-ai-max-socs-rely-on-lpddr6-bandwidth-as-a-strategic-lever/
- Apple (Bloomberg via MacRumors, 25 Jun 2026; REPORTED): M6 Pro/Max cancelled; M7 Pro and M7 Max end of
  2027. https://www.macrumors.com/2026/06/25/2027-macs-m7-chips/

## Open vs closed

- Qwen4-Max: released November 16, 2026, API and apps only, no weights; 2.4T backbone.
  https://letsdatascience.com/blog/alibaba-gave-away-2-4-trillion-model-qwen4-max-is-closed ·
  https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals
- Qwen4-Max scores 43, proprietary. https://artificialanalysis.ai/models/qwen4-max
- Qwen3.8 27B scores 20. https://artificialanalysis.ai/models/qwen3-8-27b
- "Smaller Qwen4 models will soon be released to developers worldwide" (no date or sizes).
  https://letsdatascience.com/blog/alibaba-gave-away-2-4-trillion-model-qwen4-max-is-closed
- China draft export control list (Oct 2026): for large models the curbs "would cover weights, source code,
  and other core parts" of models "with at least 2 trillion parameters"; "open-source code and published
  research would be exempt". No cited source links the draft to Qwen4-Max staying closed.
  https://thenextweb.com/news/china-ai-export-controls-draft
- Kimi K3.1 Pro: 2.8T, open weights, scores 47. https://huggingface.co/moonshotai/Kimi-K3.1-Pro ·
  https://artificialanalysis.ai/models/open-source
- AA open-weights list (12 rows): Kimi K3.1 Pro 47, Tencent Hy4 35, DeepSeek V4.1 Flash 1017 32, GLM-5.3 32,
  Inkling 2 Small 31, MiMo-V2.6-Pro 30, Ling 3.1 Flash 30, Mistral Large 4 26, Qwen3.8 27B 20,
  K2 Horizon 18, Beam 1.0 18, Nemotron 3.5 Super VL 14. Chinese makers: Kimi (Moonshot), Tencent,
  DeepSeek, Z AI, Xiaomi, InclusionAI (Ant), Alibaba = 7. https://artificialanalysis.ai/models/open-source
- Inkling 2 Small: Thinking Machines, 5 Nov 2026, Apache 2.0. https://artificialanalysis.ai/models/inkling-2-small
- Inkling 2 Mini: Thinking Machines, 20 Nov 2026, Apache 2.0, scores 20; "The total memory footprint of
  Inkling 2 Mini is ~20GB". https://thinkingmachines.ai/news/inkling-2-mini/ ·
  https://artificialanalysis.ai/models/inkling-2-mini
- Viewer comment, 22 Oct 2026, under "How Much VRAM Qwen 4 Will Really Need" (pmkA8bWJDdI).

## Our arithmetic

- 53.8 / 5.93 = 9.07x smaller; a 4 hour download / 9.07 = 26.5 minutes ("under half an hour").
- 2 x 1.7 = 3.4 bits, under a 4-bit file ("more than twice that").
- 819.99 - 439.99 = $380.00.
- 90 / 32 = $2.81 per GB; 989.99 / 64 = $15.47 per GB; 15.47 / 2.81 = 5.5x.
- 21.1 / 9.1 = 2.32x; 242.6 / 80.0 = 3.03x ("about three times").
- 439.99 / 299 = 1.47x ("about half again over list"); 6,499.99 / 1,999 = 3.25x ("more than three times");
  6,499.99 - 1,999 = $4,500.99 ("forty five hundred over list").
- Kimi K3.1 Pro at about 1.7 bits/weight: 2.8e12 x 1.7 / 8 = 595 GB ("about six hundred gigabytes").
- 7 of 12 open-weights rows from Chinese companies.
{% endraw %}
