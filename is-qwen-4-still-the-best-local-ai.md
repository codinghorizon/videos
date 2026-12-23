---
layout: default
title: "Is Qwen 4 Still The Best Local AI?"
permalink: /is-qwen-4-still-the-best-local-ai/
date: 2026-12-23
---

# Is Qwen 4 Still The Best Local AI?

{% raw %}
Every page read 23 December 2026. Nothing here was run by us: every speed and score belongs to the
project, company or person named beside it. Speeds are only compared inside one card. "Our sum" marks the
few figures worked out from two sourced ones.

## Qwen 4 35B is no longer the best local AI
- Artificial Analysis Intelligence Index v5.1, highest thinking effort: Mistral 5 Nano 33, Muse Glimmer 1.5 31, Qwen 4 35B 24. No score for Cascade 3: https://artificialanalysis.ai/leaderboards/models
- Used RTX 3060 12GB, asking price $395: https://rigprice.com/gpu/rtx-3060-12gb/

## Qwen 4 35B vs three new local AI models
- Qwen 4: 35B parameters, about 3B active, Apache 2.0: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Muse Glimmer 1.5: 30B, dense, Apache 2.0: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- Mistral 5 Nano: about 95B total, 6.7B active, a preview dated 17 December: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Cascade 3: 30B, about 3B active: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B

## Quality: both new models beat Qwen 4 on the independent score
- Index as above. Terminal Bench 4.1: Glimmer 34.8, Nano 32.8, Qwen 21.2. FrontierCode: Nano 28.2, Glimmer 26.2, Qwen 16.1. Non-hallucination, higher is better: Nano 82.4, Qwen 79.6, Glimmer 66.1. All independent, all full size models: https://artificialanalysis.ai/leaderboards/models · https://artificialanalysis.ai/models/mistral-5-0-nano

## Speed: Qwen 4 is still the fastest on the same card
- RTX 3060 12GB, Strata's own published runs: Qwen small (Compact) pack 76.4 tok/s in a PC with 16GB of RAM (v0.2.32); Nano small (Compact) pack 54.8 (v0.2.36); Glimmer 2 bit (IQ2_XS) 43 (v0.2.38): https://github.com/Niko1221/Strata/releases
- The bigger Qwen file (Q3_K_XXS, 14.46GB): 144 to 146 tok/s on the RTX 3060, about 64GB of RAM: https://github.com/Niko1221/Strata/releases
- Reading at five to ten tokens a second is our rounding of ordinary reading speed.

## The slowest model can finish the job first
- Tokens written per index task: Qwen 279,000, Nano 137,000, Glimmer 74,500. Qwen with thinking off scores 14, non-hallucination 49.4: https://artificialanalysis.ai/leaderboards/models
- Our sum, RTX 3060: 74,500 / 43 = 28.9 minutes; 137,000 / 54.8 = 41.7; 279,000 / 76.4 = 60.9. Leaves out prompt reading; the token counts are from the full size models at maximum effort.
- RTX 3090, Strata: Glimmer 4 bit 93 tok/s, Qwen Q3_K_XXS 379. Our sum: 13.4 and 12.3 minutes: https://github.com/Niko1221/Strata/releases

## Does Mistral 5 Nano really run on 12GB?
- Nano small pack 38.15GB, 10GB of video memory at least and 32GB of RAM; better (Ultra) pack 50.70GB and 48GB of RAM: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- Our sum: 38.15 - 12 = 26.15, said as twenty six.
- Mistral's own page, required hardware "1x H100 or 1x H200 (FP8)": https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Glimmer 2 bit: 10.99GB download, 8.30GB on the card, 2.69GB in RAM: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Qwen small pack 11.49GB plus an 11.52GB lookup table in RAM; same next word as the full model 89.3% of the time: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata

## Context: all four promise a million tokens
- About a million tokens each: the four model pages above.
- Strata's starting context for Nano on 12 to 16GB cards, 32,768 to 65,536: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- Long medical records test (MLCR), pass rate out of 100: Glimmer 23.3, Qwen 5.6. No Nano or Cascade figure found: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B

## Licenses: two are simple and one has a catch
- Apache 2.0: the Qwen 4 and Muse Glimmer 1.5 pages above.
- OpenMDW 1.1, the patent or copyright lawsuit clause: https://openmdw.ai/license/1-1/
- Mistral's modified MIT license, clause 2: a separate commercial license for a Model as a Service business, or above 1 billion US dollars of revenue over 12 months: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md

