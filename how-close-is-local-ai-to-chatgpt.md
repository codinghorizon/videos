---
layout: default
title: "How Close Is Local AI To ChatGPT?"
permalink: /how-close-is-local-ai-to-chatgpt/
date: 2027-01-02
---

# How Close Is Local AI To ChatGPT?

{% raw %}
Pages read on 2 January 2027. Prices and their sums are in PRICES.md. Every score and speed is a figure its own
author published; none is ours. "Our math" marks arithmetic on published figures.

## What ChatGPT's plans give you
- Free and Go run GPT-6 Luna; Plus and Pro choose GPT-6.2 Sol and GPT-6.3 Astra; https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt
- Free chat window 27K tokens (about 12 pages of input), Plus Instant 54K, Plus reasoning 256K: https://chatgpt.com/pricing/
- GPT-6.3 Astra released 11 December 2026; GPT-5.6 Sol retired from paid Chat 23 December 2026 (GPT-5.6 Luna stays in Work and Codex); Pro 100, Pro 200, Pro 500; ChatGPT Images 2.6; dots, email on Plus: https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Free tier: unlimited everyday text, separate limits for images and uploads: https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq
- Plus: $20, Instant text unlimited, shared 5-hour and weekly allowance for higher reasoning, voice, images and Codex; asking for logo ideas on Instant doesn't count, generating the logo does: https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus
- Go at $8 in the US: https://openai.com/index/introducing-chatgpt-go/ and plan table: https://chatgpt.com/pricing/
- Ads may appear on Free and Go: https://help.openai.com/en/articles/20001047-ads-and-privacy-controls-in-chatgpt
- GPT-Ada, invite only through Voyager: https://www.neowin.net/news/openai-introduces-gpt-ada-a-powerful-new-ai-model-you-cant-access-yet/

## The scores
- Intelligence Index v5.1.1: GPT-6.3 Astra 61, GPT-6.2 Sol 54, GPT-6 Luna max 24 and medium 16, Kimi K3.1 Pro 43, DeepSeek V4.1 Flash 1214 40, Mistral 5 Nano 34, Muse Glimmer 1.5 31, Qwen4 35B A3B 24: https://artificialanalysis.ai/leaderboards/models
- Progress Index v1: GPT-5.4 309 (March 2026), GPT-5.5 xhigh 320 (April 2026), GPT-5.6 Sol max 332 (July 2026); Qwen4 35B 305, Mistral 5 Nano 324, DeepSeek V4.1 Flash 1214 336: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index and https://artificialanalysis.ai/models/open-source
- Astra output speed 47 tok/s at max effort: https://artificialanalysis.ai/leaderboards/models
- 34/61 = 56%, 40/61 = 66%, 40/54 = 74% (our math)

