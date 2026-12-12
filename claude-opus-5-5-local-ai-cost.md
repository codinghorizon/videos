---
layout: default
title: "What Would It Cost to Run Claude Opus 5.5 Locally?"
permalink: /claude-opus-5-5-local-ai-cost/
date: 2026-12-12
---

# What Would It Cost to Run Claude Opus 5.5 Locally?

{% raw %}
Every figure the script says, with its source (all read 2026-12-12) or its derivation.
Opus 5.5 sizes and speeds are our arithmetic on published estimates: Anthropic has published neither.
The only things we ran are the sponsor tests on unbottled.ai (TEST-LOG below).

## Claude Opus 5.5 (Anthropic)
- Released September 2026; $4 input / $20 output per 1M tokens; no parameter count, architecture or weights: https://www.anthropic.com/news/claude-opus-5-5
- Claude Pro $20/month billed monthly: https://claude.com/pricing
- Artificial Analysis Intelligence Index: Max 59, lowest setting (Low) 35; output speed 107-117 tok/s on Anthropic's API: https://artificialanalysis.ai/models/claude-opus-5-5

## Size estimates (said as estimates)
- April 2026 Musk remark: Grok 0.5T total, one tenth of Opus -> 5T: https://adam.holter.com/elon-musk-accidentally-leaked-anthropics-model-sizes/
- July X thread "Opus is 5T parameters"; serving-speed analysis 1-3T for Opus 4.5/4.6 as served (March); 10T+ inconsistent with throughput: https://www.explainx.ai/blog/claude-sonnet-opus-fable-parameter-counts-debate-july-2026
- 10-20% active (written for Claude Opus 5); MoE reported, unconfirmed: https://aithinkerlab.com/claude-opus-5-trillion-parameters/

