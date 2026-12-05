---
layout: default
title: "Qwen 4 Is Not As Good As You Think"
permalink: /qwen-4-not-as-good-as-you-think/
date: 2026-12-05
---

# Qwen 4 Is Not As Good As You Think

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-05. We did not run any of
these models ourselves; every speed and score below is somebody else's published measurement, and
"our maths" marks arithmetic we did on published figures.

## Qwen 4 speed against real coding work

- 169.5 vs 31.1 tok/s on an M5 Max MacBook Pro with MLX: Alex Grankin, https://youtu.be/dPk6Mez9Jgo and his cheat sheet https://theaibridges.com/resources/qwen-4-cheat-sheet
- 86 coding tasks; Qwen4-35B-A3B UD-IQ4_XS +MTP, low reasoning, 89.12% in 3.559 h; Inkling 2 Mini UD-Q4_K_XL +DSpark, minimal reasoning, 93.98% in 3.11 h: Unbiased Bob board, https://unbiasedbob.com/bbw/ ; video "Qwen 4 Not Matching The Hype" (RTX 4090), https://youtu.be/Vr4JF87sWK4
- Inkling 2 Mini released before Qwen 4: Thinking Machines; Qwen4-35B-A3B released 2026-12-04: https://huggingface.co/Qwen/Qwen4-35B-A3B

## Where the Qwen four hype comes from

- 35B total, 3B activated (plus 20B n-gram embedding and 2B MTP): https://huggingface.co/Qwen/Qwen4-35B-A3B
- Qwen's 12-benchmark chart: Qwen4-35B-A3B beats Qwen3.8-27B on 10, ties Chartography (27.8), loses GPQA (86.9 vs 89.2); DeepSWE 61.8 vs 42.2: https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png
- RepoChad, "Qwen 4 35B A3B is Finally Here: 3B Active Beats Qwen 3.8 27B!": https://youtu.be/vnqu5nyuyCY

## Eighty six coding jobs on one RTX forty ninety

- Per task: 3.559 h x 3600 / 86 = 149 s (2:29); 3.11 h x 3600 / 86 = 130 s (2:10) (our maths)
- Qwen3.6-27B IQ4_XS 91.4%; Qwen3.8 Flash Next IQ3_XXS +MTP 93.39% (4.67 h): https://unbiasedbob.com/bbw/
- Every plain Qwen3.8-27B row is 3-bit or below, best 87.78%; all below Qwen 4's 89.12%: https://unbiasedbob.com/bbw/
- Qwen 4 template has no medium reasoning; the board's note says the other Qwen 4 arms ran medium: https://unbiasedbob.com/bbw/
- Inkling 2 Mini UD-IQ4_XS, medium reasoning: 86.14% in 8.4 h: https://unbiasedbob.com/bbw/
- Low effort warning ("insufficient analysis, more failures, and repeated retries"): https://huggingface.co/Qwen/Qwen4-35B-A3B

## The thinking tokens nobody puts on the chart

- Time to first answer token 22.79 s (Qwen 4) vs 86.16 s (Qwen 3.8 27B Xhigh): https://artificialanalysis.ai/models/qwen4-35b-a3b , https://artificialanalysis.ai/models/qwen3-8-27b
- Output tokens to run the AA Intelligence Index: 175M (Qwen 4), 128M (Qwen 3.8 27B), 127M (Qwen4-Max): same pages, https://artificialanalysis.ai/models/qwen4-max
- 175 / 128 = 1.37, 37% more (our maths)
- "markedly more concise" thinking: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Output speed 225 vs 67 tok/s = 3.36x (our maths); time per index task 15.2 vs 27.2 min = 1.79x (our maths): Artificial Analysis pages above
- Bob's board, tokens per task: Qwen 4 13,385, Inkling 15,183: https://unbiasedbob.com/bbw/
- Viewer comment on our video gs2Vqh5Jz6c: "spends to many tokens talking to itself"

## The tests Qwen left off its chart

