---
layout: default
title: "Nvidia's Tiny 4B AI Just Beat A 35B?"
permalink: /nvidia-dory-2-4b-local-ai/
date: 2026-12-29
---

# Nvidia's Tiny 4B AI Just Beat A 35B?

{% raw %}
SYSTEM: dashboard, black, teal #45A7C0, standard. Instrument: the loop track.

Every page read 28 December 2026. Nothing here was run by us: every speed and score belongs to the
project, company or person named beside it. "Our sum" marks figures worked out from sourced ones.

## Nvidia's 4B edges past a 35B, on Nvidia's tests
- Dory 2.0 4B, released 22 December 2026. Average over 13 tests at one, two, three and four loops: 43.30, 55.04, 57.84, 58.56 (said as 58.6). Qwen 3.6 35B-A3B 58.36 (said as 58.4). Qwen 4 is not on the chart: https://research.nvidia.com/labs/nemotron/dory2.0/
- The same table: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## What a looped AI model actually does
- 14 layers, then a middle block of 24, then 14: 52 in the file. Only the middle block repeats: https://research.nvidia.com/labs/nemotron/dory2.0/
- Our sum: 14 + 4 x 24 + 14 = 124 layers of work at four loops.

## One loop, two loops, four loops: what each one gains
- Qwen 3.5 4B averages 45.04, Qwen 3.5 9B 50.51, Gemma 4 12B 50.03, Gemma 4 26B 56.25: https://research.nvidia.com/labs/nemotron/dory2.0/
- Our sum: the second loop is 11.74 of the 15.26 points looping adds, 76.9%, said as three quarters. The fourth adds 0.72.
- SWE-bench Verified by loop: 47.1, 61.5, 64.1, 65.5. Nvidia recommends starting at two loops: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## Did a 4B really beat a 35B?
- One run per setting, on the full size file: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
- Our count from Nvidia's table, against Qwen 3.6 35B-A3B at four loops, six wins: τ³-Banking, AIME 2025, AIME 2026, IMO, IFBench, AA-LCR. Seven losses: GDPval, Terminal-Bench 2.1, HLE, GPQA, SciCode, LiveCodeBench, SWE-bench Verified.
- Against every model on the chart it wins five: Gemma 4 26B scores 77.9 on IFBench, Dory 76.0.
- At two loops it wins three (τ³-Banking, IFBench, AA-LCR) and averages 3.32 points less.

## Math and following instructions: the 4B wins
- Dory at two loops, at four, then Qwen 3.6 35B-A3B. AIME 2025: 91.4, 94.6, 92.0. AIME 2026: 89.6, 93.4, 92.1. IMO: 76.6, 82.8, 80.4. IFBench: 72.7, 76.0, 57.4. AA-LCR: 69.2, 73.0, 68.5. τ³-Banking: 18.4, 19.7, 9.5: https://research.nvidia.com/labs/nemotron/dory2.0/
- 256K context: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## Facts and long jobs: the 35B wins
- Dory at four loops, then Qwen 3.6 35B-A3B. GPQA: 75.6, 85.4. Terminal-Bench 2.1: 30.1, 43.4. SciCode: 35.2, 37.2. LiveCodeBench: 77.4, 79.3. SWE-bench Verified: 65.5, 69.9: https://research.nvidia.com/labs/nemotron/dory2.0/
- "8b models are kinda dumb" is a viewer's comment on one of our own videos.

## How much slower each loop makes it
- Q4_K_M on an M5 Pro Mac: 80, 55, 42 and 34 tok/s at one to four loops: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- Tokens written, against one loop: 34%, 42% and 44% fewer at two, three and four: https://research.nvidia.com/labs/nemotron/dory2.0/
- RTX 3080, a 2.7GB DMix file, about 85 tok/s at two loops: https://huggingface.co/HollowRose/Dory2.0-4B-GGUF
- Reading speed on the same M5 Pro Mac at one to four loops: 1,294, 874, 659, 529 tok/s: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF . Our sum: 30,000 / 529 = 57 seconds.
- Our sums, for an answer of 1,000 tokens at one loop: 1000/80 = 12.5 s; 660/55 = 12.0 s; 560/34 = 16.5 s.

