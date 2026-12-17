---
layout: default
title: "Your Local AI Is Not as Far Behind Claude as You Think"
permalink: /local-ai-vs-claude-opus-4-8-qwen-4-35b/
date: 2026-12-17
---

# Your Local AI Is Not as Far Behind Claude as You Think

{% raw %}
Pages read on 16 December 2026. Prices and their sums are in PRICES.md. Every score and speed is a figure
its own author published; none is ours. "Our maths" marks arithmetic on published figures.

## A $381 GPU now runs a Claude rival
- RTX 3060 12GB used, listed at $381: PRICES.md.
- Claude Opus 4.8 was published May 28, 2026: https://www.anthropic.com/news/claude-opus-4-8

## Qwen 4 35B vs Claude Opus 4.8 on the same coding test
- DeepSWE v1.1, 113 tasks written from scratch in 91 real repositories; Opus 4.8 at max effort 59, Opus 5 at max 74; no Qwen 4 35B row: https://deepswe.datacurve.ai/
- Qwen 4 35B 61.8 on DeepSWE v1.1, in Qwen's own release chart, effort not stated: https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png
- Qwen4-35B-A3B, Apache 2.0, free to download, about 3B weights active per token: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Viewer question "Which Opus are you talking about?" under our last Claude comparison: https://www.youtube.com/watch?v=MXze8s-7C7M

## Why 61.8 vs 59 is really a tie
- 2.8% of 113 tasks = 3.2 tasks (our maths). Opus 4.8 at extra high effort 54.4: https://deepswe.datacurve.ai/
- Reviewed 7 September 2026, verdict Flawed, issues in at least 23 of 113 tasks (correct work that could be marked wrong): https://epoch.ai/benchmarks/deepswe/review
- Claude Pro is $20 paid monthly: https://claude.com/pricing

## Qwen 4 and Claude on the same ruler
- Artificial Analysis Intelligence Index v5.0.2, nine evaluations: Opus 5.5 max 59 (medium 48), Fable 5.2 65, Haiku 5.5 max 37 (medium 25), Sonnet 5.5 high 41, Qwen 4 35B extra high 25 (high 23, thinking off 14), Qwen 3.8 Flash Next 28, DeepSeek V4.1 Flash max 41, Kimi K3.1 Pro 47; no Opus 4.8 entry on this version: https://artificialanalysis.ai/leaderboards/models
- 25 / 59 = 42% (our maths)

## 8GB: the card you may already have
- A viewer on an RTX 4060 8GB: about 35 tok/s, 2 bit file, 48K context, "enough for 80 to 90% of daily work"; a second owner on 4 bit at close to the same speed: comments under https://www.youtube.com/watch?v=MXze8s-7C7M
- Reading runs at roughly 5 to 10 tokens a second.

## 12GB: the RTX 3060 at $381
- Strata, free and open source, packs from 6GB cards: https://github.com/Niko1221/Strata
- Strata v0.2.32: RTX 3060 12GB at least 119 tok/s with a long prompt (Q4_K_S, 20.92GB file, about 64GB RAM); 2,007 to 2,021 tok/s reading; same card with 16GB RAM, compact pack, 76.4 tok/s; file agrees with the original on the next word 97.1% of the time: https://github.com/Niko1221/Strata/releases/tag/v0.2.32
- Opus 5.5 max writes 113 tok/s: https://artificialanalysis.ai/models/claude-opus-5-5
- 381 / 20 = 19 months; (381 + 489) / 20 = 43.5 months (our maths)

## 16GB to 32GB: more money, same score
- Strata v0.2.32: RTX 3090 211 tok/s, 4,606 reading; RTX 5090 379 tok/s, 10,759 reading: https://github.com/Niko1221/Strata/releases/tag/v0.2.32
- 16,000 / 2,007 = 8.0 s; 16,000 / 10,759 = 1.5 s; 6999.99 / 381 = 18.4x; 379 / 119 = 3.2x; 1897 - 381 = $1,516 (our maths)

## Where local AI is close to Claude: everyday work
- The nine bars drawn on 107 (no figures shown): Qwen 4 35B extra high per evaluation from https://artificialanalysis.ai/models/qwen4-35b-a3b , weights and the two converted scales from https://artificialanalysis.ai/methodology/intelligence-benchmarking ; the weighted total comes to 24.7, shown by them as 25
- AutomationBench-AA: Opus 5.5 max 69.5, Qwen 4 35B extra high 57.9, Sonnet 5.5 medium 54.9 (max 71.8), Haiku 5.5 best 36.0: https://artificialanalysis.ai/evaluations/automationbench-aa ; 57.9 / 69.5 = 83% (our maths)

## Where the gap to Claude is still huge
- Viewer comment "I can tell you Claude is miles ahead of complex coding tasks", Mac with 128GB: https://www.youtube.com/watch?v=MXze8s-7C7M
- FrontierCode-AA 2.0: Opus 5.5 max 46.9, Qwen 16.1, Haiku medium 16.1: https://artificialanalysis.ai/evaluations/frontiercode-2-0
- Terminal-Bench: Opus 5.5 max 59.1, Qwen 21.2; Omniscience accuracy 65.5% against 18.9%: https://artificialanalysis.ai/models/qwen4-35b-a3b

## A fast answer still has to finish the job
- Minutes per index task: Qwen extra high 31.1, high 23.0; Opus 5.5 max 25.6, medium 6.8: https://artificialanalysis.ai/models/qwen4-35b-a3b

## The RTX 5060 Ti line ("a little quicker")
- Memory bandwidth 448 GB/s against 360 GB/s on the RTX 3060 12GB, about 1.24x; a same test Llama 3.1 8B run put it 27% ahead: https://computingforgeeks.com/?p=196858 and https://specpicks.com/reviews/rtx-3060-vs-rtx-5060-ti (read through search results, 17 December 2026). No figure is said or shown.

## 128GB: three points for $3,500
- GMKtec EVO X2 128GB $3,500: PRICES.md. (3500 - 381) / 3 = $1,040 a point (our maths)
- Flash Next in Strata on an RTX 3060 12GB with 64GB RAM, 26 tok/s: https://llamaperf.com/gpu/rtx-3060-12gb

## 256GB: the Mac that finally passes Haiku
- Mac Studio M5 Ultra 256GB $9,499: PRICES.md. (9499 - 381) / 16 = $570 a point (our maths)
- DeepSeek V4.1 Flash on that Mac, 28.67 tok/s average, part read from the SSD: https://llamaperf.com/report/d01c52c5-6d4e-402f-a0ec-cdccc91c18cb

## Which jobs to move off Claude
- 381 / 25 = $15 a point (our maths); 4,606 / 2,007 = 2.3x (our maths)

## Not checked
- Qwen's effort setting and harness for its DeepSWE figure are not published.
- The squeezed (4 bit, 2 bit) copies have no published index score.
- Newegg and GMKtec pages refuse automated reads: those prices were read through today's listings in other builds.
{% endraw %}
