---
layout: default
title: "Best Models for Local AI Right Now (8GB to 128GB VRAM)"
permalink: /best-local-ai-models-every-vram-december-2026/
date: 2026-12-16
---

# Best Models for Local AI Right Now (8GB to 128GB VRAM)

{% raw %}
Pages read on 16 December 2026. Prices and their sums are in PRICES.md. Every score, size and speed is a
figure its own author published; none is ours. "Our maths" marks arithmetic on published figures.

## The $389 GPU that runs the best local AI
- Used RTX 3060 12GB, RigPrice going rate $389 (asking prices): https://rigprice.com/gpu/rtx-3060-12gb/
- The same two models win every tier from 8GB to 128GB: our ranking from the published results below.

## Qwen 4 35B scores 25 and Gemma 4 26B scores 4
- Artificial Analysis Intelligence Index: Qwen4 35B A3B 25, Qwen3.8 27B 20, Gemma 4 26B A4B 4: https://artificialanalysis.ai/leaderboards/models , https://artificialanalysis.ai/models/qwen4-35b-a3b
- ISTA-DASLab (Austria), five-test average: full model, 69.06GB of GPU memory, 75.91; IQ3_XXS, 14.03GB on the GPU (15.54GB download), 76.08; IQ2_S, 11.88GB, keeps 95.3%: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- 14.03 / 69.06 = 20.3%, so about four fifths is gone (our maths).
- Unsloth disputes ISTA's numbers on a different model, DeepSeek V4.1 Flash 1017: https://unsloth.ai/docs/models/deepseek-v4.1-flash

## Best local AI model for 8GB VRAM: Qwen 4 35B
- 35B weights in total, about 3B active per token; 14.03 - 8 = 6.03GB that cannot be on an 8GB card, "at least five and a half" after counting the card in GiB (our maths): https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- One 8GB owner with 32GB of RAM, about 40 tok/s on a larger 4-bit file: https://youtu.be/B7PYUpaOjJs
- Strata's default context: 10,560 bytes a token; 32K = about 0.35GB (our maths): https://github.com/Niko1221/Strata
- The lookup (n-gram) table ISTA tested with is 40.96GB; 40.96 + 15.54 = 56.5GB of disk (our maths): https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- Nanbeige 4.3 3B, released 8 December 2026, scores 15: https://artificialanalysis.ai/leaderboards/models ; trimmed build: about 6GB at 32K, 47 tok/s on an RTX 4060 with short prompts: https://huggingface.co/drofn/Nanbeige4.3-3B-QAT-8GB-GGUF

## Best local AI model for 12GB VRAM: the same 14GB file
- RTX 3060 12GB owner with 16GB of RAM, Strata, the same ISTA file: 125 tok/s in a short chat, about 70 at 240K of context: https://x.com/DogukanUrker/status/2130286285990625316
- Gemma 4 12B, 4-bit, 7.12GB: https://huggingface.co/unsloth/gemma-4-12b-it-GGUF ; scores 3: https://artificialanalysis.ai/leaderboards/models
- Inkling 2 Mini (Thinking Machines), Strata's 12GB pack, 10.47GB: https://huggingface.co/strata-engine/Inkling-2-Mini-Strata ; scores 20: https://artificialanalysis.ai/models/inkling-2-mini
- The Dark Factory, 136 graded jobs, 4-bit files: Inkling 113, Qwen 4 106: https://youtu.be/hiKaZa2NZjY

## Best local AI model for 16GB VRAM: all of it on the card
- One tester, this exact file at 32K of context: 14.8 GiB used by the engine: https://github.com/Niko1221/Strata
- 128K of context adds about 1.03GB over 32K (our maths from 10,560 bytes a token).
- RX 9070 XT 16GB, 17.21GB file: 122.3 tok/s on a short prompt: https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- Qwen 3.8 27B, 4-bit, 16.56GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- Viewer comment with 16GB of DDR4 and an RTX 5060 Ti 16GB: on our video https://youtu.be/sY9T39O-rU8

## Devstral Small 2 and Granite 4.2 8B are the ones I'd skip
- Devstral Small 2, December 2025, 14.33GB at 4-bit: https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512
- Granite 4.2 8B, 5.35GB at 4-bit, made for extraction and forms: https://huggingface.co/ibm-granite/granite-4.2-8b
- Neither is on the current index: https://artificialanalysis.ai/leaderboards/models

