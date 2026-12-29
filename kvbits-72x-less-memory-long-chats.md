---
layout: default
title: "The End Of VRAM Limits For Local AI?"
permalink: /kvbits-72x-less-memory-long-chats/
date: 2026-12-29
---

# The End Of VRAM Limits For Local AI?

{% raw %}
Every page below was read on 28 December 2026. We ran nothing ourselves. "Our maths" marks a figure we derived.

## Not opened, on purpose
The KVBits repository and the author's Hugging Face model pages carry a "MIT + NO CLAUDE (MITNC-1.0)" licence that
excludes Anthropic, so we did not open, run or show them. The paper, the forum thread and third party articles are
the sources. Claims that appear only in the repository are not in this video.

## The paper: https://arxiv.org/abs/2612.40502 (v1, 24 Dec 2026, sole author Lucian Bicsi)
- Qwen3-4B: 147,456 bytes a token uncompressed (bf16), 2,048 with KVBits: 72x per token, 56x in total at 32K (4.72 GB to 84.7 MB).
- The first 4 and the newest 128 tokens stay exact.
- 24GB Nvidia L4, 32K tokens each: uncompressed runs out at the 4th sequence; KVBits holds 64 (19.02 GB, 66.6 tok/s in total).
- One 32K chat: 12.87 GB to 8.70 GB; 18.6 to 20.2 tok/s; reading the prompt 12.23 s against 12.21 s; peak 15.40 GB to 11.76 GB.
- LongBench, 8 tasks: 57.31 to 56.92. Worst task (MultiFieldQA) 58.68 to 53.97.
- RULER 32K, 10 trials a task: needle tasks 100% both; 5-hop variable tracking 50% to 40%.
- Copy test, Qwen3-0.6B, 48-token passages: phase A 80% against 64% perfect; phase B 95% against 45%. The paper puts part of
  phase B down to a position limit in training; the bigger models were trained to position 36,864.
- Translator (codec): 453.8 MB, pays back after about 3,100 tokens, 6.4 hours of training on one L4.
- Llama-3.1-8B is the second model. 32B to 70B is future work.
- Earlier cross-layer methods (KVTC, PiedPiperKV) rebuild full size keys and values and decode slower.

## Outside checks
- Forum thread: https://discuss.huggingface.co/t/i-compressed-the-kv-cache-72x-with-a-drop-in-transformers-cache-looking-for-independent-reproduction-and-feedback/194549
  One person ran Qwen3-4B on an L4 (26 Dec), found two bugs, and wrote "I haven't reproduced LongBench, tested a 3090/4090
  or measured serving throughput." The author posted 169 chats at 97.9 tok/s on 26 Dec (about 0.58 each, our maths).
- Works through Transformers; licence as above: https://vramcalculator.com/kvbits-2kb-token/
- GitHub issue search for "kvbits" on ollama/ollama, ggml-org/llama.cpp and vllm-project/vllm: 0 results each, 28 Dec.

## Rechecked on 29 Dec 2026
- "kvbits" in issues and pull requests: ollama/ollama 0, ggml-org/llama.cpp 0, vllm-project/vllm 0, lmstudio-bug-tracker 0. "Not in the apps yet" stands.
- arXiv 2612.40502 is still v1 (24 Dec). The forum thread still has 4 posts, the last on 26 Dec: still one outside tester.
- Strata's newest release is still 0.2.44 (25 Dec), MIT.
- Ollama docs: 4k context under 24 GiB, at least 64000 for coding tools; q8_0 about 1/2, q4_0 about 1/4, a global option. Unchanged.

## What you can do today
- Ollama context: 4K under 24 GiB of VRAM, at least 64000 for coding tools and agents: https://docs.ollama.com/context-length
- Ollama K/V cache: q8_0 about 1/2, q4_0 about 1/4, one global option, needs flash attention: https://docs.ollama.com/faq
- LM Studio flash attention and K/V cache types, per model: https://lmstudio.ai/docs/typescript/api-reference/llm-load-model-config
- Strata: free, MIT, keeps part of a model in RAM, 0.2.44 on 28 Dec: https://github.com/Niko1221/Strata

## Our maths (GiB; notes = layers with growing notes x 2 x KV heads x head size x 2 bytes x 32,768 tokens)
| model | file | notes, full | total | 8 bit notes | total |
|---|---|---|---|---|---|
| Qwen3 8B Q4_K_M | 4.68 | 4.50 | 9.18 | 2.39 | 7.07 |
| Qwen3 14B Q4_K_M | 8.38 | 5.00 | 13.38 | 2.66 | 11.04 |
| Qwen3 32B Q4_K_M | 18.40 | 8.00 | 26.40 | 4.25 | 22.65 |
| Qwen3.5 9B Q4_K_M | 5.29 | 1.00 | 6.29 | | |
| Qwen 3.8 27B IQ4_XS | 13.37 | 2.00 | 15.37 | 1.06 | 14.43 |
- Qwen 3.8 27B Q4_K_M 15.43 + 256K tokens at 4 bit 4.5 = 19.93. 262,144 tokens is about 197,000 words, two novels.
- Notes a token: Qwen3-4B 147,456 B; Qwen 3.8 27B 65,536 B (16 of 64 layers); Qwen3.5 9B 32,768 B (8 of 32 layers).
- 4 bit cache is 18/64 of full size, so 41,472 B a token against 2,048: about 20x.
- 147,456 / 4 bytes of text = 36,864 times.
- KVBits on a 14B or 32B is untested: "under nine" and "around five free" assume the notes nearly vanish.

## Viewer comments used
- 186J_yNEamg: "Fits 24G at Q4 with 256k KV cache at Q4"
- Mv3OLBtgPPA: "flash attention gives incorrect output on big context, probably force flash att off", RTX 3090 24GB, DeepSeek
{% endraw %}
