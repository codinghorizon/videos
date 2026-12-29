---
layout: default
title: "You're Probably Using The Wrong Local AI Settings"
permalink: /wrong-local-ai-settings/
date: 2026-12-29
---

# You're Probably Using The Wrong Local AI Settings

{% raw %}
Every page read 28 December 2026. Nothing here was run by us: every speed belongs to the person or site named beside it.
"Our sum" marks figures worked out from sourced ones. Used prices are asking prices.

Read again on 29 December 2026, before the render: Ollama's registry still ships qwen4 with draft_num_predict 4, temperature 1,
top_k 20 and top_p 0.95; Ollama's context defaults (4K, 32K, 256K) and the 64,000 advice are unchanged; LM Studio 0.4.32 (19
December) is still the newest release; llama.cpp's MoE cache is still off by default and automatic fitting is on.

## Wrong local AI settings: 21 to 146 tokens a second
- Qwen4-35B-A3B Q4_K_M on one RTX 4090, Ollama 0.40.21: 20.8 to 21.5 tok/s on the stock settings, 137.9 to 146.4 with draft_num_predict at 0, both at 32K context: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/
- Our sum: 21 / 146 is about a seventh.

## Why your local AI is slow on a fast GPU
- Ollama ships this model with draft_num_predict 4; the log reads "42 layers (2 overflowing)"; the split was 39% CPU and 61% GPU: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/
- draft_num_predict 2 with an 8K window: 169.5 to 176.9 tok/s: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/
- Our sums: 1,000 / 21 = 48 seconds, 1,000 / 146 = 7 seconds.

## How to check if your model is really on the GPU
- ollama ps and its processor column: https://docs.ollama.com/faq
- LM Studio 0.4.29, RTX PRO 6000 96GB, "max" GPU offload: 23 of 41 layers loaded, 21.7 to 22.6 tok/s, against 116 to 135 with every layer loaded: https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2703
- Later releases improved the default GPU offload: https://lmstudio.ai/changelog/lmstudio

## Ollama context length: the default is too small
- Defaults by graphics memory: under 24 GiB 4K, 24 to 48 GiB 32K, 48 GiB and up 256K; at least 64,000 tokens advised for agents and coding tools: https://docs.ollama.com/context-length
- A prompt longer than the window is cut with no message in the chat: https://particula.tech/blog/ollama-num-ctx-silent-prompt-truncation
- The viewer's words are a comment on our own video "Run Claude Code On Local AI For Free".
- Our sum: 20K tokens / 4K window = 5 times.

## Context length set too high makes local AI slower
- Gemma 4 12B on a laptop with an 8GB GPU, Ollama: 34.4 tok/s at 8K, 14.4 at 128K with 34% on the CPU: https://www.xda-developers.com/my-local-ai-model-was-wasting-vram-by-default-and-lowering-one-setting-doubled-its-speed/

## What context length should you use for local AI?
- 64,000 tokens for agents: https://docs.ollama.com/context-length
- LM Studio's load settings and per model defaults: https://lmstudio.ai/docs/app/advanced/per-model
- llama.cpp's context flag: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- One RTX 4090 at the full 262K window: 42.9 to 45.2 tok/s: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/

## GPU layers: the old command that slows you down
- Automatic fitting in llama.cpp, and what a hand set value does to it: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- num_gpu in Ollama: https://aliteq.com/ollama-moe-offload-cpu · https://docs.ollama.com/modelfile
- An idle image app held 2.65GB of graphics memory; closing it took the median from 28.15 to 41.00 tok/s: https://moonworklab.com/an-idle-image-app-held-2-65gb-of-vram-closing-it-made-my-local-model-46-faster/

