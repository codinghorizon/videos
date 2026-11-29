---
layout: default
title: "llama.cpp 1.0 Just Made Your GPU Bigger"
permalink: /llama-cpp-1-0-gpu-bigger/
date: 2026-11-29
---

# llama.cpp 1.0 Just Made Your GPU Bigger

{% raw %}
Every figure the narration says, with where it comes from. Pages read 2026-11-29. The RTX 3060 figures
are from our own runs on one PC on 2026-11-29 (setup below); everything else is from the linked pages.

## Our RTX 3060 runs (2026-11-29)

Machine: RTX 3060 12GB, Ryzen 5 5600X (6 cores), 32GB RAM; Windows 11 with the desktop on the same card
(1,498-1,627 MiB of VRAM in use by the desktop during the runs). llama.cpp's official Ubuntu CUDA 12.8 builds,
run in WSL2: v0.9.0 (build b12110) and v1.0.0 (build b12359). Models: Meta-Llama-3.1-8B-Instruct Q4_K_M
(bartowski, 4,920,739,232 bytes) and gemma-4-26B-A4B-it UD-Q4_K_XL (unsloth, 17,010,980,576 bytes).

### Context that fits (llama-fit-params, every layer on the GPU, flash attention on)

`llama-fit-params -ngl 999 -fa on -ctk <type> -ctv <type>`, which sizes the context to the VRAM actually
free. Three rounds, identical every time.

| version | KV cache type | context fitted (tokens) |
|---|---|---|
| v0.9.0 | f16 (default) | 43,776 |
| v0.9.0 | q8_0 | 79,616 |
| v1.0.0 | f16 (default) | 43,776 |
| v1.0.0 | q8_0 | 79,616 |
| v1.0.0 | f8_e4m3 (FP8, new in 1.0) | 84,224 |

- 84,224 / 43,776 = 1.92x. 79,616 / 43,776 = 1.82x. 84,224 - 79,616 = 4,608 tokens = 5.79% over q8_0.
- On Windows the NVIDIA driver lets CUDA spill into system RAM when VRAM runs out (a 131,072-token f16
  context loaded and ran), so "it loaded" does not mean it fit; that is why the sizes come from the fit tool.

### Speed by KV cache type (llama-bench, Llama 3.1 8B Q4_K_M)

`llama-bench -ngl 99 -fa 1 -ctk <t> -ctv <t> -p 2048 -n 128 -d 0,32768 -r 3`, tokens per second, mean of 3.

| version, KV type | write (tg128), empty | read (pp2048), empty | write @ 32,768 | read @ 32,768 |
|---|---|---|---|---|
| v0.9.0 f16 | 59.67 | 2027.79 | 32.74 | 860.73 |
| v0.9.0 q8_0 | 55.82 | 1908.77 | 24.96 | 810.53 |
| v1.0.0 f16 | 58.19 | 1978.29 | 31.50 | 848.63 |
| v1.0.0 q8_0 | 56.54 | 1922.24 | 24.85 | 802.91 |
| v1.0.0 f8_e4m3 | 56.12 | 1953.59 | 18.15 | 806.41 |

- FP8 at 32K: 18.15 vs 31.50 = 42.4% slower than f16; q8_0 24.85 / 18.15 = 1.369 (about 37% faster than FP8).
- Empty chat: 56.12 vs 58.19 = 3.6% apart (under 4%).
- v1.0 vs v0.9, f16, empty: 58.19 vs 59.67 = 2.5% slower; at 32K 31.50 vs 32.74.

### Gemma 4 26B-A4B (17 GB) on the 12GB card (llama-server)

