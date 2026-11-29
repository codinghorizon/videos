---
layout: default
title: "What's Happening To Qwen? (Qwen4-Max Is Closed)"
permalink: /whats-happening-to-qwen-closed/
date: 2026-11-29
---

# What's Happening To Qwen? (Qwen4-Max Is Closed)

{% raw %}
Format: figure | where it is said | URL. OURS = our own arithmetic from the figures beside it.

## Qwen4-Max

- 16 Nov 2026 general release; 2.4T-parameter backbone, 71B active per token; text, images and video; 1M-token prompt; API and apps only, no weights | VentureBeat | https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals
- $1.50 per million input tokens, $4.50 per million output; average Work360 task 62% cheaper | VentureBeat, same article
- 43 on the Artificial Analysis Intelligence Index; Qwen3.8 Max 34 | https://artificialanalysis.ai/models/qwen4-max
- Limited preview from 11 Nov 2026, five days before general release | the launch reports above
- "Smaller Qwen4 models will soon be released to developers worldwide" (no date, sizes or licence) | Alibaba at the Qwen4-Max launch, reported by https://letsdatascience.com/blog/alibaba-gave-away-2-4-trillion-model-qwen4-max-is-closed

## The Max line before Qwen4

- Every Max preview since Sep 2025 was API only; Qwen3.8 Max (Aug 2026) was the first Max with open weights | NYU Shanghai RITS | https://rits.shanghai.nyu.edu/ai/qwen-restates-its-open-weight-promise-max-tier-still-closed/
- 22 Sep 2026: the Qwen team lead said Qwen would "continue to adhere to open source and openness"; 460+ open models, 3 billion+ downloads | RITS, same article
- Qwen3.8 Max: 2.4T parameters, 95B active, open weights, 29,799 downloads last month | https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B
- Qwen3.8 27B: 5,595,700 downloads last month | https://huggingface.co/Qwen/Qwen3.8-27B
- 188x more downloads | OURS: 5,595,700 / 29,799
- Smallest Qwen3.8 Max file 397GB | https://huggingface.co/unsloth/Qwen3.8-2.4T-A95B-GGUF
- Used RTX 3090 24GB, $1,921 going rate (85 active listings, 2026-11-29) | https://rigprice.com/gpu/rtx-3090/
- 17 cards, $32,657 | OURS: 397GB over 24GB cards with room to run; 17 x $1,921
- 427 million output tokens for the price of one used 3090 | OURS: $1,921 / $4.50 per million
- No Qwen4 repository; last big release Qwen3.8 Flash Next (Aug) | https://huggingface.co/Qwen (checked 2026-11-28)

## Beijing's export rules

- July 2026: Reuters reported China's commerce ministry met Alibaba, ByteDance and Z.ai about limiting overseas access to top models, open weights included | The Next Web | https://thenextweb.com/news/china-curbing-overseas-access-top-ai-models
- 16 Oct 2026 draft export control list from two ministries: large AI models' weights and source code; trigger 2 trillion parameters or more; comments closed 15 Nov; open-source code and published research exempt | The Next Web | https://thenextweb.com/news/china-ai-export-controls-draft
- 20% over the line | OURS: 2.4T against 2T

## Kimi K3.1 Pro

- Released on Hugging Face 2 Nov 2026, 2.8T parameters, open weights | https://huggingface.co/moonshotai/Kimi-K3.1-Pro
- Licence: a model service with over $20 million a year in revenue needs a separate agreement with Moonshot | https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE
- 47 on the Artificial Analysis index, top open model | https://artificialanalysis.ai/leaderboards/models?weights=open

## Qwen licences

- Qwen3.8 27B: Apache 2.0, perpetual and irrevocable | https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/LICENSE
- Qwen3.8 Max licence: a model service or AI work assistant business with aggregate revenue over US$50,000,000 must obtain a separate licence | https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B (licence file)
- Qwen3.8 Flash Next (125B, 6B active): Qwen Community License; a model service, coding assistant or office assistant business must obtain a separate licence, no revenue threshold | https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/LICENSE
- Qwen3.8 27B at 4 bit: 16.6GB (Unsloth) | https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- Qwen3.8 27B scores 20, Flash Next 28 on the Artificial Analysis index | https://artificialanalysis.ai/models/qwen3-8-27b

## Strata

- Latest release 27 Nov 2026 | https://github.com/Niko1221/Strata/releases
- Community run: RTX 3060 12GB, 64GB system memory, Flash Next 2-bit, 4K prompt 42.9 tok/s; 260K context 37.4 tok/s; October build | https://github.com/Niko1221/Strata/blob/main/docs/bench-results/2026-10-09-community-rtx-3060-0141/README.md

## Open models for a 24GB card

- Inkling 2 Mini: Thinking Machines Lab, 20 Nov 2026, Apache 2.0, 26.4B | https://thinkingmachines.ai/news/inkling-2-mini ; 4-bit file 16.6GB | https://huggingface.co/unsloth/Inkling-2-Mini-GGUF
- Gemma 4 31B: Google, Apache 2.0, since March 2026 | https://huggingface.co/google/gemma-4-31B-it
- Nemotron 3.5 Bolt 74B in a 22GB file; 87.8 tok/s on an RTX 3090 at a 4K prompt | https://llm-speed.com/blog/nemotron-3-5-bolt-74b-24gb-measured

## Open models for a big-memory machine

- GLM 5.3 Flash: Z.ai, 320B, MIT, 4-bit file 200GB | https://huggingface.co/unsloth/GLM-5.3-Flash-GGUF
- DeepSeek V4.1 Flash: October 2026, 763B, MIT, smallest file 233GB | https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1017-GGUF
{% endraw %}