## Our maths
- MXFP4 = 4.25 bits per parameter (Ergo ships MXFP4: https://huggingface.co/Amazon-FMR/Ergo).
- 5T x 4.25 / 8 = 2,656.25 GB; / 512 = 5.19 -> 6 Macs = 6 x $22,299 = $133,794. 2T -> 1,062.5 GB -> 3 Macs = $66,897. KV cache not counted (every count a floor).
- 500B active x 4.25 / 8 = 265.625 GB read per token.
- Ceiling = bandwidth / bytes per token. Machines taking turns (layer split): one machine's bandwidth sets the pace. 8 GPUs in one server share each token, so their bandwidth adds.
  - Mac M5 Ultra 1.2 TB/s (https://www.apple.com/mac-studio/specs/): 1200 / 265.625 = 4.52 tok/s; 1T active: 2.26.
  - AI TOP ATOM / DGX Spark 273 GB/s: 1.03 tok/s; 21 boxes (2,656.25 / 128 = 20.75) x $5,999.99 = $125,999.79 (said "$126,000"); 5.83% less than the Macs.
  - RTX PRO 6000 96GB, 1,792 GB/s: 6.75 tok/s; 28 cards (27.67) x $16,499.99 = $461,999.72 (said "$462,000"); 3.45x the price, 1.49x the speed.
  - B200: 180 GB/GPU, 1.44 TB per 8-GPU server, 8 TB/s per GPU; 2 servers; 64,000 / 265.625 = 240.9 tok/s; 16 x $7.69 = $123.04/hr; / (240.94 x 3600 / 1e6) = $141.85 per 1M tokens for one user: https://lambda.com/pricing
- Opus API 107-117 tok/s vs 4.52: 23.7x-25.9x ("about twenty five").
- Break-even: $133,794 / $20 = 6,689.7 months = 557.5 years (2026 + 557 = 2583).
- Ceiling output: 4.5176 x 86,400 = 390,325 tokens a day; x 365 x $20 / 1M = $2,849.37 a year; $133,794 / $2,849.37 = 47.0 years.
- Power: Apple "Maximum continuous power: 480W" (specs page); EIA "averaged 18 cents per kilowatthour (kWh) in 2026" (https://www.eia.gov/outlooks/steo/report/elec_coal_renew.php); 6 x 0.48 kW x 24 h x 365 x $0.18 = $4,541.18 a year, more than the $2,849 API cost.
- Ergo ceiling: ~52 GB read per token from the 2-bit file (config.json tensor sizes, our amazon-ergo-local-ai-cost research); 1200 / 52 = 23 tok/s.
- EVO-X2 24.5 / 4.52 = 5.4x; RTX 3060 90 / 4.52 = 19.9x.

## Hardware prices (PRICES.md has every row)
- Mac Studio M5 Ultra 512GB $22,299: https://www.apple.com/shop/buy-mac/mac-studio/m5-ultra-chip-36-core-cpu-80-core-gpu-512gb-memory-1tb-storage
- GIGABYTE AI TOP ATOM 128GB $5,999.99 (Newegg's own offer): https://www.newegg.com/gigabyte-atagb10-9002-thin-client/p/N82E16859252049
- RTX PRO 6000 Blackwell Max-Q 96GB $16,499.99 (sold by Newegg): https://www.newegg.com/nvidia-900-5g153-2200-000-rtx-pro-6000-96gb-graphics-card/p/N82E16814132105
- GMKtec EVO-X2 128GB/1TB $3,499.99 sale (regular $3,999.99): https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc?variant=48746069262490
- Used RTX 3060 12GB about $380 (RigPrice going rate): https://rigprice.com/gpu/rtx-3060-12gb/

## Open models you can own
- Kimi K3.1 Pro: open weights, 2.8T total, 104B active, index 47: https://artificialanalysis.ai/models/kimi-k3-1-pro
- Amazon Ergo: 1.1T total, 55B active, December 2026, index 38: https://huggingface.co/Amazon-FMR/Ergo , https://artificialanalysis.ai/leaderboards/models
- Ergo 2-bit GGUF 368 GB (368,112,467,968 bytes); DwarfStar streaming on 128GB machines: Strix Halo 1.02 tok/s: https://github.com/antirez/ds4/tree/ergo
- DeepSeek V4.1 Flash: 16B active, MIT licence, Engram table can stay on SSD, 1-bit on 128GB; index 32 (1017, Max): https://artificialanalysis.ai/leaderboards/models
- Strix Halo 128GB, IQ1_M, Gufo, 24.5 tok/s (one owner): https://llamaperf.com/report/4c8cda33-07b4-446f-b27f-057fdf0e3bc9
- Qwen4 35B A3B: 3B active, index 25 (Xhigh): https://artificialanalysis.ai/leaderboards/models
- Qwen4 35B-A3B on an RTX 3060 12GB with 32GB DDR4, Strata, Unsloth UD-Q4_K_XL, about 90 t/s (one owner, Dec 12): https://llamaperf.com/gpu/rtx-3060-12gb
- Strata 0.2.29 (Qwen4-35B-A3B first in its Models list): https://github.com/Niko1221/Strata

## Viewer comment
- Iu1E3q_kIEc (How Much VRAM Qwen 3.8 27B Really Needs): "I have 12GB rtx 3060 and I've yet to find a single model that is actually worth the electricity it's burning. ANY important question needs to be routed to Claude..."

## Sponsor: unbottled.ai (paid integration; our own tests)
- TEST-LOG: channels/locallyexplains/sponsors/unbottled/capture/TEST-LOG.md (DeepSeek V4.1 Flash 276 GB answer, 0.10 credits; Kimi K3.1 Pro MoE answer, 1.30 credits; API: three models answered 6 Macs, Kimi "at least 6 ... may require more")
- API: OpenAI-compatible base https://unbottled.ai/api/en-GLOBAL/v1; "Any plan, from $8 a month" unlocks it; "Free credits never unlock it"; "Subscribers top up with credit packs from $5": https://unbottled.ai/en-GLOBAL/docs/api
- Credit packs "$5 for 500 credits" (1 credit = 1 cent): https://unbottled.ai/en-GLOBAL/subscription/overview
- Open WebUI accepts OpenAI-compatible connections (not tested by us): https://docs.openwebui.com/
{% endraw %}
