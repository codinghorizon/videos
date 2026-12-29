---
layout: default
title: "You're Probably Running The Wrong Local AI Model"
permalink: /wrong-local-ai-model-stop-using/
date: 2026-12-29
---

# You're Probably Running The Wrong Local AI Model

{% raw %}
Every page read 28 December 2026. Nothing here was run by us: every score, download count and speed belongs
to the person, project or company named beside it. "Our sum" marks figures worked out from sourced ones.

"Index" is Artificial Analysis's Progress Index, which tests the full size model. "Leaderboard" is OpenEvals'
local LLM leaderboard, which tests the exact file.

## Ollama's most downloaded model scores 133
- Index: Llama 3.1 8B 133.1, Qwen 4 35B 304.7: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- Llama 3.1 is first in Ollama's list sorted by popularity: https://ollama.com/library?sort=popular

## The popular model is popular because it's old
- Llama 3.1, 122.2M pulls across all sizes; the top ten also holds Llama 3.2, Qwen 2.5 and Gemma 2: https://ollama.com/library?sort=popular
- Qwen3 14B, 10,646,319 downloads in the last month: https://huggingface.co/Qwen/Qwen3-14B
- How the index puts models from different years on one scale: https://artificialanalysis.ai/methodology/progress-index
- The leaderboard that tests exact files: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

## A tiny model on a big graphics card
- Llama 3.2 3B is a 2.0GB file, 90.6M pulls for the family: https://ollama.com/library/llama3.2
- Index: Llama 3.2 3B 122.1, Nanbeige 4.3 3B 280.9: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- Leaderboard: Nanbeige 4.3 3B, Q8 file, 26.9: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

## A huge model squeezed until it breaks
- Leaderboard, Unsloth's Qwen 4 35B files: UD-Q4_K_XL 59.2, UD-IQ1_S 39.3. Our sum: 34% lower: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

## A chat model doing a coder's job
- FrontierCode 2.0: Gemma 4 31B 0, Gemma 4 26B 0, Qwen 4 35B 16.1, Muse Glimmer 1.5 26.2: https://artificialanalysis.ai/leaderboards/models

## Dense models crawl where an MoE flies
- One owner's M6 Mac mini, 32GB, LM Studio: Gemma 4 31B 7.5 tok/s, Gemma 4 26B 48.2 tok/s, exact files not listed. Our sum: 6.4 times: https://llamaperf.com/gpu/m6-32gb
- Index: Gemma 4 31B 252.9, 26B 243.2: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index

