---
layout: default
title: "The Biggest Lie About Local AI"
permalink: /biggest-lie-about-local-ai/
date: 2026-11-30
---

# The Biggest Lie About Local AI

{% raw %}
Every page read on 2026-11-29 unless stated. The test chapters come from our own run on this
channel's RTX 3060 12GB (raw replies, scores and timings in test/; see "Our test" below).

## The chart: three models scored level

- Artificial Analysis Intelligence Index v5.0.2: Nanbeige4.3-33B 20, Qwen3.8 27B (Xhigh) 20 (xhigh 20,
  medium 18, low 16, non-reasoning 10), Inkling 2 Mini 20, K2 Horizon MoVA 36B A4B 14.
  https://artificialanalysis.ai/models/nanbeige4-3-33b · https://artificialanalysis.ai/models/qwen3-8-27b
  · https://artificialanalysis.ai/models/inkling-2-mini · https://artificialanalysis.ai/models/k2-horizon-mova-36b-a4b
- AA "Small Open Source AI Models (4B-40B)" page ranks by Progress Index v1: 1. Inkling 2 Mini 300,
  2. Nanbeige4.3-33B 299, 3. Qwen3.8 27B (Xhigh) 298, ... 6. K2 Horizon MoVA 36B A4B 275.
  https://artificialanalysis.ai/models/open-source/small
- Release dates (AA FAQ): Qwen3.8 27B August 14, 2026; Nanbeige4.3-33B October 25, 2026; Inkling 2 Mini
  November 20, 2026. All Apache 2.0.

## Vendors choosing what to publish

- Nanbeige4.3-33B model card: compares against Qwen3.8-27B, Muse-Glimmer-30B and Gemma4-31B, "All models
  are evaluated at their highest thinking effort. For each benchmark, we use the same inference
  hyperparameters and harness across models" (the Qwen numbers are Nanbeige's own runs). 20 rows:
  Nanbeige ahead of Qwen3.8-27B on 18; Qwen ahead on SWE-Bench Pro (61.7 vs 60.3) and GDPval (86.4 vs
  84.8). Examples: Terminal-Bench 4 23.8 vs 6.3; DeepSWE 65.5 vs 42.5; GPQA Diamond 89.5 vs 89.2; AIME
  2026 95.2 vs 94.5. https://huggingface.co/Nanbeige/Nanbeige4.3-33B
- Derived: 23.8 / 6.3 = 3.78 ("almost four times" on Terminal-Bench 4, on Nanbeige's own run of Qwen).
- One owner's check (user shoo99, HF discussion #32, "opened Oct 29"): Allganize RAG-Evaluation-Dataset-KO,
  299 scorable questions over Korean public-sector PDFs, bartowski Q4_K_S GGUF, Ollama, RTX 3090, same
  top-5 pages and instruction for every model. Temp 0: Qwen3.8-27B thinking 77.3%, Nanbeige thinking
  66.2%. Follow-up at each card's sampling settings: Qwen 77.3 -> 77.9 with thinking; Nanbeige 66.2 ->
  70.6 (temp 0.6, bigger token cap). https://huggingface.co/Nanbeige/Nanbeige4.3-33B/discussions/32
- The Leaderboard Illusion (Cohere Labs and others, arXiv 2504.20879): "undisclosed private testing
  practices benefit a handful of providers who are able to test multiple variants before public release
  and retract scores if desired"; "we identify 27 private LLM variants tested by Meta in the lead-up to
  the Llama-4 release"; Google 19.2% and OpenAI 20.4% of all arena data; "a combined 83 open-weight
  models have only received an estimated 29.7%". https://arxiv.org/abs/2504.20879

## Tuning for the test

- TechCrunch, April 6, 2025: Meta's LM Arena testing used "Llama 4 Maverick optimized for
  conversationality", an "experimental chat version", ranked second on LM Arena; the deployed version
  "differs from the version that's widely available to developers".
  https://techcrunch.com/2025/04/06/metas-benchmarks-for-its-new-ai-models-are-a-bit-misleading/

## Contamination

- OpenAI, February 23, 2026, "Why SWE-bench Verified no longer measures frontier coding capabilities":
  audit of 138 problems o3 did not consistently solve over 64 runs; "at least 59.4% of the audited problems
  have flawed test cases that reject functionally correct submissions"; "all frontier models we tested were
  able to reproduce the original, human-written bug fix used as the ground-truth reference, known as the
  gold patch"; "we have stopped reporting SWE-bench Verified scores, and we recommend that other model
  developers do so too". https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
- Derived: 59.4% of 138 = 82 problems.
- Qwen3.8-27B's own maker-table figure: SWE-bench Verified 77.8% (Thinking Machines' Inkling table).
  https://thinkingmachines.ai/news/inkling-2-mini/
