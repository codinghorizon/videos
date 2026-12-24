---
layout: default
title: "You're Probably Running The Wrong Qwen 4 35B"
permalink: /which-qwen-4-35b-download-local-ai/
date: 2026-12-24
---

# You're Probably Running The Wrong Qwen 4 35B

{% raw %}
Every page read 24 December 2026. Nothing here was run by us: every score, drift and speed belongs to the
person, project or company named beside it. "Our sum" marks figures worked out from sourced ones.

## The wrong copy of Qwen 4 35B costs you twice
- Same test, overall score and memory at 64K context: ISTA IQ3_S 43.3 in 15.7GB, home-made NVFP4 (noctem-alveare) 38.5 in 20.8GB. Our sum: 5.1GB: https://stealthmodels.com/quantized/qwen4-35b-a3b

## What Q3, Q4, Q6 and Q8 actually mean
- Full precision weights 69.06GB, 35B total, about 3B active, 40 layers, released 4 December 2026, Apache 2.0: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Dynamic files (UD) keep more bits in the layers that matter: https://unsloth.ai/docs/models/qwen4
- ISTA-DASLab's own mixed files (GSQ-RCO): https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

## The download size is not the memory you need
- UD-Q4_K_XL: 24.72GB of model plus an 11.52GB lookup table (IQ4_NL), 36.2GB to download; the table can stay on an SSD: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF · https://unsloth.ai/docs/models/qwen4
- About 1GB per 100K tokens with a 4 bit cache. Our sum from the 64K, 128K and 256K memory columns: https://stealthmodels.com/quantized/qwen4-35b-a3b

## Where Qwen 4 35B quality really starts to drop
- Drift from the original (mean KLD): Q8_0 0.043, UD-Q5_K_XL 0.045, UD-Q4_K_XL 0.050, UD-IQ4_XS 0.063, UD-Q3_K_XL 0.067, UD-IQ3_XXS 0.080, UD-IQ2_M 0.110, UD-IQ2_XXS 0.198 (our sum: 3.96 times the Q4): https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/65
- Same tester, short tests: original 87.6, UD-IQ2_M 87.0. Forty minute coding job, six runs each, called directional: original 43.1, ISTA IQ3_XXS 35.2, UD-Q4_K_XL 33.7, UD-IQ2_M 6.6: same page
- Q8_0 38.2GB less UD-Q4_K_XL 24.72GB is 13.5GB (our sum): https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF

## Q8 and Q5 are the popular ways to waste memory
- UD-Q5_K_XL 27.84GB, 3.1GB more than UD-Q4_K_XL; at 1GB per 100K tokens that is about 300,000 tokens (our sum): pages above
- One owner's Q6_K 88.11 against UD-Q4_K_XL 84.67, two passes each, results overlapping: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/74

## NVFP4 files: what the 4-bit name doesn't tell you
- Nvidia's own file: vLLM or SGLang, Linux; its own scores level with the original. No independent test found: https://huggingface.co/nvidia/Qwen4-35B-A3B-NVFP4
- Home version scores and memory, and RTX 5090 speeds (UD-Q4_K_XL 158 to 172, NVFP4 158 to 162 tok/s): https://stealthmodels.com/quantized/qwen4-35b-a3b

## The file I recommended, and why I changed my mind
- ISTA IQ3_XXS general intelligence 35.5 against the original's 43.5: https://stealthmodels.com/quantized/qwen4-35b-a3b
- Hidden instructions obeyed: IQ3_XXS 26.2%, IQ3_S 3.7%, original 4.6%: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/discussions/74
- ISTA now recommends Q3_K, scored only by ISTA so far: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

