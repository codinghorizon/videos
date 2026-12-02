---
layout: default
title: "Local AI Just Changed Forever"
permalink: /local-ai-just-changed-forever/
date: 2026-12-02
---

# Local AI Just Changed Forever

{% raw %}
Every figure read on 2 Dec 2026. Prices are in PRICES.md. Every unmarked score in Amazon's launch
table is Amazon's own run; AutomationBench-AA is taken from Artificial Analysis's independent
leaderboard, and the AI SWE tasks are private.

## Amazon's free AI beat Claude Opus on DeepSWE
- Amazon launch post, comparison table: DeepSWE Ergo 74.2, Kimi K3.1 Pro 77.9, Claude Fable 5.2 75.2, Claude Opus 5.5 71.3, GPT-6 Astra 71.2, GPT-5.5 69.2, Claude Opus 4.8 60.1, Nemotron 3 Ultra 3.7. AutomationBench-AA (independently run): Ergo 70.0, Fable 5.2 76.4, Kimi 73.3, Opus 5.5 69.5, GPT-6 Astra 68.5. https://www.aboutamazon.com/amazon-ergo
- Ergo released 1 Dec 2026 (launch post; TechCrunch "Amazon releases its first open-weight model"). https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- GPT-6 Astra released 3 Sep 2026. https://artificialanalysis.ai/models/gpt-6-astra

## Why Amazon gave Ergo away
- StockAnalysis citing CNBC: Peter DeSantis, who leads Amazon's AGI group: customers want American open-weight models "given all the uncertainty around security and regulation and supply chain access"; Ergo is "the company's first open-weight model developed in-house". https://stockanalysis.com/news/amazon-ergo-open-weight-ai-model/
- Artificial Analysis Intelligence Index (open models): Kimi K3.1 Pro 47, Ergo 38, Tencent Hy4 35, DeepSeek V4.1 Flash 32, GLM-5.3 32, Inkling 2 Small 31 (Thinking Machines), Nemotron 3 Ultra 12. https://artificialanalysis.ai/models/kimi-k3-1-pro · https://artificialanalysis.ai/models/amazon-ergo · https://artificialanalysis.ai/models/tencent-hy4 · https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017 · https://artificialanalysis.ai/models/glm-5-3 · https://artificialanalysis.ai/models/inkling-2-small · https://artificialanalysis.ai/models/nemotron-3-ultra-550b-a55b
- Served on Trainium3 on Bedrock (launch post, TechCrunch).

## What Amazon actually gave away
- Model card: 1.1T total, 55B active, 1M context, text only, always reasons; "First-attempt accuracy: Trails the strongest closed models"; focused on coding and agentic work, expect lower scores on general knowledge and science. https://huggingface.co/Amazon-FMR/Ergo
- Licence: free grant; keep the licence with copies (section 1); Model as a Service businesses over US$20,000,000 revenue need a separate agreement (section 3); acceptable use policy (Exhibit A). https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
- Launch post: works with Claude Code, Codex, OpenCode and Kiro. Bedrock model card: Claude Code needs a LiteLLM proxy; Global CRIS $1.00 in / $3.00 out per million tokens (US route $1.10 / $3.30). https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html

