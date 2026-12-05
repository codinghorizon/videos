---
layout: default
title: "Qwen 4 35B At 1-Bit Fits On An 8GB GPU"
permalink: /qwen-4-35b-1-bit-8gb-gpu/
date: 2026-12-05
---

# Qwen 4 35B At 1-Bit Fits On An 8GB GPU

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-05. We did not run any of these
files ourselves; every speed and score below is somebody else's published measurement, and "our maths"
marks arithmetic we did on published figures.

## Qwen 4 35B at 1-bit on an 8GB GPU

- 1-bit 34 vs 4-bit 36 tok/s on an RTX 5060 Ti held to 8GB, llama.cpp b12973 (4-bit file: Unsloth UD-Q4_K_M, 35GB with the engram table): Tech With Hayden, https://youtu.be/eJT4aG2ebTE
- 1-bit solved 98 of 136 jobs, 4-bit Q4_K_M 106: The Dark Factory, https://youtu.be/hiKaZa2NZjY

## The full model is 113.68 gigabytes

- Full BF16 safetensors 113.68GB (33 shards): https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/main
- 35B total, 3B active, 20B n-gram embedding ("phrase book"), 2B MTP draft head: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Unsloth UD-IQ1_S: 9.75GB weights + 11.52GB engram table = 21.3GB download; UD-Q2_K_XL 16.16GB; UD-IQ3_XXS 17.21GB; UD-IQ4_XS 20.52GB; UD-Q4_K_M 23.66GB; Q5 and up carry a larger engram table: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- 21.3 / 113.68 = 18.7%, under a fifth (our maths). 9.75GB vs an 8GB card (8 GiB = 8.59GB): about 1.2GB over (our maths).

## Why a 35B model runs on 8 gigabytes

- 256 experts, 8 routed + 1 shared per token; 40 layers, full attention every 4th (10 layers), 2 KV heads, head dim 256: https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json
- llama.cpp --n-cpu-moe N keeps the MoE (expert) weights of the first N layers on the CPU: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md

## Strata, llama.cpp and the engines that run it

- llama.cpp build from 2026-12-04 or later needed; Ollama 61.9 vs llama.cpp 149.9 tok/s on a 3090 (different 4-bit files): RepoChad, https://youtu.be/B7PYUpaOjJs
- Strata 0.2.26 added Qwen4-35B-A3B (2026-12-04); 0.2.28 (2026-12-05); packs start on a 6GB GPU or a 16GB Mac; Compact pack 11.49GB, 34.5GB download in total; Strata keeps 1.5GB of VRAM free on Windows display cards: https://github.com/Niko1221/Strata/releases , https://github.com/Niko1221/Strata , https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata

## One bit vs four bit on an 8 gigabyte card

- 8GB: 1-bit 34 / 28 / 25 tok/s, 4-bit 36 / 30 / 26 at 0K / 64K / 128K context: Tech With Hayden, https://youtu.be/eJT4aG2ebTE
- Owner run listed in RepoChad's guide: 8GB card + 32GB RAM, UD-IQ4_XS about 40 tok/s with MoE cache and MTP: https://youtu.be/B7PYUpaOjJs
- Reading speed 5 to 10 tokens a second (common estimate used across the channel).

## What 1-bit gives up on real jobs

- 136 blind-graded jobs, one try: 1-bit UD-IQ1_S 98, 2-bit UD-Q2_K_XL 107, 4-bit Q4_K_M (ggml-org) 106; 8 lost = one in 17 (our maths): The Dark Factory, https://youtu.be/hiKaZa2NZjY
- Unsloth accuracy: BF16 95.3%, UD-IQ4_XS 95.2%, UD-IQ2_XS 93.8%, UD-IQ1_M 93.4%, UD-IQ1_S 89.6% (only file more than 2 points down): https://unsloth.ai/docs/models/qwen4

## Where the one bit file breaks

- 26 browser apps and games, graded blind: broken 2 (4-bit), 6 (2-bit), 8 (1-bit); games 5 of 6 broken at 1-bit; 1-bit with presence_penalty 1.5: 13 broken; HumanEval+ 137 (1-bit), 141 (4-bit), 142 (1-bit with presence_penalty 1.5) of 164: Tech With Hayden, https://youtu.be/eJT4aG2ebTE
- presence_penalty 1.5 for small quants because they sometimes loop; tool calling UD-IQ1_S -5.2 points: https://unsloth.ai/docs/models/qwen4

## The one bit file burns more tokens per right answer

