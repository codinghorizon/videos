---
layout: default
title: "Qwen 4 35B On $78 Old GPUs For Local AI"
permalink: /qwen-4-35b-old-gpus-local-ai/
date: 2026-12-05
---

# Qwen 4 35B On $78 Old GPUs For Local AI

{% raw %}
Every figure the video says or shows, with its source. Checked 2026-12-05. We did not run any of
these cards or models ourselves; every speed, score, temperature and power figure is somebody else's
published measurement, and "our maths" marks arithmetic we did on published figures. Every price is
in PRICES.md with its listing and formula.

## Two $78 Tesla P100s run Qwen 4 at 230 tok/s

- 230.2 tok/s editing Python, 188.1 tok/s writing new code (median of 80 answers), two Tesla P100 16GB, Scream-P100, Unsloth UD-Q4_K_XL, thinking off, 175 W limit per card; "$78 each, PAID SEP 2026. $274 LISTED NOW": Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ (description, published 2026-12-05)
- Scream-P100 engine: https://github.com/Megla123/Scream-P100

## Qwen 4 35B runs at 188 tok/s on two old P100s

- Qwen4-35B-A3B: 35B with 3B activated (plus a 20B n-gram embedding and 2B MTP), 1,048,576 native context: https://huggingface.co/Qwen/Qwen4-35B-A3B
- 175 of 180 questions in 4.8 min; Qwen 3.8 27B 173 in 16.3 min on the same cards (3.4x the time, our maths): Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ

## The $78 Tesla P100 now costs $191

- Cheapest live P100 PCIe 16GB $191 (open box), next $222; 125 live listings: https://pergb.com/gpu/p100-pcie-16/
- $191 / $78 = 2.45x; pair $191 + $222 = $413; $413 / 32GB = $12.91 a GB (our maths).

## The Tesla P100 rig wants 64GB of system RAM

- 24.7 GB model files plus an 11.5 GB lookup table in system RAM; both cards 15.9 of 16 GB; about 37 GB of system RAM in use: Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ
- Scream-P100 asks for 64 GB of system RAM: https://github.com/Megla123/Scream-P100
- Their heavy box is a Dell Precision T5810 with two Tesla P100 16 GB, "on about 5 hours a day on average": Junk GPU Lab, https://www.youtube.com/watch?v=dc8u0fHFTMw (description)
- Renewed Dell Precision T5810, E5-2680 v3, 64GB, "2 offers from $418.94": https://www.amazon.com/dp/B07V5KL5MK

## Passive P100s need a fan shroud

- Tesla P100: passive cooling, 250 W, 732 GB/s HBM2: https://pergb.com/gpu/p100-pcie-16/
- Fan shroud kit for Tesla V100/P40/P100, $19.95, needs a 40x28mm fan: https://www.amazon.com/dp/B0DLTKF4DJ
- FFB0412UHN 40x40x28mm 12V server fan, $9.88, "Noise:55.00dB(A)": https://www.amazon.com/dp/B0GSW4LJJ9
- Cards at 51 to 59 °C while writing, power capped: Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ

## The power supply nobody budgets for

- T5810 power supplies: 425 W, 685 W and 825 W: Dell, https://dell.com/support/kbdoc/en-us/000140822
- Dell H825EF-02 825W, $194.99: https://www.amazon.com/dp/B0BDWLW656
- Cards, box and cooling $891.60; with the 825 W supply $1,086.59; cards are 46% of $891.60 (our maths).

## What two P100s cost to run for a year

- Both cards 230 to 250 W while writing; wall power not measured: Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ
- US residential average 18.17 cents/kWh, September 2026: EIA Electric Power Monthly Table 5.6.A, https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a
- 0.25 kW x 5 h x 365 x $0.1817 = $82.90 a year; 24 h a day $397.92 (our maths).

## Prompt reading is where old GPUs fall behind

