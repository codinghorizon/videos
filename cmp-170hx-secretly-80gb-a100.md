---
layout: default
title: "This 8GB Mining Card Is Secretly An 80GB A100"
permalink: /cmp-170hx-secretly-80gb-a100/
date: 2026-12-05
---

# This 8GB Mining Card Is Secretly An 80GB A100

{% raw %}
Every figure read on 5 Dec 2026. Prices are in PRICES.md. None of the speeds below are our own runs:
each belongs to the lab, researcher or owner cited. "Our maths" marks arithmetic we did on cited inputs.
No how-to for the voltage glitch appears anywhere in the video.

## An eight gigabyte card with an A100 inside
- LTT Labs (2026-09-12): CMP 170HX launched fall 2021 at $4,299; GA100 chip; no display outputs, passive cooler; 70 SMs enabled; HBM2e at 1.49 TB/s (8GB card) / 1.56 TB/s (10GB); 250W; FP throttled for mining; only RTX 5090 and RTX Pro 6000 beat its bandwidth in their table. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker
- GA100 full die: 128 SMs; retail A100 enables 108. https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/

## The software unlock gets you sixty four gigabytes
- cmpunlocker by Amogh Munikote: Linux, nvidia-open 610.xx+, Secure Boot off; 8GB card shows 64GB, 10GB card 40GB. https://github.com/amoghmunikote/cmpunlocker
- LTT Labs confirmed 64GB; 10GB card reliably only 40GB; llama-bench Granite 8B locked 30 / unlocked 113 tok/s; Qwen 3.6 27B Q4_K_M (16GB file) 38 tok/s vs RTX 3090 Ti 47; 3090 Ti rated 450W. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker

## The voltage glitch gets you all eighty
- Kate (2026-11-10): 10 cards examined, 9 reached 80GB, 1 stayed at 64GB; 120-126 SMs vs A100's 108; ProjectPhysX OpenCL FP16 85.861 TFLOPS vs retail A100 72.488 vs software unlock 50.129; 1 to 48 hours of glitching per card; failed glitch can leave a card basically unusable; disclosed to NVIDIA product security before publishing. https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/
- Coverage of the FP16 figures. https://wccftech.com/nvidia-modified-cmp-170hx-mining-card-hits-85-9-tflops-in-a-projectphysx-fp16-test-ahead-of-a-retail-a100s-72-5-tflops/
- Our maths: 85.861 / 72.488 = 1.18, "eighteen percent".

## What eighty gigabytes actually runs
- Llama 3.3 70B Instruct Q8_0: 74.98GB; Q4_K_M 42.52GB. https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-GGUF
- Qwen4-35B-A3B Q8_0: 60GB. https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Qwen3.8 Flash Next: 125B total, 6B active; UD-IQ3_XXS 83.6GB. https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF
- llamaperf owner: 2x CMP 170HX in Strata, Qwen3.8 Flash Next IQ3_XXS, 121.0 tok/s, 512 context, MTP on (2026-10-09). https://llamaperf.com/gpu/cmp-170hx
- Strata streams MoE experts from system RAM; release v0.2.28. https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md
- Our maths: 80 - 74.98 = 5GB left; 1490 / 74.98 = 19.87 tok/s ceiling; 1490 / 16 = 93 tok/s ceiling; 83.6 - 80 = 3.6GB over.

## The price went from two hundred dollars to thirty six hundred
- Sources and figures in PRICES.md (wccftech, LTT Labs, Silicon Cents, cmp.wiki, Newegg).
- Our maths: 6999.99 / 32 / 45 = 4.86, "almost five times cheaper".

## The PCIe link is two decades old
- LTT Labs: stock PCIe Gen1 x4 measured 0.85 GB/s host-to-device; unlocked Gen2 x4 1.68 GB/s; Gen2 x16 6.70 GB/s after an 0402 capacitor mod; RTX 3090 Ti 26.27 GB/s. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker
- LTT Labs: 16GB Qwen file load time 11s on the CMP vs 6s on the RTX 3090 Ti. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker
- Our maths: 75 / 1.68 = 44.6s; 75 / 0.85 = 88s.
- Units: the card's 80GB and 64GB are GiB (85.9GB and 68.7GB); 85.9 - 74.98 = 10.9GB; 68.7 - 60 = 8.7GB; 68.7 - 42.52 = 26.2GB; 83.6GB fits under 85.9GB with ~2GB left.

## The dud lottery and the fuses that don't come back
- LTT Labs: a loaned card failed memtest, still failing after an hour at 85°C; resellers likely bulk-testing and dumping failures. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker
- Fuse burns are one-way. https://cmp.wiki/
- Kate: 1 of 10 stayed at 64GB. https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/

## No fan and a driver that could change
- LTT Labs: passive front-to-back cooler, 120mm 3000 RPM fan, 85°C limit; EPS 8-pin power. https://www.lttlabs.com/articles/2026/09/12/cmp-170hx-cmpunlocker
- cmp.wiki: cmpunlocker author stopped work 2026-11-25; newer drivers via forks. https://cmp.wiki/

## Two of these in one cheap workstation
- Viewer comment on our video pxFDhIlhIac: two unlocked CMP 170HX in an HP Z6 G4.
- Our maths: 64 * 2 = 128GB; 3600 * 2 = $7,200.

## Thirty six hundred dollars against everything else
- 2x RTX 3090, Llama 70B Q4_0: 21.17 tok/s (owner run). https://github.com/ggml-org/llama.cpp/discussions/4167
- Strix Halo, Llama 70B Q4: 5.1 tok/s (owner run). https://llamaperf.com/model/llama-3-3-70b
- AMD Variable Graphics Memory: up to 96GB of 128GB on Windows. https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html
- Prices in PRICES.md.

## Not checked
- Whether a future NVIDIA driver will block the unlock: nobody has said either way.
- The 85.861 TFLOPS figure is one benchmark on the researcher's cards; ECC, MIG and NVDEC were untested there.
- The two-card Strata run is a single owner submission, short prompt, MTP on.
{% endraw %}