- Tokens per job 6,613 (1-bit) vs 6,501 (4-bit); per passed job 9,177 vs 8,341: The Dark Factory, https://youtu.be/hiKaZa2NZjY
- 9,177 / 8,341 = 1.10, about 10% more; 9,177 / 34 = 270 s; 8,341 / 36 = 232 s (our maths).

## The KV cache doesn't shrink with the bits

- About 25 KiB per token at 16-bit with MTP on; about 136K context on a 24GB card with UD-IQ4_XS; quantized KV slower on NVIDIA at long context until llama.cpp PR #33682: RepoChad, https://youtu.be/B7PYUpaOjJs and https://github.com/ggml-org/llama.cpp/pull/33682
- 25,600 bytes x 32,768 = 0.84GB; x 131,072 = 3.36GB; x 1,048,576 = 26.8GB (our maths). 3.36 / 8.59 = 39% of an 8GB card (our maths).

## How long you wait for the first word

- Prompt reading (pp4096) on Unsloth's test card: UD-IQ1_S 6,887, UD-IQ4_XS 6,148, UD-Q4_K_XL 7,533 tok/s: https://unsloth.ai/docs/models/qwen4
- 16GB M4 Mac mini, UD-IQ1_S: 33.9 tok/s writing, 256.5 tok/s reading a 128-token prompt: Hack-Log, https://note.com/hacklog_stealth/n/n2a75dd40ebf2?hl=en ; 10,000 / 256.5 = 39 s (our maths)
- Radeon VII 16GB on Strata, UD-IQ3_XXS pack: 515.1 tok/s reading at 16K; 16,384 / 515.1 = 32 s (our maths): https://raw.githubusercontent.com/Niko1221/Strata/main/docs/COMMUNITY_BENCHMARKS.md

## Is Strata doable on 8 gigabytes?

- Viewer comment under our RTX 5060 vs 5070 vs 5080 vs 5090 video: "I have an rtx 5060 8gb with 32gb ddr5".
- Strata: every pack starts on a 6GB card; 1.5GB kept free on Windows display cards (8 - 1.5 = 6.5GB): https://github.com/Niko1221/Strata
- UD-Q4_K_M 23.66GB weights; 23.66 - 8 = about 16GB in RAM (our maths).
- UD-IQ2_XS 93.8% vs UD-IQ1_S 89.6%; UD-IQ2_XS 12.95GB vs UD-IQ1_S 9.75GB = 3.2GB bigger: https://unsloth.ai/docs/models/qwen4 , https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

## Where 1-bit finally pays: 16 gigabytes

- 16GB: 1-bit 101 tok/s, 4-bit 43: Tech With Hayden, https://youtu.be/eJT4aG2ebTE
- 9,177 / 101 = 91 s; 8,341 / 43 = 194 s (our maths).
- Used RTX 5060 Ti 16GB asking about $810; $810 / 16 = $51 per GB: https://rigprice.com/gpu/rtx-5060-ti-16gb/

## Which Qwen 4 35B quant for 12 and 24 gigabytes

- 12GB: 1-bit 60 tok/s, 4-bit 40: Tech With Hayden, https://youtu.be/eJT4aG2ebTE
- Used RTX 3060 12GB asking about $400; $33 per GB: https://rigprice.com/gpu/rtx-3060-12gb/
- Owner run in RepoChad's guide: 24GB card, UD-IQ4_XS about 147 tok/s with one draft token, about 136K context at 16-bit: https://youtu.be/B7PYUpaOjJs
- Used RTX 3090 asking about $1,999; $83 per GB: https://rigprice.com/gpu/rtx-3090/

## What a Mac should run

- Unsloth: "For 12GB RAM+VRAM devices, use UD-IQ2_XXS"; MLX 4-bit file 34.0GB: https://unsloth.ai/docs/models/qwen4
- Mac mini M6 32GB/256GB $1,299; $40.59 per GB: https://www.apple.com/shop/buy-mac/mac-mini/m6-chip-12-core-cpu-12-core-gpu-32gb-memory-256gb-storage
- RTX 5060 8GB, cheapest new sold by Newegg, $459.99: https://www.newegg.com/p/pl?d=rtx+5060+8gb&N=100007709&Order=1

### Not checked

- No source measures Strata's speed on an 8GB card; the video says so.
- RigPrice figures are asking prices, not sale prices.
- The 8GB and 12GB runs are a 16GB card held to those sizes, not real 8GB and 12GB cards.
- "Reading leans on compute more than memory" is general knowledge, not from a cited page.
{% endraw %}
