---
layout: default
title: "How Close Is Local AI To Claude Now?"
permalink: /how-close-is-local-ai-to-claude-now/
date: 2026-12-22
---

# How Close Is Local AI To Claude Now?

{% raw %}
Pages read on 22 December 2026. Prices and their sums are in PRICES.md. Every score and speed is a figure its own
author published; none is ours. "Our maths" marks arithmetic on published figures.

## A $400 GPU, one point behind Claude Haiku
- RTX 3060 12GB new at $399.99, Claude Pro at $20 a month: PRICES.md.
- Artificial Analysis Intelligence Index v5.1: Mistral 5 Nano max 33, Claude Haiku 5.5 max 34, Claude Opus 5.6 max 65: https://artificialanalysis.ai/leaderboards/models

## The Claude scoreboard today
- Index v5.1, nine evaluations; Opus 5.6 max 65 takes first place, Sonnet 5.6 max 59: https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6
- What the nine evaluations are: https://artificialanalysis.ai/methodology/intelligence-benchmarking
- Opus 5.6 and Sonnet 5.6 announced this week: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Haiku 5.5 max 34, 257 tok/s, first answer after 173.07 s: https://artificialanalysis.ai/models/claude-haiku-5-5
- Opus 5.6 max 129 tok/s, first answer after 124.46 s: https://artificialanalysis.ai/models/claude-opus-5-6
- DeepSWE, 113 tasks: https://deepswe.datacurve.ai/
- Reading runs at roughly 5 to 10 tokens a second (about 240 words a minute, our maths).

## RTX 3060 12GB: one point behind Haiku
- Mistral 5 Nano, preview released 17 December 2026; AA's v5.1 board shows 33: https://artificialanalysis.ai/models/mistral-5-0-nano and https://mistral.ai/news/mistral-5
- 95.2B parameters, 6.7B active; Compact pack needs 32GB of system RAM and picks the same next word 94.58% of the time; Ultra 48GB and 98.25%: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- Strata, free and open source: https://github.com/Niko1221/Strata
- Strata v0.2.36: RTX 3060 12GB Compact 45.11 tok/s; RTX 4060 8GB Ultra 26.85 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- License: organizations with annual revenue above $1B need a separate one: https://artificialanalysis.ai/articles/mistral-5-flash-and-nano
- 33 / 65 = 51% (our maths)
- Muse Glimmer 1.5 scores 31 on the index: https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5
- Strata v0.2.38: Muse on an RTX 3060 26 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.38

## RTX 5060 Ti 16GB: the same brain, less squeezing
- $829.99 new: PRICES.md. Ultra pack recommended on 16GB of VRAM or more with 48GB of system RAM: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- Ultra 56.36 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- Muse files: IQ3_S keeps 98.8% of the base model's task average, IQ2_XS 95.9%, by the makers of the files (ISTA DASLab): https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF

## Used RTX 3090 24GB: nearly Opus speed
- Going rate $1,899: PRICES.md. The card launched in September 2020.
- Ultra 86.84 tok/s, 119.7 with drafting: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- Greedy output is the same token for token with drafting on or off: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- 1,899 / 399.99 = 4.7 times the price (our maths)

## How many months behind Claude your card is
- Viewer question about Qwen 4 35B: https://www.youtube.com/watch?v=MXze8s-7C7M
- Qwen 4 35B 24, Muse Glimmer 1.5 31, seven points ahead; Terminal Bench 4.1 34.8%: https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5
- Muse 74.1 on DeepSWE, Meta's own run: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- Claude Opus 5 max 74 on the public board: https://deepswe.datacurve.ai/ ; released 24 July 2026: https://www.axios.com/2026/07/24/anthropic-releases-new-model-opus-5
- Issues in at least 23 of 113 tasks, verdict Flawed: https://epoch.ai/benchmarks/deepswe/review
- Opus 5.6 73% on Terminal Bench 4.1: https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6

## RTX 5090 32GB: faster than any Claude
- Ultra 193.27 tok/s, 326.5 with drafting: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- $6,999.99 is the cheapest new card on Newegg; 6,999.99 / 399.99 = 17.5 cards; $12 and $212 a point: PRICES.md

## Where local AI already beats Claude
- First answer at full effort: Opus 124.46 s, Haiku 173.07 s (Artificial Analysis model pages above)
- 124.46 s x 129 tok/s = about 16,000 tokens; 16,052 / 45.11 = 356 s, / 86.84 = 185 s, / 193.27 = 83 s; 45.11 x 28,800 s = 1.3 million (our maths)

## GMKtec EVO-X2 128GB: the box I'd skip now
- $3,499.99: PRICES.md. Ryzen AI Max+ 395 Ultra 31.70 tok/s, 53.1 with drafting; RTX 3060 Ultra 31.76: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- One owner's DeepSeek V4.1 Flash at IQ1_M on a 128GB Strix Halo machine: https://llamaperf.com/report/4c8cda33-07b4-446f-b27f-057fdf0e3bc9

## Mac Studio 256GB: the first one past Haiku
- $10,799 and $22,299: PRICES.md
- DeepSeek V4.1 Flash 1214 max 38: https://artificialanalysis.ai/leaderboards/models ; weights: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- One owner, M5 Ultra 256GB, original weights, tuned, drafting on: 28.67 tok/s average; the same owner's other tries 13.43 and 11.06: https://llamaperf.com/report/d01c52c5-6d4e-402f-a0ec-cdccc91c18cb
- 38 / 65 = 58%; 10,799 / 240 = 45 years of the $20 plan (our maths)

## The open model that comes closest to Claude
- Kimi K3.1 Pro 43 on the index: https://artificialanalysis.ai/models/kimi-k3-1-pro ; 68% on Terminal Bench 4.1 against 73%: https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6
- Files 1,561GB: https://huggingface.co/moonshotai/Kimi-K3.1-Pro ; four 512GB Macs hold 2,048GB, three hold 1,536GB (our maths)
- Kimi K3.2 Flash 43, weights announced for the coming weeks: https://artificialanalysis.ai/articles/kimi-k3-2-flash
- 43 / 65 = 66% (our maths)

## Which local AI setup to buy instead of Claude
- Recap of the figures above.

## Preflight recheck (22 Dec 2026, before the render)

- Strata latest release: v0.2.38, published 2026-12-22 08:24 UTC (GitHub API). Unchanged.
- Kimi K3.2 Flash weights: still not on Hugging Face (newest Moonshot repo is Kimi-K3.1-Pro). "You can't download it today" stands.
- Prices were read the same day (PRICES.md).

- Beat 074 bar only (no figure on screen): Muse Glimmer 1.5 Q4_K_M file 17.3 GB (16.1 GiB) of a 24 GB card, https://huggingface.co/bartowski (Muse Glimmer 1.5 GGUF page).
{% endraw %}