## Best local AI model for 24GB VRAM: Qwen 4 with room to work
- Used RTX 3090, RigPrice going rate $1,850: https://rigprice.com/gpu/rtx-3090/ ; 1850 - 389 = $1,461 (our maths)
- ISTA Q4_K_S, 19.42GB, 100.6% of the original over four tests: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- The Dark Factory: Qwen 4 2-bit 107, 4-bit 106, Qwen 3.8 27B 111, of 136: https://youtu.be/hiKaZa2NZjY
- 262,144 tokens x 10,560 bytes = 2.77GB (our maths)
- RTX 3090, Strata, 4-bit file: 143.65 tok/s: https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md

## Best local AI model for 32GB VRAM: the closest copy of Qwen 4
- Strata Ultra pack 28.08GB, same next word as the original 97.6% of the time: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- Half a million tokens x 10,560 bytes = 5.3GB; 28.08 + 5.3 = 33.4GB against 34.4GB (32 GiB) (our maths)

## A 12GB card with 64GB of RAM runs Flash-Next
- Viewer comment: on our video https://youtu.be/y0N9jJ3wxOY
- Qwen 3.8 Flash-Next: 125B weights, about 6B active: https://huggingface.co/Qwen/Qwen3.8-Flash-Next ; scores 28: https://artificialanalysis.ai/leaderboards/models
- RTX 5090 with 64GB of RAM, 179.4 tok/s (2.5-bit, thinking off); RTX 5070 12GB with 64GB, 53 tok/s (3.5-bit): https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md

## Best local AI model for 48GB VRAM: Qwen 3.8 Flash-Next
- ISTA, 39.2GB on the GPU plus 28.8GB on the SSD; three-test average 89.16, against 84.97 for the full Qwen 4 on the same three tests (our maths from ISTA's tables): https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF
- Two used RTX 3090s: 2 x 1850 = $3,700 (our maths)
- Two TITAN RTX cards, 77.3 tok/s: https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md

## Best local AI model for 64GB VRAM: Flash-Next with nothing lost
- ISTA: 54.8GB averages 93.26 against 93.12 for the full model; 47.0GB averages 92.57: https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF
- Qwen Community License 1.0: https://huggingface.co/Qwen/Qwen3.8-Flash-Next ; Qwen 4 35B is Apache 2.0.

## Best local AI model for 128GB: still Flash-Next
- ERNIE 5.5 Flash Preview scores 31: https://artificialanalysis.ai/leaderboards/models ; the 2-bit file matches the original's next word 83.57% of the time on held-out text and needs its own llama.cpp build: https://huggingface.co/Xylolabs/ERNIE-5.5-Flash-Preview-GGUF
- Flash-Next UD-Q4_K_XL, about 88GB; Strix Halo 52.6 tok/s at 8K and 43.3 at 128K, measured by the Strata team: https://github.com/Niko1221/Strata

## DeepSeek V4.1 Flash, Amazon Ergo and Kimi K3.1 Pro are too big
- DeepSeek V4.1 Flash 1214: smallest file 233.0GB, 1-bit, starts on about 64GB of RAM and VRAM together, 88.51% same next word, no speed given: https://unsloth.ai/docs/models/deepseek-v4.1-flash ; scores 41: https://artificialanalysis.ai/leaderboards/models
- Amazon Ergo 303.53GB: https://huggingface.co/magnitudedev/Ergo-GGUF
- Kimi K3.1 Pro original weights 1,561GB: https://huggingface.co/moonshotai/Kimi-K3.1-Pro

## Strata is how small cards run these big models
- Free and open source, starts at 6GB of VRAM, new release on 15 December 2026: https://github.com/Niko1221/Strata , https://github.com/Niko1221/Strata/releases
- Twenty coding tasks on the same RTX 3060: Strata 17 in 3h 13m, llama.cpp 16 in 5h 50m: https://x.com/DogukanUrker/status/2130286285990625316

## Which file to download for your card
- $389 / 12GB = $32.42 a gigabyte (our maths)

## Not checked
- We ran none of these models. Every speed is one owner's, one tester's or a maker's own report.
- ISTA and Strata publish their own files' scores; we found no independent repeat of them.
- The used prices are asking prices, not completed sales.
{% endraw %}