## MoE experts: the setting that saves 8GB cards
- Qwen 3.6 on an 8GB RTX laptop: 4.02 tok/s with every layer on the GPU, 32.82 with the experts of 28 layers in RAM: https://windowsforum.com/news/llama-cpp-n-cpu-moe-run-qwen3-35b-faster-on-8gb-rtx-laptop-gpus.449607/
- Qwen 4 on an 8GB card: 26.46 tok/s, and 5.16 with the experts forced onto the GPU: https://dev.to/8gblab/qwen4-35b-a3b-hits-3043-toks-on-8gb-vram-speculative-decoding-acceptance-rate-decided-it-1515
- The slider's exact name in LM Studio: https://aliteq.com/lm-studio-moe-offload-expert-weights-cpu
- The slider doing nothing for one owner, and the llama.cpp arguments box that worked (comment of 14 December): https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2703
- Our sum: 32.82 / 4.02 = 8.2 times.

## The free MoE cache most people haven't turned on
- Off by default in llama.cpp: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Qwen 4 on a laptop with 8GB of graphics memory and 32GB of RAM: 30.8 to 40.7 tok/s: https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/
- Strata, free and open source: https://github.com/Niko1221/Strata

## Local AI temperature settings: one number doesn't fit all
- Qwen 4: thinking 1.0, top_p 0.95, top_k 20; thinking off 0.7, top_p 0.80, presence penalty 1.5: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Mistral Small 3.2: 0.15: https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506
- A coding project that forced 0.2 on qwen3.5:9b, and the runaway thinking that followed: https://github.com/igormcsouza/tether/pull/226
- LM Studio uses the model's own sampling defaults since 0.4.32, 19 December: https://lmstudio.ai/changelog/lmstudio
- llama.cpp reads them from the model file when they are there: https://github.com/ggml-org/llama.cpp

## Thinking mode: when to turn it off
- Qwen 4 on a DGX Spark, 15 tasks three times each: off 35 of 45, low 41, high 39; median time 17.4 seconds on low, 28.3 on high: https://dev.classmethod.jp/en/articles/dgx-spark-qwen4-35b-a3b-first-touch/
- Ollama's think setting: https://docs.ollama.com/capabilities/thinking
- Reasoning effort and reasoning budget in llama.cpp: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md

## KV cache settings: safe on Qwen, risky on Gemma
- Drift from the original with an 8 bit cache: 0.039 for Qwen 3.6 35B A3B, 0.377 for Gemma 4 26B A4B: https://localbench.substack.com/p/kv-cache-quantization-benchmark
- 24.24 against 26.46 tok/s on an 8GB card: https://dev.to/8gblab/qwen4-35b-a3b-hits-3043-toks-on-8gb-vram-speculative-decoding-acceptance-rate-decided-it-1515
- Our sums: 0.377 / 0.039 = 9.7 times; 24.24 / 26.46 is 8.4% slower.

## Old apps, old files, and the chat template
- LM Studio's December releases: https://lmstudio.ai/changelog/lmstudio
- Gemma 4's new official template, 17 July 2026, up to 10% better tool calls on some benchmarks: https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF/discussions/45

## Best local AI settings for 8GB and 12GB
- 8GB laptop with the MoE cache, 40.7 tok/s: https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/
- RTX 3060 12GB with 32GB of DDR4, a 3 bit file, up to 80 to 85 tok/s: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/discussions/44
- Used RTX 3060 12GB, $400: https://rigprice.com/gpu/rtx-3060-12gb/
- Used RTX 3090, $1,930: https://rigprice.com/gpu/rtx-3090/
- Our sum: 1,930 - 400 = $1,530.

## Best local AI settings for 16GB and 24GB
- RTX 5060 Ti 16GB, experts in RAM, 8GB cache, 64K window: 72 tok/s; a micro batch of 2048 in place of 512 cut a first request from 23 seconds to 10: https://www.paulsprogrammingnotes.com/2026/12/running-qwen-4-35b-a3b-16gb.html
- RTX 4090: https://computingforgeeks.com/run-qwen4-35b-a3b-locally/

## Best local AI settings for a Mac
- About two thirds of a 32GB Mac's memory goes to graphics, and what that means for Qwen 4: https://www.artificialignorance.net/run-qwen4-35b-a3b-mac-apple-silicon/
- M4 Pro with 48GB, 8K window: 69.1 tok/s on low thinking, the same 5 of 5 coding checks as high: https://flaviocopes.com/qwen4-35b-a3b/
{% endraw %}
