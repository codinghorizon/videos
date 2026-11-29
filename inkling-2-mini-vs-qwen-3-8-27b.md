---
layout: default
title: "Did America Just Catch China In Local AI? (Inkling 2 Mini)"
permalink: /inkling-2-mini-vs-qwen-3-8-27b/
date: 2026-11-29
---

# Did America Just Catch China In Local AI? (Inkling 2 Mini)

{% raw %}
Every figure the narration says or the screen shows, with the page it comes from. All pages read on
2026-11-28/29. Nothing here was run by us: every speed is someone else's published run, named as such.

## The two models

- Inkling 2 Mini, Thinking Machines Lab, released Nov 20, 2026. "a Mixture-of-Experts model with 26.4B
  total parameters, 3.4B active, and 5.4B weight activations per token to account for looping."
  24 layers; the middle 12 (blocks 2 and 3, layers 7-18) run three times; 8 of 128 experts per layer.
  Apache 2.0. ~20GB checkpoint (NVFP4 + MXFP8). Recommends 32GB+ VRAM or an Apple silicon Mac with 32GB+
  (Ollama at launch). Limitations: "not the strongest small model for multi-turn chat or for
  instructions with many constraints"; "more likely than larger models to state incorrect information
  with confidence"; "sometimes became stuck in long reasoning loops... particularly when debugging code";
  "may take destructive actions, such as deleting or overwriting files, without confirmation";
  "Support for looped models in local runtimes is new, and speed varies by runtime and hardware."
  https://thinkingmachines.ai/news/inkling-2-mini/ · https://thinkingmachines.ai/model-card/inkling-2-mini/
  · https://huggingface.co/thinkingmachines/Inkling-2-Mini
- Thinking Machines Lab: San Francisco; co-founded February 2025 by Mira Murati (OpenAI's former CTO).
  https://en.wikipedia.org/wiki/Thinking_Machines_Lab
- Qwen3.8 27B, Alibaba, released August 2026, dense 27B, Apache 2.0.
  https://artificialanalysis.ai/models/qwen3-8-27b

## Scores (Artificial Analysis and the maker's table)

- AA Index (v5.0): Inkling 2 Mini 20.1, Qwen3.8-27B 20.1 (Thinking Machines' table; AA's pages show 20 and 20).
- Qwen settings on AA: xhigh 20, medium 18, low 16, non-reasoning 10. Inkling listed with one score, 20.
- Time to first answer token: Qwen xhigh 114.93s (Alibaba API), Inkling 24.27s (Thinking Machines API).
  Derived: 114.93 / 24.27 = 4.74 ("almost five times").
- Time per index task: Inkling 15.3 min, Qwen xhigh 29.7 min. Derived: 29.7 / 15.3 = 1.94.
- Cost per index task: Inkling $0.59, Qwen xhigh $3.53. Derived: 3.53 / 0.59 = 5.98.
- Output tokens to run the index: Inkling 161M, Qwen xhigh 128M. Derived: 161 / 128 = 1.258 (26% more).
- Output speed: Inkling 166 tok/s (Thinking Machines API), Qwen 62 tok/s (Alibaba API). 166 / 62 = 2.68.
  https://artificialanalysis.ai/models/inkling-2-mini · https://artificialanalysis.ai/models/qwen3-8-27b
- Thinking Machines' own table (maker's numbers), Inkling vs Qwen3.8-27B: SWE-bench Verified 79.2% vs
  77.8%; DeepSWE v1.1 48.2% vs 42.2%; BrowseComp 79.0% vs 61.6%; LongBench v2 66.9% vs 52.3%;
  GDPVal-AA v2.1 1319 vs 1427; AA-Omniscience non-hallucination rate 63.4% vs 71.4%; Destructive actions
  (internal, lower is better) 10.2% vs 35.2%. https://thinkingmachines.ai/news/inkling-2-mini/

## Memory

- Unsloth GGUFs: Inkling-2-Mini-UD-Q4_K_M.gguf 16,610,544,608 bytes (16.61GB); Qwen3.8-27B-UD-Q4_K_M.gguf
  16,564,259,744 bytes (16.56GB). Derived gap 46,284,864 bytes (46 MB).
  https://huggingface.co/unsloth/Inkling-2-Mini-GGUF · https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- Active weights: 27 / 3.4 = 7.94 ("almost eight times less"); 27 / 5.4 = 5.0.

## Speeds at home (other people's runs)

- llamaperf plain-run 4-bit medians, RTX 3090: Inkling 2 Mini 52.5 tok/s (2 runs, llama.cpp: 51.0 and
  54.0); Qwen3.8 27B 38.4 tok/s (7 runs). 52.5 / 38.4 = 1.367 (37% faster).
  https://llamaperf.com/gpu/rtx-3090 · https://llamaperf.com/model/inkling-2-mini · https://llamaperf.com/model/qwen3-8-27b
