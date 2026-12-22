---
layout: default
title: "The Best Local AI On 96GB VRAM"
permalink: /best-local-ai-models-96gb-vram/
date: 2026-12-22
---

# The Best Local AI On 96GB VRAM

{% raw %}
Every page read 22 December 2026. "Left" is always 96 minus the file size, before the engine's own
overhead. Nothing here was run by us: every speed belongs to the person or project named beside it.

## Why 96GB does not need a giant model
- Nano 33, Muse Glimmer 1.5 31 on the current Artificial Analysis Intelligence Index: https://artificialanalysis.ai/leaderboards/models
- 58GB is Unsloth's 8 bit Nano file (58.02GB): https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF
- Guides that still list gpt-oss-120b and Qwen 3.5 122B for this card: https://localllm.in/blog/best-local-llms-96gb-vram · https://runaihome.com/blog/best-local-llm-96gb-vram-2026/

## How much of your 96GB the model can take
- RTX PRO 6000 Blackwell, 96GB: https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/

## Best local AI for everyday chat on 96GB: Mistral 5 Nano
- 95.2B total and 6.7B active parameters, preview of 17 December 2026, 4 bit original weights, Mistral's license terms (selling access, over $1B revenue): https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- 58.02GB file, called lossless by Unsloth: https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF
- Index score 33; non-hallucination 82.4 for Nano, 53.2 for Qwen 3.8 Flash-Next, higher is better: https://artificialanalysis.ai/leaderboards/models · https://artificialanalysis.ai/methodology/intelligence-benchmarking
- Strata's own Ultra pack 47.22 GiB (about 51GB) and 344 tok/s on the RTX PRO 6000: https://github.com/Niko1221/Strata/releases

## Can a smaller card run Mistral 5 Nano too?
- Used RTX 3090 with 48GB of system RAM, 119.7 tok/s (said as 120), same pack; 344 / 119.7 = 2.87, "nearly three times": https://github.com/Niko1221/Strata/releases

## Best local AI for coding on 96GB: Nano, only just
- FrontierCode 28.2 (Nano) and 26.2 (Muse); Terminal Bench 32.8 (Nano) and 34.9 (Muse): https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview · https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- One owner's vLLM recipe on the RTX PRO 6000: original weights (63.3GB), 38K token project, 204 tok/s for one agent and 414 for six, waits included: https://huggingface.co/willyb23/NemoChonk-Nano-95B-RTX-PRO-6000-vLLM

## Muse Glimmer 1.5: the 16GB file that nearly ties
- 4 bit file 15.69GB, Apache 2.0: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF
- Average drop of 2% or less for the 4 bit versions: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- 25 tok/s uncompressed, 81 in 4 bit, 172 with the helper model on a short prompt, on a 96GB RTX PRO 6000: https://github.com/thehenrylabsdev/muse-glimmer-1.5-benchmark
- Nano 58.02 + Muse 15.69 = 73.71GB (74), 22 left.
- Viewer comment on one of our own videos (a card like this, several models in parallel, "a game changer").

## Best local AI for long documents on 96GB: Muse again
- Medical records test: Muse 23.3, Qwen 3.8 27B 22.8, Qwen 4 35B 5.6; no Nano score found: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- Qwen 4 found a code in a 721K token prompt, first answer in 31 seconds, run by a company that rents these cards: https://ecohash.com/blog/qwen4-35b-a3b-rtx-pro-6000-benchmark
- Tuned Muse on one RTX PRO 6000, 557K tokens read in 72 seconds: https://github.com/SSHdotCodes/muse-glimmer-1.5-sm120

## Best local AI for speed on 96GB: Qwen 4 35B
- Ultra pack 28.08GB on the card, lookup table in RAM: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- 403.7 tok/s (said as 404) on the RTX PRO 6000 since the update of 21 December 2026, 163 before it; Nano 344: https://github.com/Niko1221/Strata/releases
- 3,225 tok/s in total over 128 requests at once in vLLM (said as more than 3,000): https://ecohash.com/blog/qwen4-35b-a3b-rtx-pro-6000-benchmark

## Three times faster, and it only ties
- Tokens per index task: Muse 66K, Qwen 4 205K, from Meta's own table: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- Muse at 133 tok/s with its thinking turned up: https://github.com/thehenrylabsdev/muse-glimmer-1.5-benchmark
- 66,000 / 133 = 496s (8.3 min); 205,000 / 404 = 507s (8.5 min).

## Qwen 3.8 Flash-Next and Qwen 3.8 27B lost their spots
- Flash-Next copy, 55GB on the card, matched the full model in its makers' tests: https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF
- Older version of the index, as published by Mistral and Meta: Flash-Next 28, Nano nearly 36, Muse 34, Qwen 3.8 27B 20: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview · https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- A second comparison read for context: https://www.mykolaaleksandrov.dev/posts/2026/12/glimmer-nano-vs-qwen4-flash-next/

## Gpt-oss-120b and Qwen 3.5 122B are the two I'd skip
- Gpt-oss-120b: 63GB, about 208 tok/s, August 2025, text only, knowledge to May 2024: https://artificialanalysis.ai/models/gpt-oss-120b · https://localllm.in/blog/best-local-llms-96gb-vram
- The 208 is localllm.in's own run on an RTX PRO 6000 (207.7 tok/s at 8K context); Artificial Analysis lists 252 for hosted services: https://localllm.in/blog/best-local-llms-96gb-vram
- Neither gpt-oss-120b nor Qwen3.5 122B has a score on index v5.1 (rechecked 22 December 2026): https://artificialanalysis.ai/leaderboards/models · https://artificialanalysis.ai/models/gpt-oss-120b
- Qwen 3.5 122B: 77GB at 4 bit, about 100 tok/s: https://localllm.in/blog/best-local-llms-96gb-vram · https://llamaperf.com/gpu/rtx-pro-6000-blackwell

## What still doesn't fit on 96GB
- DeepSeek V4.1 Flash: smallest Unsloth file 233GB: https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF; score 38: https://artificialanalysis.ai/leaderboards/models; one person's crushed single card run at 96 tok/s with help from system RAM: https://llamaperf.com/gpu/rtx-pro-6000-blackwell
- Mistral 5 Flash 37 on the index; 91.7GB at under two bits: https://huggingface.co/Xylolabs/NemoChonk-Flash-422B-A24B-Preview-GGUF
- ERNIE 5.5 Flash 82.84GB; same next word 72.97% to 84.04% of the time: https://huggingface.co/Xylolabs/ERNIE-5.5-Flash-Preview-GGUF

## One 96GB card vs four 24GB cards vs 128GB unified memory
- RTX PRO 6000 Max-Q $16,290: https://gpuprix.com/us/gpus/rtx-pro-6000-blackwell
- Used RTX 3090 asking $1,899, so four are $7,596: https://rigprice.com/gpu/rtx-3090/
- Nano on one owner's Max-Q, 180 tok/s or more: https://huggingface.co/willyb23/NemoChonk-Nano-95B-RTX-PRO-6000-vLLM
- Four at 350W is 1,400W; the full power RTX PRO 6000 is 600W: https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/
- Nano in Strata: RTX PRO 6000 344, M5 Max 109, DGX Spark 45.5 tok/s: https://github.com/Niko1221/Strata/releases
- Viewer comment on our uncensored video: "what would you run on a 96gb max-q? one can dream".

## Which model to load on your 96GB card tonight
- $16,290 minus $1,899 is $14,391.
- Nano fills 58 of 96GB, so 38 (40%) stays empty.
{% endraw %}