## Best Qwen 4 35B for 8GB: a file that doesn't fit
- IQ3_S file 16.61GB, 15.11GB on the card: ISTA's page above
- Strata: free, MIT, moves the quiet parts to RAM: https://github.com/Niko1221/Strata
- Compact file looping (11.49GB); newer v3 file is bigger (15.3GB, release notes v0.2.30 https://github.com/Niko1221/Strata/releases/tag/v0.2.30, commit calls it QAT); no test found that shows the looping is fixed, and the makers have not answered: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata/discussions/14 · https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata/discussions/18
- 8GB laptop, 32GB RAM, Strata, UD-IQ4_XS, 192K context, 52 to 57 tok/s: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/91

## Best Qwen 4 35B for 12GB: don't pick the one that fits
- UD-IQ2_XXS 11.9GB; small files can loop: https://unsloth.ai/docs/models/qwen4
- RTX 3060 12GB, 32GB DDR4, IQ3_S, llama.cpp, 128K context, reasoning off, 80 to 85 tok/s: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/discussions/44
- Used RTX 3060 12GB, going rate $390: https://rigprice.com/gpu/rtx-3060-12gb/

## Best Qwen 4 35B for 16GB: nearly all of it fits
- RTX 4090 held to 16GB, 128K context: IQ3_S 6 of 40 layers out, about 110 tok/s; UD-Q4_K_XL 21 of 40 out, about 66. Overall 43.3 and 44.6: https://stealthmodels.com/quantized/qwen4-35b-a3b

## Best Qwen 4 35B for 24GB: one step up from the usual advice
- Unsloth's 24GB advice, UD-IQ4_XS: https://unsloth.ai/docs/models/qwen4
- SVG animation, seven runs: UD-Q4_K_XL 6 of 7, UD-IQ4_XS 1 of 7: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/65
- UD-Q4_K_XL 44.6 against UD-IQ4_XS 43.2; 4 of 40 layers out at 128K, about 113 tok/s: https://stealthmodels.com/quantized/qwen4-35b-a3b

## When a smaller file and more context wins
- 24GB card, IQ3_S: room for about 760K tokens, all on the card: https://stealthmodels.com/quantized/qwen4-35b-a3b

## Best Qwen 4 35B for 32GB, and what that step costs
- UD-Q4_K_XL on 32GB: 8.8GB left, about 740K tokens: https://stealthmodels.com/quantized/qwen4-35b-a3b
- Used RTX 3090 $1,899, used RTX 5090 $7,500, going rates; $5,601 is our sum: https://rigprice.com/gpu/rtx-3090/ · https://rigprice.com/gpu/rtx-5090/

## Best Qwen 4 35B for a Mac, and the MLX trap
- Graphics share of about two thirds up to 32GB, and the command that raises it: https://www.artificialignorance.net/run-qwen4-35b-a3b-mac-apple-silicon/
- M1 Pro 16GB, 8 to 19 tok/s: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/71
- 24GB M5 MacBook, Splash, UD-Q3_K_XL about 52 tok/s: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/65
- 32GB M6, Splash 1.8.0, UD-Q4_K_M 63.0 tok/s: https://llamaperf.com/gpu/m6-32gb
- Same next word as the original: plain MLX 4 bit 79.44% (31.3GB), UD-IQ1_S 80.10% (21.3GB download), Unsloth MLX 4 bit 92.80% (34.0GB). Unsloth's own test: https://unsloth.ai/docs/models/qwen4
- Viewer comment quoted at 152: our video 99K1ay1FC7k: https://youtu.be/99K1ay1FC7k

## Wrong format, missing table, strange uploads
- Q8 lookup table 21.76GB, full size 40.96GB; ISTA suggests the full size one: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF
- UD-Q4_K_XL drift with each table: full size 0.0352, Q8 0.0352, no improvement: https://unsloth.ai/docs/models/qwen4
- The repackaged copy with a hidden instruction, a trojan and a Monero miner, 2,226 downloads: https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/
- The 7 December update touched only the speed layer; main weights identical: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/66 · https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/82

## Rechecked before render
- 24 December 2026, 03:05: file lists and sizes of ISTA, Unsloth and Strata read again from Hugging Face: unchanged (IQ3_S 16.61GB, UD-Q4_K_XL 24.72 + 11.52GB, UD-IQ2_XXS 11.88GB).
- Used card prices read again on rigprice.com: 3060 12GB $390, 3090 $1,899, 5090 $7,500, unchanged.
- StealthMark's scores read again: unchanged. Strata's newest release is 0.2.41 (23 December).
- Changed: Strata's release notes do say the newer Compact file is bigger, so "I couldn't find anyone saying what changed" became "A newer, bigger version is up, but I couldn't find a test showing that's fixed." One chunk re-read.
{% endraw %}