## Nvidia Cascade-3 is the one I'd skip for now
- Nvidia's own table: SWE-bench Verified, Cascade 3 75.7, "Muse Glimmer-30B" 76.0. Beside Qwen 4 on six other tests, Cascade wins NL2Repo and Qwen wins five. Text only: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
- Compressed files 18.09GB to 33.59GB: https://huggingface.co/bartowski/Nemotron-Labs-Cascade-3-30B-A3B-GGUF
- RTX 4060 8GB with 32GB of RAM, one uploader, llama.cpp: Qwen 49.8 tok/s, Cascade 39.0: https://huggingface.co/PatriotOSS/Patriot-Qwen4-35B-A3B-GGUF · https://huggingface.co/PatriotOSS/Patriot-Nemotron-Cascade-3-30B-A3B-GGUF

## Best local AI for 8GB: Qwen 4 keeps the crown
- The same RTX 4060 run, 49.8 tok/s: https://huggingface.co/PatriotOSS/Patriot-Qwen4-35B-A3B-GGUF
- Nano small pack on an RTX 4060, 26.50 tok/s: https://github.com/Niko1221/Strata/releases ; its page asks for 10GB of video memory: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata

## Best local AI for 12GB: Muse Glimmer 1.5
- 2 bit file 10.99GB, 8.30GB on the card, 1.88GB helper (drafter), 95.9% of the original's average across three tests, the maker of the file's own figure: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Our sum: 12 - 8.30 - 1.88 = 1.82GB left.
- One owner, 15.7GB file on an RTX 3060, 3.9 tok/s: https://note.com/brave_ruff9757/n/n23b1a5e0f9ca
- 43 tok/s: https://github.com/Niko1221/Strata/releases . Price: https://rigprice.com/gpu/rtx-3060-12gb/

## Best local AI for 16GB: Glimmer again
- Viewer comment on our own video "How Close Is Local AI To Claude?" (RTX 5060 Ti, 16GB, coding): their words are “I'm more concerned with quality than speed”.
- 3 bit file (IQ3_S) 10.75GB on the card, 98.8%: https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF . Our sum: 16 - 10.75 - 1.88 = 3.37GB left.
- RTX 5060 Ti 16GB, Strata: Glimmer 58, Nano better pack 58.6: https://github.com/Niko1221/Strata/releases
- Used RTX 5060 Ti 16GB, $805; 805 / 395 = 2.04: https://rigprice.com/gpu/rtx-5060-ti-16gb/

## Best local AI for 24GB and up: Mistral 5 Nano
- AutomationBench, zero for a broken rule: Nano 75.2, Glimmer 54.7: https://artificialanalysis.ai/evaluations/automationbench-aa
- RTX 3090 with 48GB of RAM, Nano better pack 119.7 tok/s: https://github.com/Niko1221/Strata/releases
- Glimmer 4 bit file 15.69GB: https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF
- Used RTX 3090, $1,899; 1,899 - 395 = 1,504: https://rigprice.com/gpu/rtx-3090/

## Who should switch from Qwen 4 today
- Every figure repeats one above.

## Photos
- RTX 3060: Qurren, CC BY SA 4.0, Wikimedia Commons. RTX 5060 Ti: FreeMediaKid!, CC BY SA 4.0, Wikimedia Commons. RTX 3090: PantheraLeo1359531, CC BY 4.0, Wikimedia Commons. RTX 4060: MSI press photo. RAM: Smial, FAL, Wikimedia Commons.

## Rechecked before the render, 23 December 2026, 23:06 UK
- RigPrice going rates move during the day. The recording and the captures use the reading from earlier on 23 December ($395, $805, $1,899). At 23:06 the pages showed $390, $829 and $1,899. "More than double" still holds (829 / 390 = 2.13): https://rigprice.com/gpu/rtx-3060-12gb/
- Mistral 5 Nano is still a preview; no finished version is on Mistral's page: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Nvidia's Cascade 3 page was updated at 22:19; its text and table are unchanged (75.7, and 76.0 for the older Glimmer): https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
- Strata 0.2.41 came out at 20:07. It gives no new RTX 3060, 4060, 5060 Ti or 3090 figure for the runs quoted here; it says Nano's Windows speed with help from normal RAM can be up to 86 percent faster: https://github.com/Niko1221/Strata/releases
{% endraw %}
