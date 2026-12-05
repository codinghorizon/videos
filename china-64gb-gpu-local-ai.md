---
layout: default
title: "China's 64GB GPU Is Coming For Your Local AI"
permalink: /china-64gb-gpu-local-ai/
date: 2026-12-05
---

# China's 64GB GPU Is Coming For Your Local AI

{% raw %}
Every figure read on 4 Dec 2026. Prices are in PRICES.md. None of the speeds below are our own runs:
each belongs to the owner or page cited. "Our maths" marks arithmetic we did on cited inputs.

## China's 64GB GPU vs RTX 5090
- Lushan (Moore Threads) reveal at MDC 2026, Beijing, December 29-30. https://www.mthreads.com/news/366 · teaser https://www.mthreads.com/news/367
- Headlines claimed it "surpasses the RTX 5090" on memory (kocpc, Geeky Gadgets). https://www.kocpc.com.tw/archives/704417 · https://www.geeky-gadgets.com/more-threads-lushan-gpu-specs/
- RTX 5090: 32GB GDDR7, 1,792 GB/s. https://www.nvidia.com/en-us/geforce/graphics-cards/compare/

## Lushan's 64GB is 4x the MTT S80's 16GB
- kocpc (2026-11-24): the company's "four times" memory claim against the S80; 4 x 16GB = 64GB is reporters' arithmetic; Moore Threads "has not confirmed the four-times comparison applies to the coming consumer card"; an S80 product manager posted "largest memory" with no number; MDC 2025 multipliers vs S80: 15x AAA games, 50x ray tracing, 64x AI compute, 16x geometry. https://www.kocpc.com.tw/archives/704417
- SMZDM (2026-11-28): 64GB an estimate, bandwidth and price blank, details at the December conference. https://post.smzdm.com/p/awwmgrop/
- Geeky Gadgets (2026-12-01): $164 was the S80's later sale price; S80 launched November 2022; Taiwan analysis puts Lushan compute between RTX 5060 and RTX 5070; MUSA supports vLLM, SGLang and Ollama. https://www.geeky-gadgets.com/more-threads-lushan-gpu-specs/
- MTT S80: 16GB GDDR6, 256-bit, 448 GB/s, 14.7 TFLOPS FP32, 255W; buy link goes to JD.com. https://www.mthreads.com/product/S80
- Chinese labs: Qwen (Alibaba) https://huggingface.co/Qwen · DeepSeek https://huggingface.co/deepseek-ai · Kimi (Moonshot AI) https://huggingface.co/moonshotai · GLM (Z.ai) https://huggingface.co/zai-org

## 64GB fits Llama 3.3 70B where a 5090 can't
- Llama 3.3 70B Instruct Q4_K_M: 42.52GB. https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-GGUF
- Llama 3.3 70B config: 80 layers, 8 key-value heads, head dim 128, 131,072 max context. https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct/blob/main/config.json
- Radeon AI Pro R9700: 32GB. https://www.gigabyte.com/Graphics-Card/GV-R9700AI-TOP-32GD-rev-11/sp
- Our maths: 64 - 42.52 = 21.48GB left. KV cache at 16-bit: 2 x 80 x 8 x 128 x 2 bytes = 327,680 bytes a token; 21.48e9 / 327,680 = 65,552 tokens ("about sixty five thousand"); full 131,072 tokens needs 42.95GB, so full context fits only with the cache quantised (8-bit halves it to 21.5GB).

## Memory bandwidth decides tok/s: 448 vs 768 vs 1,792 GB/s
- MTT S4000: 48GB, 768 GB/s, 450W. https://www.mthreads.com/product/S4000
- Our maths (ceiling = bandwidth / file size): 448 / 42.52 = 10.54 tok/s; 768 / 42.52 = 18.06 tok/s; 1792 / 448 = 4.
- Reading speed is about 5 to 10 tokens a second (MAKE_PROMPT red-team unit), so 10.54 is "a little faster than you read".

## Prompt speed is compute: Strix Halo waits 2 minutes
- llamaperf Llama 3.3 70B: Strix Halo 128GB Q4_K_XL 5.1 tok/s generation, 78.0 tok/s prompt (512-token prompt). https://llamaperf.com/model/llama-3-3-70b
- Our maths: 10,000 / 78 = 128 s = 2:08, a best case (prompt speed falls as the prompt grows).
- llama.cpp discussion #4167 (2023-12-26): 2x RTX 3090, Llama 70B Q4_0, pp512 179.29 tok/s, tg128 21.17 tok/s. Our maths: 179.29 / 78 = 2.30x. https://github.com/ggml-org/llama.cpp/discussions/4167