`llama-server -ngl 999 -fa on -c 16384 -t 6 -cmoe [--moe-cache-mib 7104] [--moe-cache-cpu-share S]`.
Cache size 7,104 MiB = the free VRAM after model, KV and compute buffers, minus 512 MiB (the formula of
llama.cpp's own tuning script). An 8,012-token prompt, then 256 tokens written; one warm-up, median of 3.

| version, setting | write tok/s (8K prompt) | 3 runs |
|---|---|---|
| v1.0.0, experts in RAM (-cmoe), no cache | 13.18 | 13.18 / 13.30 / 12.98 |
| v1.0.0, expert cache 7,104 MiB, CPU share 0 | 31.09 | 34.80 / 31.09 / 30.24 |
| v0.9.0, expert cache 7,104 MiB | 30.24 | 33.95 / 30.24 / 24.02 |
| v1.0.0, cache, CPU share 0.5 | 13.92 | 11.26 / 15.28 / 13.92 |
| v1.0.0, cache, CPU share 0.95 | 22.04 | 22.04 / 21.96 / 22.99 |

- 31.09 / 13.18 = 2.36x. Cache hit rate over the whole share-0 session: 98.83% (server log).
- Not used in the video: the short-prompt (1,000-token) runs and the v0.9 no-cache runs, which swung too
  widely between repeats (8.8 to 18.2 tok/s) while other work shared the PC's processor.

## Our arithmetic

- Used RTX 3060 12GB $380 (RigPrice going rate, used asking price, 83 active listings, updated 2026-11-20):
  380 / 43.776 = $8.68 per thousand tokens of chat (f16); 380 / 84.224 = $4.51 (FP8).
- Tokens to words: 84,224 x 0.75 = about 63,000 words (rough rule of thumb, an estimate).
- KV cache per token, Llama 3.1 8B: 32 layers x 8 KV heads x 128 dims x 2 (K and V) x 2 bytes = 131,072
  bytes (config: 32 layers, 8 KV heads, hidden 4,096 / 32 heads = 128). 1,000,000 tokens = 131 GB at f16,
  about 66 GB at FP8. https://huggingface.co/unsloth/Llama-3.1-8B-Instruct/blob/main/config.json
- Llama 3.1 maximum context: max_position_embeddings 131,072 (128K). Same config.

## The release

- v1.0.0, published 2026-11-13 (build b12359): FP8 KV caches, host-memory MoE expert cache with a
  configurable CPU share; removes `llama_set_warmup`, 35 deprecated functions, `defrag_thold` and
  `--defrag-thold`; server `/v1/audio/speech` (OpenAI-compatible); security: `--cors-origins`, DNS
  rebinding, CORS proxy SSRF, child instance access; HF_TOKEN restricted to huggingface.co hosts;
  `--allow-unauthenticated-tools` opt-in; web UI: chat groups, live-preview markdown editor, native phone
  layout, PDF thumbnails. https://github.com/ggml-org/llama.cpp/releases/tag/v1.0.0
- Versioning: MAJOR = "Breaking change to the public C API (include/llama.h)".
  https://github.com/ggml-org/llama.cpp/blob/master/docs/release.md
- FP8 KV cache (`-ctk/-ctv f8_e4m3`), merged 2026-11-10. https://github.com/ggml-org/llama.cpp/pull/28392
- q8_0 KV: 34 bytes per block of 32 values = 8.5 bits per value.
- MoE expert cache in host memory, merged 2026-10-07 (before v0.9.0 of 2026-11-04).
  https://github.com/ggml-org/llama.cpp/pull/29887
- CPU share and tuning script, merged 2026-11-07; the PR's example (Qwen3.8-Flash-Next IQ4_NL, 6464 MiB
  cache): share 0 24.2 t/s, share 0.95 47.6 t/s. https://github.com/ggml-org/llama.cpp/pull/30966
- v1.1.0, 2026-11-26: new models and a redesigned chat UI. https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.0
- Hugging Face: "more than 150 architecture variants"; "3.5 years since its inception".
  https://huggingface.co/blog/ggml-org/llama-cpp-v1
- NVIDIA Ada: "the new FP8 Transformer Engine, first introduced in our Hopper H100".
  https://www.nvidia.com/en-us/geforce/ada-lovelace-architecture/

## History

- First commit 26c0846 "Initial release", Georgi Gerganov, Friday 2023-03-10 18:40 UTC.
  https://github.com/ggml-org/llama.cpp/commit/26c0846
- README the same evening: "The main goal is to run the model using 4-bit quantization on a MacBook."
  "This was hacked in an evening - I have no idea if it works correctly."
  https://github.com/ggml-org/llama.cpp/blob/775328064e69db1ebd7e19ccb59d2a7fa6142470/README.md
- Saturday 2023-03-11: "Support all LLaMA models", "Add AVX2 support for x86".
- 2023-03-10 to 2026-11-13: 3 years 8 months. Stars 136,614 (GitHub API, 2026-11-29).
  https://github.com/ggml-org/llama.cpp

## Apps on top

- Ollama PR #16031, merged 2026-05-29: llama-server "is now the sole inference engine for GGUF-based
  models". https://github.com/ollama/ollama/pull/16031
- Ollama v0.40.18, 2026-11-24: "llama.cpp: version bump b12651" (after 1.0's b12359); v0.40.19 (2026-11-26)
  bumps llama-server again. https://github.com/ollama/ollama/releases/tag/v0.40.18
- LM Studio: "LM Studio supports running LLMs on Mac, Windows, and Linux using llama.cpp"; runtime packs
  carry their own version numbers. https://lmstudio.ai/docs

## Strata

- Latest release v0.2.23, 2026-11-27. https://github.com/Niko1221/Strata
- Community RTX 3060 12GB report (Strata 0.1.41, 2026-10-09, 64 GiB RAM), Qwen 3.8 Flash Next Q2_0: 42.9
  tok/s at a 4,096-token prompt, 41.8 at 32,768.
  https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-10-09-community-rtx-3060-0141/README.md

## Viewer question

- "192GB will support 1M context ?" (comment on -9_VkRUZPAA, The AMD Mini PC For Local AI).

## Not checked

- Why FP8 writes slower on the RTX 3060 (the script gives it as our read, not a sourced fact).
- Why CPU share 0.5 ran slower than 0.95 on our machine.
{% endraw %}