- Two P100s: 4,027-token prompt read in 2.5 s, then 112.2 tok/s; 124,700 tokens in 72 s, then 115.9 tok/s; 718,664 tokens in 9 min 43 s, then 74.7 tok/s: Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ
- RTX 3090 alone on Strata 0.2.26: 199 to 212 tok/s, 128K prompt first token at 50 s; RTX 5060 Ti alone 126 to 133 tok/s, 54 s: https://github.com/Niko1221/Strata/issues/8107

## Strata on one P100: 95.1 tok/s with RAM offload

- One P100 on stock Strata: 95.1 tok/s code, 174 of 180, 15.8 GB on the card, about 38 GB of system RAM in use: Junk GPU Lab, https://www.youtube.com/watch?v=WdmcMlgWvmQ
- $191 / 95.1 = $2.01 per tok/s; $413 / 188.1 = $2.20 (our maths).

## Driver support for Tesla P100 ends in 2028

- CUDA 13.0 removes offline compilation for architectures before compute capability 7.5 (Maxwell, Pascal, Volta); R580 is the last driver branch for them, supported until mid-year 2028: NVIDIA, https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers/
- "590+ drops the P100", "CUDA 13 cannot compile for sm_60", Linux x86_64: https://github.com/junkgpulab/llama.cpp-p100
- ROCm compatibility matrix: oldest Instinct listed is MI100 (gfx908); MI50 (gfx906) not listed: https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html

## Tesla V100, P40 and MI50 per usable gigabyte

- Viewer question "Tesla V100 rank?" (comment on wpCGpkUCCTs, perf DB).
- V100 PCIe 16GB cheapest live $332.28: https://pergb.com/gpu/v100-pcie-16/
- 1x V100-PCIE-16GB 77.8 tok/s chat decode, Q4_K_M, Strata 0.1.73: https://github.com/saatvik-viniak/Strata/blob/qwen4-35b-a3b/docs/QWEN4_35B.md ; $332.28 / 77.8 = $4.27 (our maths)
- P40 24GB cheapest live $275, 346 GB/s: https://pergb.com/gpu/p40/ ; $11.46 a GB (our maths)
- MI50 16GB cheapest live $255: https://pergb.com/gpu/mi50-16/ ; $15.94 a GB (our maths)
- Radeon VII (gfx906) 49.9 tok/s, UD-IQ3_XXS: https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- No published Qwen 4 run on a P40 or an MI50 found on 2026-12-05.

## RTX 3090 vs RTX 5060 Ti in dollars per tok/s

- Cheapest screened used RTX 3090 $1,700, RTX 5060 Ti 16GB $800, RTX 3060 12GB $370: https://rigprice.com/gpu/rtx-3090/ , https://rigprice.com/gpu/rtx-5060-ti-16gb/ , https://rigprice.com/gpu/rtx-3060-12gb/
- RTX 3060 12GB 36.4 tok/s average, llama.cpp UD-IQ4_XS, about 124K context, MTP (u/BS_BlackScout): https://thomaswildetech.com/software-development/ai-agents/hardware-comparison/qwen4-35b-a3b/
- Our maths: 3090 $8.54 per tok/s (at 199), $70.83 a GB; 5060 Ti $6.35, $50 a GB; 3060 $10.16; in the T5810: P100 rig $4.74, 5060 Ti $9.67, 3090 $10.65; with the 825 W supply the P100 rig is $5.78 (60% of $9.67).

## Who should build the $891 Tesla P100 rig

- 3090 vs 5060 Ti: $1,700 / $800 = 2.13x the price, 199 / 126 = 1.58x the speed (our maths).

### Not checked

- The T5810 and power-supply prices were read through Amazon's US listing from outside the US; the T5810 figure is the "2 offers from" price Amazon showed for that listing.
- The fan's 55 dB(A) is the seller's listing figure, not a Delta datasheet.
- The V100 77.8 tok/s is a chat test on Q4_K_M; the P100's 95.1 is a code median on UD-Q4_K_XL.
- The 3090 Strata run had its power capped at 250 W.
{% endraw %}
