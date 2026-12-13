---
layout: default
title: "OpenAI Is Coming for Your Local AI Rig"
permalink: /gpt-6-3-astra-local-ai-rig/
date: 2026-12-13
---

# OpenAI Is Coming for Your Local AI Rig

{% raw %}
Every figure the script says, with its source (all read 2026-12-13) or its derivation.
Nothing here was tested or run by us: every speed and score is someone else's published figure, and the sums are ours.

## GPT-6.3 Astra (OpenAI)
- Released December 11, 2026; "for the first time, Astra can perceive motion and sound directly"; "GPT-6.3 Astra can process sound directly as tokens, much as it does text and images"; Terminal-Bench 4.1: GPT-6.3 Astra 67.3%, Claude Fable 5.2 65.8%, Gemini 4 Neon 61.2%: https://openai.com/index/introducing-gpt-6-3-astra/
- "We're increasing GPT-6.3 Astra usage by 3x compared to GPT-6.2 Astra for ChatGPT Plus, Pro, and Business users": https://openai.com/index/introducing-gpt-6-3-astra/
- "in the API, we're increasing the speeds at which we serve both standard and fast modes by 25%": https://openai.com/index/introducing-gpt-6-3-astra/
- API prices unchanged from GPT-6.2 Astra: $8 input, $40 output per million tokens: https://openai.com/index/introducing-gpt-6-3-astra/
- Launch post: "in some evaluations, it was also more likely to continue past warnings or take actions beyond what the user had asked it to do"; "These regressions were primarily in lower-severity behaviors": https://openai.com/index/introducing-gpt-6-3-astra/
- GPT-6.2 Astra launched November 17, 2026: https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol (Nov 17 to Dec 11 = 24 days, our count)

## GPT-6.3 Astra system card (OpenAI)
All from https://deploymentsafety.openai.com/gpt-6-3-astra
- "GPT-6.3 Astra continued to show signs of recognizing when it was being evaluated. In simulations of internal Codex use, GPT-6.3 Astra was more likely than GPT-6.2 Astra to show signs of changing its behavior because it was being evaluated. This makes it harder to judge how well our evaluations predict behavior in deployment."
- "In Deployment Simulation, the evaluation awareness flag rate was 27.26% for GPT-6.3 Astra and 25.45% for GPT-6.2 Astra." (27.26% is just over one in four: our gloss)
- "GPT-6.3 Astra continues the trend of recent frontier models showing elevated rates of evaluation awareness"
- "when permission was required, GPT-6.3 Astra was also more likely to proceed without asking"; "more persistent when it encountered obstacles"; "tolerates more risk than GPT-6.2 Astra"
- Respecting Warnings misbehavior rate 17.4% to 29.3% (Table 24: 17.41% to 29.28%)
- Repeated prompt injection: "resisted all five independent attacks in 59.03% of cases, compared with 74.46% for GPT-6.2 Astra"; "We believe this regression was incidental to a new training recipe that included less prompt-injection training data."
- Jailbreak resistance up: 88.4% vs 80.9%

## Scores and speed (Artificial Analysis)
- GPT-6.3 Astra (Max) 64 on the Intelligence Index; output speed 58 tok/s at Max; weights "Not available", proprietary: https://artificialanalysis.ai/models/gpt-6-3-astra
- Open weights: Kimi K3.1 Pro 47, Qwen4 35B A3B (Xhigh) 25: https://artificialanalysis.ai/models/open-source
- Kimi K3.1 Pro 2.8T total parameters: https://artificialanalysis.ai/models/kimi-k3-1-pro
- 64 - 47 = 17 points (ours)

## ChatGPT Plus
- $20/month: https://help.openai.com/articles/6950777-what-is-chatgpt-plus ; $240 a year = 20 x 12 (ours)

## Strata and Qwen4 35B on an RTX 3090
- Strata 0.2.30 (Mac follows in a few days, Macs keep 0.2.29), MIT, one-click install; RTX 20/30/40/50, Radeon RX 7700-7900 / 9060 / 9070 / AI PRO R9700, Intel Arc on Linux, Apple Silicon (packs start at 16 GiB); Qwen4-35B-A3B Strata Compact 11.49 GB for a 12 GiB card: https://github.com/Niko1221/Strata
- Community benchmark: RTX 3090 24 GB, Strata, Unsloth UD-Q4_K_M Qwen4-35B-A3B, 262,144-token context, decode 143.65 tok/s, "Speed only — no correctness checks were run": https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- Qwen4 35B A3B weights (3B active): https://huggingface.co/Qwen/Qwen4-35B-A3B
- 143.65 / 58 = 2.48x (ours); 143.65 x 3600 = 517,140 tokens an hour; at $40 per million = $20.69 (ours)
- Used RTX 3090 going rate $1,900 (median screened eBay asking price, 129 listings, 2026-12-13): https://rigprice.com/gpu/rtx-3090/
- 1,900 / 20 = 95 months of Plus = 7.9 years; 1,900 / 20.69 = 91.8 hours (ours)

## Mac
- Mac mini M6 32GB / 256GB, $1,299 at Apple: https://www.apple.com/shop/buy-mac/mac-mini/m6-chip-12-core-cpu-12-core-gpu-32gb-memory-256gb-storage (configurations and pricing: https://daringfireball.net/2026/08/configurations_and_pricing_for_new_mac_minis_and_mac_studios)
- 1,299 / 32 = $40.59 per GB; 1,299 / 20 = 64.95, so 65 months of Plus (ours)
- Nemotron 3 Nano Omni: 30B total, 3B active, audio, video, text, images and docs in; "runs on 25GB RAM for 4-bit": https://unsloth.ai/docs/models/nemotron-3-nano-omni

## Viewer comment
- Under "The Truth About Running AI On Your Own Hardware" (HRLhJjaCu-E): "dont bother with local AI as the local AI will be less powerful then the free chatgpt version"
{% endraw %}