## Can you run Dory on a 4GB card?
- Files: BF16 8.24GB: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
- Q4_K_M about 2.7GB. Memory in use at 8K context, one to four loops: 3.0, 3.1, 3.2, 3.3GB; at 32K: 3.6, 4.0, 4.4, 4.9GB: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- RTX 2050 4GB laptop, 12.17 tok/s, Q4_K_M, loops not stated: https://huggingface.co/harsh8001/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- GTX 1650 Max-Q with the full size file: no layers would load on the card, 2.07 tok/s: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF/discussions/1

## Dory on a 6GB card is the sweet spot
- RTX 3050 6GB, about 30 tok/s, two loops, 32K context, all on the card: https://github.com/fartwhif/dory2dmix
- Q5_K_M 3.0GB. Two loops to four at 32K: 4.0 to 4.9GB: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- Keeping only the last loop's cache at four loops: AA-LCR 73.0 to 67.3, the largest drop: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## On 8GB, check your RAM first
- Q8_0 4.39GB: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- Qwen 4 35B: 26.8GB download, 24GB of RAM minimum, 49.8 tok/s on an RTX 4060 8GB with 32GB of RAM and hand-set flags (20.3 on automatic): https://huggingface.co/PatriotOSS/Patriot-Qwen4-35B-A3B-GGUF

## Dory vs Qwen 4 35B: the small tests disagree
- Amplify Imagination, M4 Pro Mac mini 24GB. Thinking off: Qwen 4 6 of 8 in 3:08, Dory at four loops 4 of 8 in 11:54. Thinking on with higher limits: Dory 5: https://youtu.be/ls9EJT586RI
- AI With Rithesh: Dory 8 bit at four loops 7 of 7 in 81 minutes, Qwen 4 at 3 bit 4 of 7 in 19 minutes with a smaller answer limit: https://youtu.be/np2NVN36k80
- The dory2-metal developer's QuixBugs run: 10 of 40 at one loop, 28 of 40 at four, one try each, a median of 11 turns against 5: https://github.com/maralski/dory2-metal
- Nobody found who repeated all 13 tests.

## Nvidia hasn't scored the small file
- NVFP4, 3.50GB; its page says the scores are the BF16 model's: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4
- GSM test, 189 of 200 for both files; tool calls 299 against 298 of 400; strict instructions 134 against 134 of 200; with half the room to think, 171 against 177. The maker advises 16,384 tokens of context for hard questions, about 3.4GB at two loops by their estimate: https://huggingface.co/Me-Daniel/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF

## Does Dory work in Ollama, LM Studio or llama.cpp?
- The llama.cpp support is an open draft: https://github.com/ggml-org/llama.cpp/pull/32766
- Normal llama.cpp, Ollama and LM Studio can't load it yet: https://huggingface.co/HollowRose/Dory2.0-4B-GGUF
- Unofficial Ollama upload: https://ollama.com/robit/nemotron-labs-dory2.0-4b
- Nvidia's build steps cover Linux and Apple Silicon; four loops is the default: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF
- dory2-metal, two commands, 8.2GB download: https://github.com/maralski/dory2-metal
- Strata starts at 6GB cards and lists no Dory: https://github.com/Niko1221/Strata
- OpenMDW-1.1, commercial use allowed; English; text only: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## Who should try Dory, and who should wait
- RTX 3060 12GB, used, $400: https://rigprice.com/gpu/rtx-3060-12gb/ . Our sum: 400 / 12 = $33 per gigabyte.
- Qwen 3.5 9B at 4 bit is 5.7GB. Nvidia's averages: 50.51, against Dory's 55.04 at two loops: https://research.nvidia.com/labs/nemotron/dory2.0/
- Strata's own loop add-on for Qwen 4: quality about the same over 36 prompts, about a third slower on an M5 Max: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata

## Rechecked 29 December 2026, before the render
- llama.cpp pull request 32766: still open, still a draft.
- HollowRose's page still says normal llama.cpp, Ollama and LM Studio can't load Dory; 85 tok/s on an RTX 3080 at two loops unchanged.
- The unofficial Ollama upload is still there with no readme and nothing that says it runs.
- Nvidia's page still gives build steps for Linux and Apple Silicon only. The model's config sets four loops (n_recurrent_loops 4); its commands pass two.
- dory2-metal: still a brew install and a pull, 8.2GB download, Apple silicon, macOS 14 or later.
- Strata 0.2.44: Qwen 4 35B still starts at a 6GB card, no Dory listed.
- RTX 3060 12GB used: still $400 on RigPrice (63 listings).
{% endraw %}