- GSM1k (Scale AI, arXiv 2405.00332): 1,250 fresh grade-school maths problems in GSM8K's style;
  "accuracy drops of up to 8%", "several families of models showing evidence of systematic overfitting
  across almost all model sizes"; body names "the Phi and Mistral families"; Phi-2 "has a 6% drop";
  "many models, especially those on the frontier, show minimal signs of overfitting".
  https://arxiv.org/abs/2405.00332

## Arena: long, confident answers

- LMSYS, "Does style matter?" (Aug 29, 2024): "We controlled for the effect of length and markdown, and
  indeed, the ranking changed"; "length was the dominant style factor"; GPT-4o-mini 6 -> 11 and
  Grok-2-mini 6 -> 18 with both controls; Claude 3 Opus 16 -> 10.
  https://lmsys.org/blog/2024-08-28-style-control/

## Precision: the copy that was scored vs the copy at home

- Full checkpoints: Qwen/Qwen3.8-27B 55.56GB safetensors; Nanbeige/Nanbeige4.3-33B 66.24GB;
  thinkingmachines/Inkling-2-Mini 20.16GB (NVFP4 + MXFP8). Hugging Face file listings.
- 12GB-card files used in our test: Qwen3.8-27B-UD-IQ3_XXS 10.93GB (unsloth), Inkling-2-Mini-UD-IQ3_XXS
  11.66GB (unsloth), Nanbeige4.3-33B-IQ2_S 11.15GB (bartowski); the Q4_K_M files are 16.56GB, 16.61GB and
  20.79GB and don't fit a 12GB card. https://huggingface.co/unsloth/Qwen3.8-27B-GGUF ·
  https://huggingface.co/unsloth/Inkling-2-Mini-GGUF · https://huggingface.co/bartowski/Nanbeige_Nanbeige4.3-33B-GGUF
- Derived: 10.93 / 55.56 = 19.7% (a fifth); 11.15 / 66.24 = 16.8% (a sixth).
- "Quantization Hurts Reasoning?" (arXiv 2504.04823): "while lossless quantization can be achieved with
  W8A8 or W4A16 quantization, lower bit-widths introduce significant accuracy risks."
  https://arxiv.org/abs/2504.04823
- Artificial Analysis measures each model through an API (Qwen: Alibaba's; Inkling: Thinking Machines').
  https://artificialanalysis.ai/models/qwen3-8-27b · https://artificialanalysis.ai/models/inkling-2-mini

## Strata (checked 2026-11-29)

- Strata 0.2.23, 27 Nov 2026 (latest). 0.2.21 (24 Nov): "RTX 5070 12 GB, SQ-10: 68 instead of 12.5 tok/s"
  (Inkling 2 Mini); "RTX 3060 Ti 8 GB, SQ-10: 43 instead of 11 tok/s". 0.2.20: runs Unsloth
  Inkling GGUFs directly, including UD-IQ3_XXS. https://github.com/Niko1221/Strata/releases

## Prices

- Used RTX 3060 12GB: $380 going rate, cheapest screened $350 (RigPrice, updated 2026-11-20, read
  2026-11-29). https://rigprice.com/gpu/rtx-3060-12gb/
