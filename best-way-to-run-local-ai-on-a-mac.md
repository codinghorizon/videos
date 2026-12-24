---
layout: default
title: "The Best Way To Run Local AI On A Mac (Ollama vs LM Studio vs oMLX)"
permalink: /best-way-to-run-local-ai-on-a-mac/
date: 2026-12-24
---

# The Best Way To Run Local AI On A Mac (Ollama vs LM Studio vs oMLX)

{% raw %}
Every source, opened 24 Dec 2026, by chapter. Prices are in PRICES.md. Nobody here tested any app or any Mac: each speed belongs to the source named beside it, with its Mac, its model file and its context.

Versions checked on 24 Dec 2026: Ollama 0.40.25, LM Studio 0.4.32 and Bionic 1.2.9, oMLX 0.8.9 (released 23 Dec 2026).
Rechecked 24 Dec 2026, 02:54: Ollama and oMLX unchanged; Bionic moved from 1.2.7 to 1.2.9 (fixes only, nothing the script says changes); oMLX issue 5996 still open.
Rechecked 24 Dec 2026, 03:50: Ollama 0.40.25, oMLX 0.8.9 and Bionic 1.2.9 are still the newest; Ollama Pro still $20 a month; issue 5996 still open, last developer comment 5 December.

## Your Mac isn't slow: 0.34 seconds vs 18.27

- After a restart, turn 1: oMLX 0.34 s, LM Studio 18.27 s. Mac Studio M5 Max 36GB, Qwen3.6 35B 4 bit, 12 Oct 2026, one run per engine, by the makers of Rapid-MLX: https://rapidmlx.com/compare

## Why the same AI model runs at different speeds on one Mac

- Decode, prompt reading and cache reuse measured as separate numbers on one Mac: https://rapidmlx.com/compare

## What MLX is, in plain words

- "MLX is an array framework optimized for the unified memory architecture of Apple silicon": https://opensource.apple.com/projects/mlx
- llama.cpp and GGUF: https://github.com/ggml-org/llama.cpp

## Ollama vs LM Studio vs oMLX: what's inside each one

- Ollama: MLX for the models it supports, llama.cpp for the rest: https://github.com/ollama/ollama/releases
- Ollama needs macOS 14 or newer; Intel Macs run on the processor only: https://docs.ollama.com/macos
- LM Studio: Apple chip, macOS 14 or newer, 16GB recommended: https://lmstudio.ai/docs/app/system-requirements
- LM Studio offers the oMLX engine as a download: https://lmstudio.ai/changelog
- oMLX: Apple chip, macOS 15 or newer: https://github.com/jundot/omlx and https://omlx.ai

## Same Mac, same file: oMLX is 17% faster at writing

- 145.8 against 124.5 tok/s (17.1% more), Qwen3.6 35B 4 bit, M5 Max 36GB: https://rapidmlx.com/compare
- 78.0 against 81.1 tok/s, Qwen3.5 9B 4 bit, "within run-to-run variation": https://rapidmlx.com/compare
- "Disclosure: we build Rapid-MLX." Their own engine led both tests: https://rapidmlx.com/compare

## The 10x faster claim is one file edit

- 19 s against 3 min 19 s on one 570 line edit, Qwen 4 35B, Mac Studio M5 Ultra 256GB, each app on its own 4 bit file (199 / 19 = 10.5, our division): https://youtu.be/C9Zmyb74XGA
- 41.9 against 63.0 tok/s (50% more), M4 32GB, oMLX 0.8.6rc1, 1,024 token prompt, Splash inside oMLX: https://github.com/jundot/omlx/issues/6215
- Splash needs an M3 or newer and macOS 26.4: https://github.com/incoai/splash

## Long prompts are where your Mac feels slow

- 38.8 tok/s; 63,753 tokens read in 176.18 s; M1 Max 64GB, Ollama 0.40.21, nvfp4 file, 262,144 token context: https://blog.nickleghorn.com/2026/12/04/qwen-4-35b-a3b-on-ollama-mlx-on-a-2021-macbook-pro-m1/
- 5.721 against 21.743 s to the first word on a cold prompt of about 16k tokens, Qwen3.5 9B 4 bit, M5 Max 36GB: https://rapidmlx.com/compare

## Coding agents repeat themselves all day

- First agent step 20,706 tokens, 58.47 s; next step 0.5 s with 99.8% reused: https://blog.nickleghorn.com/2026/12/04/qwen-4-35b-a3b-on-ollama-mlx-on-a-2021-macbook-pro-m1/
- Our sum: 30 x 58.47 s = 29.2 minutes; 58.47 + 29 x 0.5 = 73 s.
- Ollama keeps idle chats on disk for its MLX models for 24 hours: https://github.com/ollama/ollama/releases
- Bionic 1.2.6: "Qwen4 MLX model support on macOS, with automatic context sizing and persistent prompt caching": https://lmstudio.ai/changelog
- oMLX's SSD cache and its one click setup for coding tools: https://github.com/jundot/omlx

## How much memory Qwen 4 35B needs in each app

- 35.2GB, or 22.4GB with SSD N-gram Offload; needs Trust Remote Code: https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp
- 25.4GB for the model on a 32GB Mac: https://insiderllm.com/guides/best-local-llms-mac-2026/
- About 55 to about 12 tok/s after a longer prompt, M2 Max 32GB, oMLX 0.8.5; the developer: "I can reproduce this, but I don't have a change that fixes it without making larger machines worse." Still open on 24 Dec 2026: https://github.com/jundot/omlx/issues/5996
- 25.0GB loaded in Ollama with a 262,144 token context: https://blog.nickleghorn.com/2026/12/04/qwen-4-35b-a3b-on-ollama-mlx-on-a-2021-macbook-pro-m1/

## Setup and price: all three are free

- LM Studio is free at work: https://lmstudio.ai/blog/free-for-work
- Ollama Pro, $20 a month billed monthly: https://ollama.com/pricing
- Bionic's paid plan: https://lmstudio.ai/pricing

## The best local AI app for 16GB and 24GB Macs

- 19.1GB for the model on a 24GB Mac; 2 bit UD-IQ2_M at 15.1GB, 38.2 tok/s at a 2K prompt in llama.cpp on a 24GB M5 MacBook: https://insiderllm.com/guides/best-local-llms-mac-2026/
- The 2 bit file: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Strata on a Mac: M1 or newer, macOS 15 or newer, prompts read about ten times slower on 15: https://github.com/Niko1221/Strata/blob/main/docs/MAC.md

## The settings I'd change first

- Under 24 GiB of graphics memory Ollama starts at 4k of context; "should be set to at least 64000 tokens" for agents: https://docs.ollama.com/context-length
- The DFlash download for Qwen 4: https://ollama.com/library/qwen4/tags
- oMLX's SSD cache size: https://github.com/jundot/omlx

## Which one I'd install on your Mac

- The picks rest on the sources above.
- Gemma 4 12B is a 7.7GB download: https://ollama.com/library/gemma4/tags
- Splash runs inside oMLX (https://github.com/jundot/omlx/issues/6215) and LM Studio ("Qwen4 35B-A3B GGUF and MLX model selection for Splash on macOS"): https://lmstudio.ai/changelog

### Not checked

- The Dark Factory's notes do not say which app got which time, so neither do we.
- No published speed for Qwen 4 35B in Strata on a Mac was found.
- Every speed is one person's or one team's run, not an average.
{% endraw %}