## The home machines
- Mistral 5 Nano: 95.2B parameters, 6.7B active; Compact 38.15GB, 32GB of system RAM, same next word 94.58%; Ultra 50.70GB, 48GB of system RAM, 98.25%: https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata
- Strata v0.2.36, 128K context. Compact: RTX 4060 8GB 26.50, RTX 3060 12GB 45.11. Ultra: RTX 5060 Ti 16GB 56.36, RTX 3090 86.84 plain and 119.7 drafting: https://github.com/Niko1221/Strata/releases/tag/v0.2.36
- Strata v0.2.48, two RTX 3090s, Compact: 140.3 plain, 195.9 drafting: https://github.com/Niko1221/Strata/releases/tag/v0.2.48
- Muse Glimmer 1.5 on an RTX 5060 Ti 16GB, IQ3_S file, 34 tok/s; on an RTX 3060 12GB, IQ2_XS file, 26 tok/s: https://github.com/Niko1221/Strata/releases/tag/v0.2.38
- IQ3_S keeps 98.8% (the file makers' figure): https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF
- Qwen4 35B A3B packs start at a 6GB card: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- Keeping expert layers on the processor in llama.cpp (--n-cpu-moe): https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- DeepSeek V4.1 Flash 1214, 552B with 16B active, UD-Q2_K_XL weights 199.6GB: https://unsloth.ai/docs/models/deepseek-v4.1-flash
- 26.1 tok/s with drafting (about 13.6 plain) on a 128GB Ryzen AI Max+ 395 on Linux, weights at 2.89 bits, with a 203GB lookup table (maker's figure): https://github.com/mrsirg97-rgb/libosmos/releases/tag/v0.31.2
- Mac Studio M5 Ultra 256GB: 83.90 tok/s at 2.5 bit: https://llamaperf.com/report/7ce8e689-68cc-4f24-8be6-79a2af38989f ; 28.67 tok/s on the original release: https://llamaperf.com/report/d01c52c5-6d4e-402f-a0ec-cdccc91c18cb
- Kimi K3.1 Pro, 1,561GB: https://huggingface.co/moonshotai/Kimi-K3.1-Pro

## Job by job
- Facts (AA-Omniscience v1.1 net score): Astra 43, Sol 40, Qwen4 2, DeepSeek -1, Muse -6, Luna -8: https://artificialanalysis.ai/evaluations/omniscience
- Creative writing votes: Astra 1,547, Kimi K3 1,465; 82 points is an expected 38% win rate (our math): https://arena.ai/leaderboard/text/creative-writing
- Long PDFs (GDP.pdf v1.1): Astra 47.6%, Sol 44.8%, Muse 44.4%, Luna 39.4%: https://artificialanalysis.ai/evaluations/gdp-pdf
- Medical records (MLCR-AA): Astra 41.1%, Luna 26.1%, Muse 23.3%: https://artificialanalysis.ai/evaluations/mlcr-aa
- Code changes (FrontierCode-AA 2.0): Astra 48.4%, Sol 44.4%, DeepSeek 28.4%, Muse 26.2%, Luna 25.2%: https://artificialanalysis.ai/evaluations/frontiercode-2-0
- Terminal jobs (Terminal-Bench 4.1): Astra 66.2%, Muse 34.8%, Luna 12.6%: https://artificialanalysis.ai/evaluations/terminalbench-4-1
- Office agents (AutomationBench-AA v1.5): Astra 82.4%, DeepSeek 75.8%, Sol 68.9%, Muse 54.7%, Luna 45.9%: https://artificialanalysis.ai/evaluations/automationbench-aa
- Mistral 5 Nano (max), on Mistral's own model card: FrontierCode 2.0-AA 28.2, Terminal-Bench 4.1 32.8. Its GDP.pdf and AutomationBench rows are from an older index version (v5.0.2; Qwen4 reads 15.6 and 57.9 there against 31.4 and 49.1 now), so they are never compared: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Images: GPT Image 2.6 Sunburst 1265: https://artificialanalysis.ai/image/leaderboard/text-to-image ; Qwen-Image-2.1 1046: https://artificialanalysis.ai/image/leaderboard/text-to-image/open-weights ; 219 points is an expected 78% win rate (our math)
- Qwen-Image-2.1 Q4_K_M used 9.1GB of VRAM: https://unsloth.ai/docs/models/qwen-image-2.1 ; Qwen Research License: https://huggingface.co/Qwen/Qwen-Image-2.1
- ChatGPT Voice listens and speaks at the same time: https://help.openai.com/en/articles/20001274-chatgpt-voice
- MiniCPM-o 4.5, open full duplex voice: https://huggingface.co/openbmb/MiniCPM-o-4_5

## Adding the app at home
- Web search with no key through DDGS: https://docs.openwebui.com/features/web-search/
- Voice Mode: https://docs.openwebui.com/features/voice/ ; images: https://docs.openwebui.com/features/images/ ; memory: https://docs.openwebui.com/features/memory/ ; automations: https://docs.openwebui.com/features/automations/
- GPT Researcher, Apache 2.0, works with local models: https://github.com/assafelovic/gpt-researcher
- Strata with Hermes Agent and OpenCode: https://github.com/Niko1221/Strata

## Privacy
- Training on by default on Free, Plus and Pro, a switch to turn it off and a separate one for voice: https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt
- Deleted chats scheduled for permanent deletion within 30 days, with security and legal exceptions: https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt

## Rechecked before the render, 2 January 2027
- The Intelligence Index is still v5.1.1, and every model named is still listed with the score used.
- ChatGPT release notes: newest entry 23 December 2026, no newer model. Plans and context sizes unchanged: https://chatgpt.com/pricing/
- Strata 0.2.49 came out on 1 January 2027. Its Muse Glimmer 1.5 figures have drafting on (RTX 3060 12GB, IQ2_XS: 35.1 short prompt, 67.5 at 4K; RTX 5060 Ti 16GB, IQ3_S: 47.3 and 82.1 at temperature 1). The 26 and 34 used here are the plain speeds from 0.2.38, with drafting off: https://github.com/Niko1221/Strata/releases/tag/v0.2.49
{% endraw %}
