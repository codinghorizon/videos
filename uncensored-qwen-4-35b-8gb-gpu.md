---
layout: default
title: "Is 8GB All You Need for Uncensored Qwen 4?"
permalink: /uncensored-qwen-4-35b-8gb-gpu/
date: 2026-12-17
---

# Is 8GB All You Need for Uncensored Qwen 4?

{% raw %}
Read 2026-12-16 unless a row says otherwise. Every speed and score is somebody else's published
result; the rows marked "our maths" are calculations from the sources beside them.

## The model

- Qwen4-35B-A3B: Apache 2.0, 35B parameters in total, 3B active, 256 experts with 8 routed and 1 shared, 40 layers, plus a 20B n-gram table: https://huggingface.co/Qwen/Qwen4-35B-A3B
- UD-Q4_K_XL is 24.72GB of model and 11.52GB of n-gram table, 36.24GB in all (our maths). UD-IQ4_XS is 20.52GB of model, 4.2GB less: https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF
- The table stays on the SSD: https://unsloth.ai/docs/models/qwen4
- About 3GB of always-used parts on the card, experts in RAM, about 40GB of free disk: https://www.artificialignorance.net/run-qwen4-35b-a3b-8gb-12gb-16gb-gpu/
- Context: 10 full-attention layers, 2 key-value heads of 256, 16 bit: 20,480 bytes a token, so 50,000 tokens is 1.02GB (our maths from config.json): https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json
- RAM left over: 24.72GB less 3GB on the card is 21.7GB, so 32GB leaves about 10GB (our maths).

## What uncensored means

- Refusals follow one direction in the 13 models the paper studied: https://arxiv.org/abs/2406.11717

## The downloads

- Passed 17 million, 430 repositories, published 2026-12-09, Pasquale Pillitteri; the same page says no independent lab has repeated the measurements: https://pasqualepillitteri.it/en/news/40922/qwen4-35b-uncensored-17-million-downloads
- About 37 million across 1,048 repositories, 2026-12-13; counts are file requests: https://maccus.fr/en/qwen4-uncensored-downloads/

## The versions (every score is the uploader's own)

- Heretic v3, OS-Software: refusals 206 to 2 of 208, MMLU 81.58% to 81.51% on 14,042 questions (about 10 more wrong answers, our maths), measured on UD-Q4_K_XL, vision not evaluated, v1 and v2 kept, Apache 2.0, 1,367,281 downloads: https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF
- SC117: nine sizes, checksums, UD-Q4_K_M refuses 10 of 100 with thinking off: https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF
- synthetic0x: V1 still refused 126 of 288; the V2 adapter 0 of 288, unfinished thinking 5 to 20 of 176; an 8GB recipe: https://huggingface.co/synthetic0x/Qwen4-35B-A3B-Heretic-GGUF
- OpenUncensored: Q4, Q6 and Q8 only, sells an API: https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF
- AtomicChat: 13,017,502 downloads, refusal tests of 20 prompts per build, a Repair LoRA with v6: https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF
- huihui-ai: "a crude, proof-of-concept implementation": https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF
- dealignai: its own community license, v0.3: https://huggingface.co/dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF
- Ternary Bonsai 2.5 27B Heretic: smallest file 5.99GB, MMLU 77.60%, needs the PrismML build of llama.cpp for that file, 11 of 100 thinking answers did not finish: https://huggingface.co/OS-Software/Ternary-Bonsai-2.5-27B-Uncensored-Heretic-GGUF

Rechecked 2026-12-17, before the render: every version above still says what its row says. Download
counts moved: AtomicChat 13,846,172, Heretic v3 1,625,526, so the gap went from 9.5 times to 8.5
(our maths). Beat 088 said "nearly ten times" and now says "several times".

## Speeds

- 29 tok/s: uncensored SMX3_XL (3 bit), RTX 4060 Laptop 8GB, 32GB DDR5, Ryzen 7 7840HS, llama.cpp b12992, 16K context: https://huggingface.co/synthetic0x/Qwen4-35B-A3B-Heretic-GGUF/discussions/2
- 24 to 31 tok/s: normal Qwen 4, Q4_K_XL, RX 7600 8GB, 60GB of RAM, llama.cpp: https://llamaperf.com/gpu/rx-7600
- 30 to 33 tok/s: normal Qwen 4, Q4_K_M, RTX 4060 8GB, 65,536 context: https://llamaperf.com/gpu/rtx-4060-8gb
- 20 to 25 tok/s: normal Qwen 4, UD-IQ3_XXS, RTX 5060 8GB, 16GB of RAM, PolyStrata: https://llamaperf.com/gpu/rtx-5060-8gb
- 30.43 tok/s in llama.cpp, 51.22 in Strata, 46.47 in Strata with MTP on, prompt reading 769.49: normal Qwen 4, RTX 3070 Ti 8GB, 32GB of RAM: https://dev.to/8gblab/5122-toks-on-8gb-vram-vs-40-toks-on-16gb-qwen4-35b-a3b-speed-is-not-decided-by-vram-alone-20af
- 107 tok/s: Heretic v3, GSQ-RCO IQ3_XXS, RTX 3070 8GB, 64GB of RAM, Strata with MTP: https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF/discussions/5
- One user on 3 bit files: "I have tried numerous IQ3's and they hallucinate like mad" (16 December 2026), same thread: https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF/discussions/5
- Strata's setup screen did not recognize a modified file (Heretic v2, RTX 3060 12GB): https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF/discussions/2
- 118 tok/s: normal Qwen 4, NVFP4, RTX 3090, llama.cpp, no MTP: https://llamaperf.com/gpu/rtx-5060-ti-16gb
- MTP: 1.3 times faster decoding, Unsloth: https://unsloth.ai/docs/models/qwen4
- Waits (our maths): 5,000 tokens is 98 seconds at 51.22 and 42 at 118; 20,000 tokens is 26 seconds at 769.49.
- Strata: https://github.com/Niko1221/Strata

## Hidden instructions

- With no defense: 4.6% for the normal model, 21.9% AtomicChat, 48.1% SC117; thinking off, one run per case, Dmitrii Maslennikov: https://dev.to/dm_maslennikov/uncensored-qwen4-copies-obey-injected-instructions-up-to-10x-more-often-4g68

## Prices

See PRICES.md: https://www.newegg.com/p/N82E16820991076 , https://rigprice.com/gpu/rtx-3060-12gb/ , https://rigprice.com/gpu/rtx-5060-ti-16gb/ , https://rigprice.com/gpu/rtx-3090/

## Not checked

- No independent lab has confirmed any uploader's quality or refusal score.
- The used prices are asking prices.
- The 26 second wait scales a reading speed measured on a 2,294 token prompt.
{% endraw %}
