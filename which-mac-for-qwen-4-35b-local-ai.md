---
layout: default
title: "You Don't Need an Expensive Mac Anymore (Qwen 4 35B)"
permalink: /which-mac-for-qwen-4-35b-local-ai/
date: 2026-12-17
---

# You Don't Need an Expensive Mac Anymore (Qwen 4 35B)

{% raw %}
Pages were read on 16 December 2026. Prices and their sums are in PRICES.md. Speeds are the figures their
own authors published; none is ours.

| what the video says | source | note |
|---|---|---|
| Apache 2.0; 35B parameters, 3B active; 1,048,576 tokens of context | https://huggingface.co/Qwen/Qwen4-35B-A3B | released 4 December 2026 |
| 4-bit files: 20.5GB (UD-IQ4_XS), 23.7GB (UD-Q4_K_M), 24.7GB (UD-Q4_K_XL) in memory with an 11.5GB lookup table on the SSD; downloads 32.0, 35.2, 36.2GB. Same next word as the full model: IQ2_S 86.8%, Q4_K_M 93.2%, Q6_K 94.35%. 3-bit file UD-IQ3_XXS: 17.2GB in memory (28.7GB download), drawn in 065-066. The smallest files sometimes loop | https://unsloth.ai/docs/models/qwen4 | |
| macOS gives the GPU about two thirds of memory up to 32GB and three quarters above (16 to 10.7, 32 to 21.3); raised with iogpu.wired_limit_mb; 16GB starts at 8K of context | https://www.artificialignorance.net/run-qwen4-35b-a3b-mac-apple-silicon/ | |
| Context costs 20KB a token, so 50,000 tokens take 1GB | https://ai-on-mac.com/articles/qwen4-35b-a3b-mac-en/ | calculated, not run |
| MacBook Air M4 16GB: 27 tok/s, IQ2_S; another M4 16GB on Q4_K_M streamed from SSD: about 10 | https://llamaperf.com/gpu/m4-16gb | owner reports |
| M4 Pro 24GB: Splash IQ3_XXS 66 against llama.cpp 37; a 3-bit file at 64K left almost no memory | https://llamaperf.com/gpu/m4-pro-24gb | owner reports |
| MacBook Air M5 24GB on Strata: 35 to 40, then it failed to load; Flash-Next on a 2-bit file and a modified Splash | https://llamaperf.com/gpu/m5-24gb | owner report |
| M6 32GB: MacBook Pro 63 (Splash 1.8.0, UD-Q4_K_M); Mac mini 50 at a 150K limit, 17.6GB used, prompt reading 997 tok/s; Ollama 30; Mac mini with UD-Q6_K at 55 to 65, 35 of 37 tasks passed first time | https://llamaperf.com/gpu/m6-32gb | owner reports |
| M5 Pro 48GB: 103.9 tok/s at 2K, 29.2 GiB peak at 921K of context, prompt reading 2,492 tok/s; another owner 160 | https://llamaperf.com/gpu/m5-pro-48gb | owner report |
| M5 Pro 64GB: about 100 on prose and 190+ on code; Qwen 3.8 Flash-Next 125B at 32.1 tok/s with a 51.75 GiB peak | https://llamaperf.com/gpu/m5-pro-64gb | owner reports |
| Mac Studio M5 Ultra 96GB, 80-core GPU: 378 tok/s average on UD-Q4_K_M with Splash 1.8.1 (code 463, prose 185), whole Mac using 34GB | https://libre-software.net/ai/qwen4-35b-a3b-mac-studio-m5-ultra/ | |
| MacBook Pro M1 Max 64GB (2021): 38.8 tok/s on Ollama, prompt reading 370 tok/s | https://blog.nickleghorn.com/2026/12/04/qwen-4-35b-a3b-on-ollama-mlx-on-a-2021-macbook-pro-m1/ | |
| Splash: free, Apache 2.0; its app needs an M3 or newer on macOS 26.4 or later (README, read again 2026-12-17); drafts with a small helper model; SSD cache up to 32 GiB | https://github.com/incoai/splash | |
| Strata on Mac: M1 or newer, macOS 15+ (docs/MAC.md); Qwen 4 listed, from a Mac with 16 GiB (README) | https://github.com/Niko1221/Strata | Mac support marked new |
| Memory speed: M6 24/32GB 170GB/s, M5 Pro 307GB/s | https://www.apple.com/mac-mini/specs/ | |
| Adults read 238 words a minute | https://biblio.ugent.be/publication/8647789 | Brysbaert |
| A token is about three quarters of a word | https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens | |
| Viewer comment, 22 November 2026, word for word: "I bought the Mac mini M6 32GB, what is it supposed to do?" | https://www.youtube.com/watch?v=BASZzlJkk08 | comment UgyLcfj924fILaVz4Bt4AaABAg |

## Our sums

- 50 tok/s x 60 x 0.75 = 2,250 words a minute, 9.45 times 238.
- 185 / 63 = 2.9; 6,799 / 1,299 = 5.23; 5,500 / 1,299 = 4.23 more minis.
- 60,000 / 997 = 60 s; 60,000 / 2,492 = 24 s; 2,492 / 997 = 2.5.
- 1,299 / 20 = 65 months; 1,299 / 200 = 6.5 months; 6,799 / 20 / 12 = 28 years.
- 96 - 34 = 62GB.
{% endraw %}
