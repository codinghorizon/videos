---
layout: default
title: "Qwen 4 35B vs Qwen 3.8 27B For Local AI"
permalink: /qwen-4-35b-vs-qwen-3-8-27b-local-ai/
date: 2026-12-05
---

# Qwen 4 35B vs Qwen 3.8 27B For Local AI

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-04, the day Qwen4-35B-A3B
was released. We did not run either model ourselves; every speed and score below is somebody
else's published measurement, and "our maths" marks arithmetic we did on published figures.

## Qwen 4 35B on a 24GB card

- Used RTX 3090 24GB, about $2,000 (RigPrice going rate $1,997, 2026-12-04): https://rigprice.com/gpu/rtx-3090/
- Qwen 3.8 27B solves more jobs (111 vs 106 of 136): The Dark Factory, https://youtu.be/hiKaZa2NZjY

## Only three billion weights at a time

- Qwen4-35B-A3B: 35B total, 3B active, 256 experts (8 routed + 1 shared), 20B n-gram embedding, 1,048,576 native context, Apache 2.0: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Qwen3.8-27B: dense, every weight active, 262,144 native context: https://huggingface.co/Qwen/Qwen3.8-27B
- 3B is a ninth of 27B (our maths).

## The speed headline holds up

- 169.5 vs 31.1 tok/s on an M5 Max MacBook Pro with MLX (5.5x, our maths): Alex Grankin, https://youtu.be/dPk6Mez9Jgo and https://theaibridges.com/resources/qwen-4-cheat-sheet
- 91.2 tok/s on M5 Max in llama.cpp: Unsloth, https://unsloth.ai/docs/models/qwen4
- 125 vs 38 tok/s on a rented 48GB NVIDIA card (L40S): Morgans Code, https://youtu.be/jWsGKNuWTXs
- RTX 5090 174.9 tok/s: Unsloth, https://unsloth.ai/docs/models/qwen4 ; about 224 with the MTP draft head: RepoChad, https://youtu.be/vnqu5nyuyCY
- 10,000 thinking tokens: 5:21 at 31.1 tok/s, 59 s at 169.5 tok/s (our maths).

## The jobs the fast model misses

- 136 blind-graded jobs, one try each; Q4_K_M: Qwen 4 solved 106, Qwen 3.8 27B 111; tokens per solved job 8,341 vs 10,413: The Dark Factory, https://youtu.be/hiKaZa2NZjY
- Seconds per correct answer 67 vs 274 (our maths: 8,341 / 125 and 10,413 / 38, Morgans Code's 48GB-card speeds).

## Where the new model actually wins

- Qwen's own chart: 10 of 12 benchmarks, DeepSWE 61.8 vs 42.2, GPQA 86.9 vs 89.2 (via RepoChad): https://youtu.be/vnqu5nyuyCY
- Artificial Analysis index 25 vs 20; 15-feature spec returned 14 to 15 features, short prompt about 4: Morgans Code, https://youtu.be/jWsGKNuWTXs

## The download is twice the size

- Unsloth UD-IQ4_XS 32GB: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Qwen3.8-27B UD-Q4_K_M 16.6GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- n-gram table about 11.5GB at 4-bit (RepoChad); llama.cpp loads it from disk: https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF ; Unsloth moves it to RAM: https://unsloth.ai/docs/models/qwen4
- About 20.5GB on the card (our maths, 32 - 11.5). About 20GB in use on a 24GB card, 12GB system RAM for the phrase book: Morgans Code, https://youtu.be/jWsGKNuWTXs

## Why it still holds more conversation

- KV cache per token, our maths from the model cards: Qwen 3.8 27B 16 layers x 4 KV heads x 256 dim x 2 (K and V) x 2 bytes = 65,536 B (64KB); Qwen 4 10 layers x 2 heads x 256 x 2 x 2 = 20,480 B (about 20KB) plus the sparse-attention indexer key.
- Tokens per spare GB: about 15,000 vs over 40,000 (our maths).
- Spare on 24GB: 24 - 16.6 = 7.4GB vs 24 - 20.5 = 3.5GB (our maths).
- 22GB in use at 128K tokens: Morgans Code, https://youtu.be/jWsGKNuWTXs

## Full context on twenty four gigabytes

- 1M tokens x 20,480 B = more than 21GB of 16-bit cache (our maths).
- 999,000 tokens read on a 48GB card, all three hidden facts found: Morgans Code, https://youtu.be/jWsGKNuWTXs
- At 262,144 tokens: under 6GB (5.37GB) vs 17.18GB (our maths).

## Reading long prompts

- RTX 3090, early Strata source build 0.1.73, full UD-Q4_K_M file: prompt 4,078.55 tok/s at 4K, 4,414.50 at 16K: https://raw.githubusercontent.com/Niko1221/Strata/main/docs/COMMUNITY_BENCHMARKS.md
- 128,000 tokens at 4,414.50 tok/s is about 30 s (our maths).
- Writing fell from 82 tok/s to about 30 at 128K on a 24GB L4 card: Morgans Code, https://youtu.be/jWsGKNuWTXs
- Memory speed (bars drawn to scale, no figures on screen): NVIDIA L4 300 GB/s (https://www.nvidia.com/en-us/data-center/l4/), RTX 4060 Ti 288 GB/s (https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4060-4060ti/), RTX 3090 936 GB/s (https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3090-3090ti/). So the L4 is about a 4060 Ti, and a 3090 has about 3x the memory speed for writing.

## Strata and the smaller cards

- Strata 0.2.26 added Qwen4-35B-A3B on 2026-12-04; packs Compact 11.49GB, Balanced 22.64GB, Ultra 28.08GB: https://github.com/Niko1221/Strata , https://github.com/Niko1221/Strata/releases , https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md
- RTX 3090 143.65 tok/s; Radeon VII 16GB 3-bit pack 49.9 tok/s: https://raw.githubusercontent.com/Niko1221/Strata/main/docs/COMMUNITY_BENCHMARKS.md
- Unsloth expert cache on a 128GB-RAM machine: 16GB card about 127 tok/s, 8GB card about 95: https://unsloth.ai/docs/models/qwen4 (via RepoChad)
- RTX 4080 about 4x slower decode on the release: https://github.com/Niko1221/Strata/issues/7925

## Eight and twelve gigabyte cards

- Qwen3.8-27B UD-IQ3_XXS 10.9GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- Used RTX 3060 12GB $400 (RigPrice): https://rigprice.com/gpu/rtx-3060-12gb/ ; $33 per GB (our maths, 400 / 12)

## Sixteen gigabyte cards

- Used RTX 5060 Ti 16GB $810 (RigPrice): https://rigprice.com/gpu/rtx-5060-ti-16gb/
- Qwen3.8-27B UD-IQ4_XS 14.4GB: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF

## Twenty four gigabyte cards

- Used RTX 3090 $1,997: https://rigprice.com/gpu/rtx-3090/ ; $13.90 per tok/s (our maths, 1997 / 143.65)
- Used RTX 4090 $3,650: https://rigprice.com/gpu/rtx-4090/

## Who should stay on the twenty seven B

- Both models together about 37GB (our maths, 20.5 + 16.6), so a 48GB card holds both.

### Not checked

- r/LocalLLaMA threads could not be read (Reddit refused automated access on 2026-12-04).
- No allowed source publishes a measured Qwen 3.8 27B prompt-reading speed; the prefill comparison is our compute maths.
- The RTX 3090 Strata figures come from an early source build (0.1.73) with the full file, not the released packs.
{% endraw %}
