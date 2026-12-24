---
layout: default
title: "Every Way To Run DeepSeek V4.1 Flash At Home, Ranked"
permalink: /every-way-to-run-deepseek-v4-1-flash-at-home/
date: 2026-12-24
---

# Every Way To Run DeepSeek V4.1 Flash At Home, Ranked

{% raw %}
Every page was read on 24 December 2026. Nothing here was tested by us. One answer = 2,000 tokens, thinking included,
writing time only: seconds = 2000 / (tokens per second).

## The model and its files
- 763,205,315,794 parameters in the files (552B backbone, 196.6B Engram table, the rest vision and drafting); 16B active; 510GB; MIT. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Unsloth files (whole / without Engram / same next word): UD-IQ1_M 250.4 / 139.8GB / 91.03%; UD-Q2_K_XL 334.8 / 199.6GB / 94.52%; UD-Q4_K_XL 506.9 / 297.9GB / 97.8%. https://unsloth.ai/docs/models/deepseek-v4.1-flash
- "About 276GB at 4 bit" is 552B x 4 bits, not a file anybody ships.
- Terminal Bench 4.1, reported by DeepSeek: 61.1, last release 39.2, Claude Opus 5.5 66.4. Same model card.

## Speeds, each on its own hardware
- RTX 3060 12GB + 64GB RAM + SSD: 9.2 tok/s, Atomic Chat's own run, patched Project Maya v1.2.16, a 249GB file; 85.2% same next word, measured before the uncensoring edit. https://llamaperf.com/report/d92360b6-76dd-42dd-986f-6786d047a643 → 217 s
- RTX 3090 24GB + 160GB DDR4 (eight slots): prose 22.2 / 24.1 / 23.8, code 18.6 / 14.5 / 16.0, UD-Q2_K_XL in Project Maya; llama.cpp 6 to 8; GPQA Diamond 90.0% against 90.9%. https://github.com/aiprogrammingstudio-ui/3090rtx_160gb → 91 s at 22
- Ryzen AI Max+ 395, 128GB, libosmos v0.31.2: 26.1 sampled on UD-Q2_K_XL, 12.0 lossless. https://github.com/mrsirg97-rgb/libosmos/releases/tag/v0.31.2 → 77 s and 167 s. UD-IQ1_M 39.1 sampled: https://github.com/mrsirg97-rgb/libosmos/releases/tag/v0.31.0
- DGX Spark 128GB: 22.2 average on the full 510GB release. https://llamaperf.com/report/809032be-85bb-4817-a688-4a89c5c76e5c
- Two RTX 3090s + 256GB DDR4 3200, Threadripper: 51 to 57, a Basalt fork, self converted Q2_K_XL. https://llamaperf.com/report/e3c25be3-9c4a-4cb6-a712-08606fc6b722 → 39 s
- Two DGX Sparks: 69.3. https://llamaperf.com/report/4b359f3b-b078-4e41-b43f-a42d47a60cf0 → 29 s
- Mac Studio M5 Ultra 512GB: 67.3, the November release. https://llamaperf.com/report/f5271936-0dcf-41bb-bcb3-add2278f5691 → 30 s
- Mac Studio M5 Ultra 256GB: 83.90 mean of three runs, 2.5 bit, Engram on the SSD. https://llamaperf.com/report/7ce8e689-68cc-4f24-8be6-79a2af38989f → 24 s. Untouched release 28.67. https://llamaperf.com/report/d01c52c5-6d4e-402f-a0ec-cdccc91c18cb
- Qwen 4 35B on an RTX 3060 with 32GB RAM: about 90, Strata, UD-Q4_K_XL. https://llamaperf.com/report/c4697ea0-78fb-483d-8927-4f5e4907d9fe → 22 s
- DeepSeek API: 216 tok/s when the script was written, 211 later the same day; 9 s either way. 235k output tokens per Intelligence Index task; index 38, Qwen 4 35B 24. https://artificialanalysis.ai/models/deepseek-v4-1-flash and https://artificialanalysis.ai/leaderboards/models

## Strata
- Dropped the model 11 November, back in 0.2.39 on 23 December; its chart has the RTX 3060 at 24.3 to 31.7 on a 1.25 bit file. https://github.com/Niko1221/Strata/releases
- That file answered 404 (issue 11061); 0.2.40 replaced it with IQ1_S, IQ1_M and IQ2_XXS; 0.2.41 is the newest.
- RTX 5090 laptop, 0.2.41: 19.56, 9.71 and 5.32 on three replies. https://github.com/Niko1221/Strata/issues/11282

## Maths
- 235,000 tokens: 9.2 → 7.1 h; about 16 (code) → 4.1 h; 26.1 → 2.5 h; 83.9 → 47 min.
- 1,000 answers = 2M tokens = $1.20 off peak; 100 answers a day = $0.12; $3,199 / $0.12 = 26,658 days = 73 years.
- $2.69 / $0.60 = 4.5M tokens.

Prices, with their pages: PRICES.md.

## Recheck before the render (24 December 2026, 03:20)

- Strata: 0.2.41 is still the newest release. Issue 11061 closed, issue 11282 open with no replies.
- libosmos: v0.32 to v0.37 are out; none gives a newer UD-Q2_K_XL or lossless speed for DeepSeek V4.1 Flash on the 128GB Ryzen machine, so 26.1 and 12 stand.
- RigPrice RTX 3090 $1,899; RunPod RTX PRO 6000 $2.69; DeepSeek output $0.60 off peak and $1.20 at peak: unchanged.
{% endraw %}