## The private test where Claude still wins
- Amazon AI SWE (held-out tasks from Amazon's businesses, retail to chip design, "most objective measure"): Opus 5.5 85.3, GPT-6 Astra 80.8, Fable 5.2 78.7, Ergo 65.4, Kimi 58.6, GPT-5.5 55.3, Opus 4.8 40.8. https://www.aboutamazon.com/amazon-ergo
- Release dates: GPT-5.5 23 Apr 2026, Claude Opus 4.8 28 May 2026, Claude Opus 5.5 22 Sep 2026. https://artificialanalysis.ai/models/gpt-5-5 · https://artificialanalysis.ai/models/claude-opus-4-8 · https://artificialanalysis.ai/models/claude-opus-5-5
- Our earlier video (23 Nov 2026): the best model a used graphics card runs sat about 18 months behind Claude. https://youtu.be/MXze8s-7C7M

## Ergo vs Kimi, DeepSeek and Qwen
- Amazon's table: Kimi K3.1 Pro beats Ergo on 8 of 12 rows, including DeepSWE 77.9 and Terminal-Bench 4.0 63.3 vs 46.2. AI SWE time and cost per task: Ergo 14.3 min, $1.41; Kimi 21.7 min, $1.58. https://www.aboutamazon.com/amazon-ergo
- Artificial Analysis: DeepSeek V4.1 Flash 32, Qwen3.8-Flash-Next 28. https://artificialanalysis.ai/models/qwen3-8-flash-next

## Ergo vs Claude, GPT and Gemini
- Artificial Analysis Intelligence Index: Claude Fable 5.2 65, GPT-6.2 Astra 62, Gemini 4 Neon 62, Claude Opus 5.5 59, Ergo 38, Claude Haiku 5.5 37. https://artificialanalysis.ai/models/claude-fable-5-2 · https://artificialanalysis.ai/models/gpt-6-2-astra · https://artificialanalysis.ai/models/gemini-4-neon · https://artificialanalysis.ai/models/claude-haiku-5-5
- Our maths: 38 / 59 = 64%; 38 / 65 = 58%.
- Terminal-Bench Science: Ergo 21.3, GPT-6 Astra 67.9 (Amazon's table).

## Has free AI caught the paid models?
- Our Claude video (23 Nov 2026): Kimi K3.1 Pro 46 against Fable 5.2 65 on the same index. Today Kimi 47, Fable 65.
- Viewer comment under our tier list video (https://youtu.be/wobPalPV3uY): "The problem with all these models is they are only okay at coding."

## What Ergo costs against Claude and ChatGPT
- API prices per million tokens: Ergo $1/$3 (Bedrock), Claude Opus 5.5 $4/$20 (https://claude.com/pricing), GPT-6.2 Astra $8/$40 (https://developers.openai.com/api/docs/pricing).
- Artificial Analysis: output tokens used on the index Ergo 171M (typical 107M); cost to run per index task Ergo $1.67, Opus 5.5 $10.04, Fable 5.2 $26.54, Haiku 5.5 $0.41; output speed on Bedrock 277 tok/s, Opus 5.5 115. Amazon claims over 400 tok/s.
- Our maths: cents per index point Ergo 1.67/38 = 4.4c, Opus 10.04/59 = 17.0c, Fable 26.54/65 = 40.8c; 17.0 / 4.4 = 3.9x.

## What your twenty dollars buys now
- Claude plans: Pro $20, Max $100, Ultra $200 a month. https://claude.com/pricing
- Our maths: $20 / $1.41 = 14 tasks; 10M output tokens = $200 on Opus, $30 on Ergo; per index task 1.67 / 10.04 = one sixth.

## Can you run Ergo at home?
- Full Ergo download 626 GB (Hugging Face file sums). https://huggingface.co/Amazon-FMR/Ergo
- Mac Studio M5 Ultra with 512GB: $22,299 (apple.com configurator, PRICES.md). https://www.apple.com/shop/buy-mac/mac-studio
- antirez 2-bit GGUF 368 GB. https://huggingface.co/antirez/ergo-gguf
- llama.cpp Ergo support merged 2 Dec 2026. https://github.com/ggml-org/llama.cpp/pull/33485
- DwarfStar ergo branch: 1.66 tok/s decode on a 128GB M5 Max, streamed from SSD, after a one-token prompt. https://github.com/antirez/ds4/tree/ergo
- Strata model list (no Ergo on 2 Dec 2026). https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md

## Who should switch from Claude to Ergo
- Our Claude video's single-card pick: Qwen3.6 35B-A3B. https://youtu.be/MXze8s-7C7M
{% endraw %}