- RTX 5090 plain-run medians: Inkling 88.0, Qwen3.8 27B 80.0. Same pages.
- Mac mini M6 24GB, llama.cpp b12600, IQ3_XXS (11.75GB): tg128 33.62 tok/s (user audenvenn).
  https://huggingface.co/unsloth/Inkling-2-Mini-GGUF/discussions/7
- (Cut after red-team: the RTX 4090 "30% slower" remark is ambiguous (follows a DSpark sentence); the
  M1 Max "20 tok/s" Hacker News line is not on the thread.)
- Qwen3.8 125B Flash-Next on RTX 5070 12GB, Strata, IQ3_S, 64GB system RAM: 53.0 tok/s (Oct 5, 2026).
  Supports "one owner ran the 125B Qwen Flash Next on a 12GB card with system memory helping".
  https://llamaperf.com/report/4b6f8aee-f836-4c96-a6bb-2292d150ff88
- Qwen MTP on 5090: 242.6 / 80.0 plain median = 3.03 ("about three times").
- Qwen3.8 27B on RTX 5060 Ti 16GB: median 28.8 tok/s from 2 plain runs (IQ3_S 28.5, UD-IQ3_XXS 29.2),
  whole model on the GPU, no speculative decoding. https://llamaperf.com/model/qwen3-8/rtx-5060-ti-16gb
- Qwen3.8 27B on RTX 3060 12GB: 40.0 tok/s, custom file (W2 body, IQ3 head; "under three bits"),
  Beellama, Dflash2 speculative decoding. https://llamaperf.com/report/1a3bd164-0d36-4d07-80d6-f3e0575f3fc3
- Inkling 2 Mini on RTX 3060 12GB: 45.27 tok/s, Betelgeuse v0.7.0 on the NVFP4 checkpoint, part in
  system RAM, no speculative decoding. https://llamaperf.com/report/ca4be2da-f4ec-4bb8-935b-5ab02f1d962a

## Strata (checked 2026-11-28/29)

- Inkling support added in Strata 0.2.19 (22 Nov 2026); latest release 0.2.23 (27 Nov 2026).
  https://github.com/Niko1221/Strata/releases
- 0.2.21 notes: "RTX 4090 after a 32K prompt: 92 instead of 29 tok/s (UD-Q4_K_XL)"; "RTX 5070 12 GB,
  SQ-10: 68 tok/s (was 12.5)". SQ-10 file 10.47GB, "fits 100% in VRAM on 12 GiB cards".
- 0.2.19 notes: "up to 250.3 tok/s solo on RTX 5090".
- Strata Inkling engine (strata-ink2), PR #6520 by baptisterajaut: RTX 3090, every expert on the card,
  91 tok/s on a 257-token prompt, no DSpark; 3090 limited to 8GB with CPU experts 60-66 tok/s; PCIe
  offload at 8GB without --cpu-threads 28.6 tok/s. Comment by Norhiro (23 Nov): RTX 5060 Ti 16GB,
  --cpu-threads 5, IQ4_NL, 86% of experts on the card: 56.3 / 58.7 / 58.6 tok/s, tokens divided by the
  whole request time. https://github.com/Niko1221/Strata/pull/6520
- Derived: 91 / 52.5 = 1.73; 91 / 38.4 = 2.37; 92 / 29 = 3.17; 56.3 / 28.8 = 1.95 ("almost twice");
  60 / 28.6 = 2.10 ("more than doubles").
- Qwen3.8 27B on RTX 5090 with MTP: 242.6 tok/s, Shifter, SQ4 GGUF, 7,680 ctx, single-request MTP3.
  https://llamaperf.com/model/qwen3-8-27b (report a7b40abb-787e-4562-a8af-d884fcbadcac)

## Prices and derived money figures

See PRICES.md (every listing read 2026-11-29).

### Not checked
- The AA index score is shown as 20 on Artificial Analysis's own pages; 20.1 comes from Thinking
  Machines' table (and OpenRouter's AA data). Both models show the same figure either way.
- Hosted speeds and first-token times come from two different companies' APIs.
- The RTX 5060 Ti Inkling run is one owner's, counted over whole requests, and ran a PR build of Strata's engine.
- PR #6520 is still open (unmerged) on 2026-11-29: the 91 tok/s 3090 and 5060 Ti runs are on that
  build, and the script says so. The 5070 68 tok/s and 4090 92 vs 29 are from shipped release 0.2.21.
- RigPrice's used 3090 figure is a tracker going rate (page updated 2026-11-20), not a sale price.
- Newegg $799.99 / $899.99 are Black Friday prices ("this week" in the script).
{% endraw %}