- AA index tests: HLE-Diamond 11.1 vs 15.3; GDP.pdf 15.6 vs 16.4 (Qwen 4 vs Qwen 3.8 27B): Artificial Analysis pages above
- Work360 is Qwen's own benchmark; Qwen 4 trails Qwen3.8-Flash-Next on 6 of 12; FrontierCode 16.1 vs 27.1: https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png
- AA Intelligence Index: Qwen 4 25, Qwen 3.8 27B 20, Inkling 2 Mini 20: https://artificialanalysis.ai/models/inkling-2-mini

## A million tokens, and the score nobody published

- Strata 0.2.26: hidden-sentence test 3 of 3 at 1M with Unsloth UD-Q4_K_XL (on a 96 GB and a 32 GB card): https://github.com/Niko1221/Strata/releases/tag/v0.2.26
- Unsloth needle tests at 32K/64K/128K: https://unsloth.ai/docs/models/qwen4
- MLCR-AA (long medical records reasoning): Qwen 4 5.6%, Qwen 3.8 27B 22.8%, Qwen4-Max 19.4%: Artificial Analysis pages above
- No long-context reasoning score on the model card: https://huggingface.co/Qwen/Qwen4-35B-A3B

## How much Qwen four loses when you shrink it

- UD-IQ4_XS 95.2% vs BF16 95.3%; top-1 agreement 91.83%; UD-IQ1_S 80.10%; standard mlx_lm 4-bit 79.44%; Unsloth MLX 4-bit 92.80%; smaller quants sometimes loop: https://unsloth.ai/docs/models/qwen4
- 100 - 91.83 = 8.17%, about 1 token in 12 (our maths)

## What Qwen four max does that the open model doesn't

- Qwen4-Max: 2.4T-parameter backbone, 71B active, proprietary, API only: https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals
- 71 / 3 = 23.7, nearly 24x (our maths)
- AA index 43 vs 25; AA-Omniscience accuracy 43.70% vs 18.93%; HLE-Diamond 44.9 vs 11.1: https://artificialanalysis.ai/models/qwen4-max
- Non-hallucination rate: Qwen 4 79.56%, Qwen4-Max 71.58%: Artificial Analysis pages above

## Where Qwen four really is better

- Non-hallucination: Qwen 3.8 27B 71.38%, Inkling 2 Mini 63.38%: Artificial Analysis pages above
- Vision and video input, Apache 2.0: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Strata added Qwen4-35B-A3B on 2026-12-04 (0.2.26): https://github.com/Niko1221/Strata/releases/tag/v0.2.26
- Strata Compact 11.49 GB for a 12 GiB card: https://github.com/Niko1221/Strata
- Unsloth expert cache on a 16GB card: https://unsloth.ai/docs/models/qwen4

## Twelve and sixteen gigabyte cards should switch

- Used RTX 3060 12GB $400, RTX 5060 Ti 16GB $810 (RigPrice going rates, 2026-12-05): https://rigprice.com/gpu/rtx-3060-12gb/ , https://rigprice.com/gpu/rtx-5060-ti-16gb/
- Qwen 3.8 27B UD-Q4_K_M 16.56 GB (does not fit 12GB); UD-IQ4_XS 14.35 GB fits 16GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF

## Twenty four gigabyte cards should think twice

- Used RTX 3090 $1,999 asking, $1,679 typical delisted (assumed sold); RTX 4090 $3,799 (RigPrice, 2026-12-05): https://rigprice.com/gpu/rtx-3090/ , https://rigprice.com/gpu/rtx-4090/
- $1,999 / 24 = $83.29 per GB; $3,799 / 24 = $158.29 per GB (our maths)

## Macs and thirty two gigabytes and up

- Used RTX 5090 $7,300 (RigPrice, 2026-12-05): https://rigprice.com/gpu/rtx-5090/

### Not checked

- Bob's board lists the GPU of the Qwen 4 and Inkling rows as "NVIDIA RTX A6000"; his notes and video say the runs were on an RTX 4090 and the probe read the wrong card.
- The Qwen 4 run kept the 11.5 GB n-gram table in system RAM.
- RigPrice prices are asking prices, not sale prices.
- r/LocalLLaMA could not be read (every route refused automated access).
{% endraw %}