## 0 llamaperf runs on Moore Threads vs 217 on the 5090
- llamaperf GPU list: no Moore Threads entry. https://llamaperf.com/gpu
- RTX 5090: 217 reports. https://llamaperf.com/gpu/rtx-5090
- Radeon AI Pro R9700: 108 reports. https://llamaperf.com/gpu/radeon-ai-pro-r9700
- llama.cpp build notes, MUSA: compute capability 2.2 (S4000) and 3.1 (S5000) built by default; 2.1 (S70, S80, S3000) "is deprecated and has to be enabled explicitly". https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md

## Strata doesn't support Moore Threads
- Strata README: "Big AI models on any consumer hardware"; supported: NVIDIA RTX 20-50, AMD RX 7000/9000 and Radeon AI Pro R9700, Intel Arc (Linux), Apple M1+, Strix Halo, DGX Spark; backends CUDA, HIP, SYCL, Metal; no MUSA or Moore Threads; release 0.2.27 on 2026-12-04. https://github.com/Niko1221/Strata
- llamaperf R9700: Strata, Qwen3.8 Flash-Next (125B, 6B active) UD-IQ4_XS, 74.5 tok/s at 262,144 context (the best of the owner's single-card Strata runs; the report notes a micro-suite, not the standard protocol). https://llamaperf.com/gpu/radeon-ai-pro-r9700
- llamaperf M5 Max 64GB: Strata, Qwen3.8 Flash-Next UD-Q4_K_XL, 32.7 tok/s at 8K, 31.2 at 250K. https://llamaperf.com/gpu/m5-max-64gb
- 262,144 tokens is about 200,000 English words (about 0.75 words a token): "a couple of long novels".

## Entity List, drivers, import and warranty
- Federal Register 2023-23048 (2023-10-19): Moore Thread Intelligent Technology (Beijing), (Chengdu), (Shanghai) added; "For all items subject to the EAR", license review policy "Presumption of denial". https://www.federalregister.gov/documents/2023/10/19/2023-23048/entity-list-additions
- MTT S80 product page buy link: JD.com. https://www.mthreads.com/product/S80
- Viewer comment under our video https://youtu.be/5hT-1pgp0hg: "well u can always get 96gb 5090 from china".

## What 64GB costs today: $3,199 to $3,999.98
- Prices and per-GB maths: PRICES.md.
- R9700 bandwidth: 20,000 MHz effective on a 256-bit bus (Gigabyte) = 640 GB/s, our maths. https://www.gigabyte.com/Graphics-Card/GV-R9700AI-TOP-32GD-rev-11/sp
- Mac Studio M5 Max 40-core GPU: 614 GB/s. https://www.apple.com/mac-studio/specs/
- Bosgame M5: Ryzen AI Max+ 395, 128GB LPDDR5X-8000, pre-sale with an estimated lead time of about 20 days. https://www.bosgame.com/products/bosgame-m5-ai-mini-desktop-ryzen-ai-max-395
- Ryzen AI Max 256-bit memory bus (Framework). https://frame.work/desktop · our maths: 8000 MT/s x 256 bit / 8 = 256 GB/s.
- AMD Variable Graphics Memory: up to 96GB for the GPU on a 128GB system. https://www.amd.com/en/blogs/2025/faqs-amd-variable-graphics-memory-vram-ai-model-sizes-quantization-mcp-more.html
- Used RTX 3090: +27.7% in 90 days. https://resaleprices.com/gpu/nvidia-rtx-3090

## The price Lushan has to beat
- Our maths: two R9700s $3,999.98 / 64GB; Mac Studio $3,799 / 64GB; Strix Halo $3,199 / 96 x 64 = $2,132.67.

## Who should wait for Lushan and who should buy now
- Recommendations are our opinion from the figures above.

### Not checked
- Lushan's memory size (64GB is reporters' arithmetic on the company's "four times" claim), bandwidth, price, release date and software support are unpublished until MDC 2026.
- The Taiwan compute estimate (between RTX 5060 and 5070) is an analysis, not a measured run.
- Qwen3.8 Flash-Next's total size: llamaperf says 125B (6B active); Qwen's own page lists 180B. The script avoids the total.
- "Nothing points to a launch outside China": no Moore Threads page mentions sales outside China; absence, not a statement.
{% endraw %}