- P104-100 8GB mining card: $42.79 (cheapest live eBay listing, Manli, EUR 38.99, read 2026-11-29 by the
  sibling build qwen-3-8-27b-45-dollar-pc). https://www.ebay.com/itm/880067467979
- mambiux/p104-coding-agent-inference README: P104-100 8GB, "Bonsai 2 27B (PTQ1_0 ternary)", PrismML
  llama.cpp fork; results row "Decode, single token | 17.8 | 29.2" (Day 1, stock fork vs served build).
  The bench file calls the trunk a "ternary 1.75 bpw Qwen3.8-27B hybrid".
  https://github.com/mambiux/p104-coding-agent-inference
- Owner's brief: "$25-45 mining card runs Qwen 3.8 27B at about 18 tok/s". Holds as $42.79 and 17.8 tok/s,
  but the model is Bonsai 2 27B, a ternary build on Qwen3.8 27B, not Qwen's own file; said that way.

## Viewer question

- VIEWER-COMMENT: LBDwzjAy948 "it has got good benchmarks, and it easily fits in 12gb" (under "Local AI:
  Best Models On 12GB VRAM").

## Our test (run 2026-11-29, 20:28-22:42, raw logs in test/)

- Machine: RTX 3060 12GB (Vulkan0, 12108 MiB), Ryzen 5 5600X, 32GB RAM, desktop running (1.4-3.7GB VRAM
  in use by Windows apps). llama.cpp b12846 llama-server, Vulkan build. Args in test/*.json server_args:
  -c 24576 -fa on -ctk q8_0 -ctv q8_0 -dev Vulkan0, no -ngl (llama.cpp's fit picks the GPU layers).
- Sampling: temperature 0.6, top_p 0.95, top_k 20, seed 42; max_tokens 8192 (thinking + answer); one
  run per job; scored by test/harness/tasks.py (answers written before any run).
- Files: Inkling-2-Mini-UD-IQ3_XXS (11.66GB), Qwen3.8-27B-UD-IQ3_XXS (10.93GB), Nanbeige4.3-33B-IQ2_S
  (11.15GB).
- Fit after the run (test/fit-params.txt, same args): Inkling -ngl -1 (all layers), Qwen -ngl 59 of 65
  blocks, Nanbeige -ngl 41 of 52 blocks: Qwen and Nanbeige partly on the CPU.
- Scores (bug /10, summary /10, instructions /10, facts /6 = /36):
  Inkling 10, 10, 10, 3 = 33. Qwen 0, 10, 10, 3 = 23. Nanbeige 0, 10, 9, 3 = 22.
- Bug: Inkling passed 10/10 in 237.0 s (1,332 tokens). Qwen finish "length" at 8,192 completion tokens,
  1,458.5 s (24.3 min), no code. Nanbeige finish "length" at 8,192, 2,545.7 s (42.4 min), no code.
- Summary (7,104-word Wikipedia article, <=150 words, 10 facts): Inkling 129 words, Qwen 148, Nanbeige 145,
  all 10/10. Nanbeige took 1,255.2 s (20.9 min).
- Instructions: total 18810 pence right for all three; Nanbeige wrote "lena ortiza" for "lena ortiz" (9/10).
- Facts: all three answered "I don't know" to all three questions (1 point each = 3/6). Inkling's reply on Q2:
  "I don't have reliable information about an open-weights model called 'Inkling 2 Mini'".
- Generation speeds (tok/s per job): Inkling 6.73, 7.64, 7.61, 6.23; Qwen 5.63, 5.36, 6.30, 6.06;
  Nanbeige 3.22, 3.03, 3.88, 3.12.
- Scorer fixes after the run (rescored from the saved replies by test/harness/rescore.py, logged in each
  job's "rescored_from"): curly apostrophes in "I don’t know" were not matched as unsure (0/6 -> 3/6 for
  all three); the attendance fact accepted only "7 million", and the article's figure is 6,810,966
  (Inkling and Qwen 9/10 -> 10/10 on the summary). results-all.out holds the pre-fix lines.
- Derived: 8,192 tokens / 68 tok/s = 120 s (about two minutes).
{% endraw %}
