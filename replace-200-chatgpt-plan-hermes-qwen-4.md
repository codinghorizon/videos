---
layout: default
title: "You Don't Need a $200 ChatGPT Plan Anymore (Qwen 4 + Hermes)"
permalink: /replace-200-chatgpt-plan-hermes-qwen-4/
date: 2026-12-16
---

# You Don't Need a $200 ChatGPT Plan Anymore (Qwen 4 + Hermes)

{% raw %}
Pages read on 16 December 2026. Prices and their sums are in PRICES.md. Every speed and score is a figure
its own author published; none is ours. "Our maths" marks arithmetic on published figures.

## What the $200 ChatGPT Pro plan gives you
- Pro comes "at $100, $200, or $500 USD per month"; Plus is $20: https://learn.chatgpt.com/docs/pricing , https://chatgpt.com/pricing
- Pro model, longer sessions, weekly allowance, credits; no five hour limit on Pro at the moment: https://help.openai.com/en/articles/9793128
- ChatGPT and Codex share one allowance; plain instant chats do not use it: https://help.openai.com/en/articles/20001625

## Hermes Agent 1.0 and Qwen 4 35B-A3B are both free
- Hermes Agent by Nous Research, open source, 1.0 released 8 Dec 2026: https://github.com/NousResearch/hermes-agent/releases
- Qwen4-35B-A3B, Apache 2.0: https://huggingface.co/Qwen/Qwen4-35B-A3B ; about 22GB at 4 bits, lookup table can stay on SSD: https://unsloth.ai/docs/models/qwen4
- GSQ-RCO-Q4_K_S pack: 43.6GB download, 4.5 bits, 20.92GB file: https://github.com/Niko1221/Strata/releases/tag/v0.2.32

## Five everyday jobs the free agent can do
- Alex Grankin, MacBook Pro M5 Max, Qwen 4 at 4 bits: invoices, skill, three booking tools, memory, weekday 7am briefing: https://theaibridges.substack.com/p/hermes-agent-10-qwen-4-how-to-set

## Hermes and Qwen 4 passed 49 of 49 tests on an RTX 4070
- Hermes + Qwen4-35B-A3B NVFP4 (Basalt), RTX 4070 12GB, 64GB RAM: 49/49 in 1h13m, best of that owner's five runs (others 45 to 48): https://airbench.ai/checkup/7451754d-9c5c-4963-bba4-2c9bb0b3fb07/report
- Codex, GPT-6.2 Sol medium: 49/49 in 12m09s; pi on an RTX 4070 Ti Super 16GB with Qwen4 GSQ-RCO-IQ3_XXS: 49/49 in 10m03s: https://airbench.ai/leaderboard
- 73 / 12.15 = 6.0x (our maths)

## ChatGPT is still stronger at hard coding
- FrontierCode-AA 2.0, 132 tasks: GPT-6.3 Astra 48.4, Qwen4 35B A3B 16.1, both at the highest thinking: https://artificialanalysis.ai/evaluations/frontiercode-2-0 ; 48.4 / 16.1 = 3.0x (our maths)
- AutomationBench-AA: Astra 76.2, Qwen4 35B A3B 57.9, above GPT-6 Luna: https://artificialanalysis.ai/evaluations/automationbench-aa

## A used RTX 3090 costs 8 months of ChatGPT Pro
- eBay sold median $1,612 from 1,070 sales in 90 days; US asking about $1,883: https://www.pcprice.watch/gpu-buying-guide/rtx-3090-price-used-and-specs
- 1612 / 200 = 8.06 months; 1612 / 20 = 80.6 months = 6.7 years (our maths)
- US average residential price 18.17 cents: https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a

## Qwen 4 reads 132 tokens for every one it writes
- 27M input and 205K output tokens per Intelligence Index task: https://artificialanalysis.ai/models/qwen4-35b-a3b ; 27,000,000 / 205,000 = 132 (our maths)

## Cards and speeds
- Strata v0.2.32. RTX 3060 12GB, 16GB RAM, Compact: 76.4 tok/s writing, 1,515 reading at 16K; packs start on 6GB cards; 4 bit on a 16GB card wants about 64GB RAM; RTX 5060 Ti 3 bit 204 tok/s; RTX 3090 211 writing and 4,606 reading; RTX 5090 reads 16K tokens in about 1.5 s: https://github.com/Niko1221/Strata/releases/tag/v0.2.32 , https://github.com/Niko1221/Strata
- 16,000 / 4,606 = 3.5 s; 16,000 / 1,515 = 10.6 s; 6999.99 / 200 = 35 months; 6999.99 / 1612 = 4.3x (our maths)

## How to set up Hermes Agent with Qwen 4
- Desktop app, local models page, 64,000 context minimum, nothing under 4 bits: https://hermesagent.com/docs/user-guide/local-models , https://hermesagent.com/docs/getting-started/quickstart
- strata connect hermes with the write and check options: https://github.com/Niko1221/Strata

## Hermes settings to change first
- Approvals (smart by default), containers, scripts on desktop: https://hermesagent.com/docs/user-guide/security
- Self approved delete in one of two runs, older version: https://github.com/NousResearch/hermes-agent/issues/164769
- execute_code on 2/15, off 14/15 then 15/15, v0.23.4: https://github.com/NousResearch/hermes-agent/issues/166965
- The Dark Factory, 1.0: leave tools on, low thinking for single jobs: https://youtu.be/K4BsIQ4iUh8

## Not checked
- The airbench, Strata and GitHub issue figures are single owner or developer reports.
{% endraw %}