## Best local AI model for 8GB: delete Llama 3.1 8B
- Llama 3.1 8B file 4.9GB: https://ollama.com/library/llama3.1
- ISTA's Qwen 4 35B IQ3_S 16.61GB, plus a Q8 lookup table of 21.76GB that can stay on an SSD: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- Leaderboard: that file 59.55: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard
- Strata, free, MIT: https://github.com/Niko1221/Strata
- 8GB laptop, 32GB of RAM, Strata, UD-IQ4_XS: about 40 tok/s, 52 to 57 with the helper model: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/91
- 64K of context takes about 1.3GiB (our sum from the model's cache size), said as about one and a half gigabytes

## Best local AI model for 12GB: delete Qwen 3 14B
- Qwen3 14B file 9.3GB: https://ollama.com/library/qwen3
- RTX 3060 12GB: 35.1 tok/s, 12.1 at 32K context: https://computingforgeeks.com/best-gpu-under-500-ai/
- Index: Qwen3 14B 195.1, DeepSeek R1 14B 189.0, Muse Glimmer 1.5 323.4: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- R1 14B is a distill built on Qwen 2.5: https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-14B
- ISTA's Glimmer IQ2_XS 10.99GB, of which 8.30GB goes on the card. Our sum: 4.27GiB left of 12: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Leaderboard: that file 69.8; best Qwen 4 35B file 64.45: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard
- Strata's own test, RTX 3060, IQ2_XS: 26 tok/s, 43 with the 1.88GB helper: https://github.com/Niko1221/Strata/releases/tag/v0.2.38
- Used RTX 3060 12GB, going rate $400: https://rigprice.com/gpu/rtx-3060-12gb/

## Best local AI model for 16GB: delete gpt-oss 20B
- gpt-oss 20B file 14GB: https://ollama.com/library/gpt-oss
- RTX 5060 Ti: 94.6 tok/s: https://computingforgeeks.com/best-gpu-under-500-ai/
- Index 217.9; Terminal-Bench 4.1 score 0: https://artificialanalysis.ai/leaderboards/models
- ISTA's Glimmer IQ3_S 13.44GB, of which 10.75GB goes on the card. Our sum: 6.0GiB left of 16: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Leaderboard: IQ3_S 72.25 and IQ2_XS 69.8, shown as a tie. Terminal-Bench 4.1 per file, 50 tasks: IQ3_S 26, IQ2_XS 13: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard
- Strata's own test, RTX 5060 Ti, IQ3_S: 34 tok/s, 58 with the helper: https://github.com/Niko1221/Strata/releases/tag/v0.2.38
- Used RTX 5060 Ti 16GB $865, less $400 for a used RTX 3060, is $465 (our sum): https://rigprice.com/gpu/rtx-5060-ti-16gb/

## Best local AI model for 24GB: delete Qwen 2.5 Coder
- Qwen 2.5 Coder 32B file 20GB: https://ollama.com/library/qwen2.5-coder
- Index: Qwen 2.5 Coder 32B 158.8, Glimmer 323.4. Our sum: 164.6 apart: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- Unsloth's Glimmer UD-Q5_K_M 19.19GB. Our sum: 6.13GiB left of 24: https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF
- Leaderboard: that file 74.95, UD-Q4_K_XL 71.2: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard
- Strata's own test, RTX 3090, UD-Q4_K_XL: 45 tok/s, 93 with the helper: https://github.com/Niko1221/Strata/releases/tag/v0.2.38

## Best local AI model for 32GB and up: delete Llama 3.3 70B
- Llama 3.3 70B file 43GB: https://ollama.com/library/llama3.3
- Index: Llama 3.3 70B 164.6, Mistral 5 Nano 323.7: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- 95B parameters, about 7B active, preview, licence terms: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- ISTA's IQ3_S 39.97GB. Our sum: about 8.6GiB in normal RAM at 262K context on a 32GB card: https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF
- Leaderboard: that file 75.15: https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard
- Strata's own test, RTX 5090, IQ3_S: 221.0 tok/s, 333.0 with the helper: https://github.com/Niko1221/Strata/releases/tag/v0.2.44
- Answers not made up: Nano 82.4, Glimmer 66.1: https://artificialanalysis.ai/leaderboards/models
- Used RTX 5090, going rate $7,500: https://rigprice.com/gpu/rtx-5090/

## Best local AI model for a Mac: delete Gemma 3 27B
- Gemma 3 27B file 17GB: https://ollama.com/library/gemma3
- Index 161.3: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- M6, 32GB: Gemma 3 27B 8.9 tok/s; Qwen 4 35B UD-Q4_K_M in Splash 50, and 63.0 with a helper: https://llamaperf.com/gpu/m6-32gb
- UD-Q4_K_M 23.66GB, UD-Q3_K_XL 19.36GB: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- A Mac up to 32GB lends about two thirds of its memory to graphics: https://www.artificialignorance.net/run-qwen4-35b-a3b-mac-apple-silicon/
- 24GB M5 MacBook, Splash, UD-Q3_K_XL: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/65

## Old models I would not delete
- Index: Qwen 3.8 27B 298.3, gpt-oss 120B 240.0: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- gpt-oss 120B, 1,332,389 downloads in the last month: https://huggingface.co/openai/gpt-oss-120b
- nomic-embed-text is second on Ollama, 102M pulls: https://ollama.com/library?sort=popular

## New models I'd wait on
- Cascade 3 30B-A3B, scores published by Nvidia: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
- Dory 2.0 4B, runs a shared block one to four times, scores published by Nvidia: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF

## Rechecked before render
Read again on 28 December 2026, 13:42 UK time. The 17 index scores used, Ollama's top two and their pull counts, Qwen3 14B's downloads, the three used card prices and the five M6 speeds had not changed. Strata's newest release was still v0.2.44. Artificial Analysis still had no score for Cascade 3.

Read again on 29 December 2026, about 08:25 UK time. Strata's newest release was still v0.2.44. The index scores used, Ollama's top eight and both download counts were the same, and Cascade 3 and Dory 2.0 still had no index score. RTX 3060 $400 and RTX 5090 $7,474 (said as about $7,500) stand. The used RTX 5060 Ti had moved to $845, so the step up is $445 where the recording says "about $465"; the picture carries the date it was read, 28 Dec 2026, so the line was kept. The OpenEvals leaderboard was not opened again on the 29th.
{% endraw %}
