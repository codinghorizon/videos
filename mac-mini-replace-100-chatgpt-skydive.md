---
layout: default
title: "Can a Mac Mini Replace Your $100 ChatGPT Subscription?"
permalink: /mac-mini-replace-100-chatgpt-skydive/
date: 2026-12-17
---

# Can a Mac Mini Replace Your $100 ChatGPT Subscription?

{% raw %}
Pages read on 16 December 2026. Prices and their sums are in PRICES.md. Every speed, score and job result is
a figure its own author published; none is ours. "Our maths" marks arithmetic on published figures.

## OpenAI's Skydive vs a free AI agent on your own Mac
- Skydive, announced 14 December 2026, inside the ChatGPT app for Mac: https://openai.com/index/meet-skydive/
- Pro starts at $100 a month: https://learn.chatgpt.com/docs/pricing

## What Skydive does on the $100 ChatGPT Pro plan
- macOS 26 or later; Pro, and Business Premium seats; not Plus or Business Standard; personal plans in the EEA, UK and Switzerland left out for now; Windows later, no date: https://help.openai.com/en/articles/20001745
- A first time Illustrator user drew a clock in OpenAI's demo, and an email was composed live in Gmail: https://www.pcworld.com/article/3313128/chatgpts-new-skydive-voice-controls-chew-through-a-weeks-usage-in-hours.html
- Alex Grankin: 7.4 clicks a second by hand, 22.8 by Skydive: https://theaibridges.substack.com/p/chatgpt-skydive-tested-on-mac

## Skydive's 5 hours a week work out at $4.62 each
- About 5, 10 and 25 hours a week on the $100, $200 and $500 plans if the whole allowance goes on Skydive; background listening counts; it pauses at half the allowance: https://help.openai.com/en/articles/20001745
- 100 / (5 x 52 / 12) = $4.62 an hour; 24 x 7 = 168 hours in a week (our maths)

## Hermes Agent and Qwen 4 35B cost nothing to run on a Mac
- Hermes Agent by Nous Research, open source: https://github.com/NousResearch/hermes-agent
- Qwen4-35B-A3B, Apache 2.0, takes images: https://huggingface.co/Qwen/Qwen4-35B-A3B , https://unsloth.ai/docs/models/qwen4

## Files, research and email: the Mac Mini does these for free
- Grankin, MacBook Pro M5 Max: eight invoices renamed, filed and totalled, saved as a skill, three more in a new chat, three booking tools in just over a minute: https://theaibridges.substack.com/p/hermes-agent-10-qwen-4-how-to-set
- Mac Mini M6 32GB owner, Qwen 4 in Ollama for work PDFs and rewriting emails, Claude for long code files: https://llamaperf.com/mac/m6/reports
- Skydive pauses for a few seconds before it sends: https://help.openai.com/en/articles/20001745

## Hermes runs jobs at 7am while you're asleep
- Weekday 7am news briefing, five stories with links: https://theaibridges.substack.com/p/hermes-agent-10-qwen-4-how-to-set

## Can Hermes Agent control your Mac's screen?
- Documented: click, type, scroll and drag on macOS in the background, with local vision models: https://hermes-agent.nousresearch.com/docs/user-guide/features/computer-use
- The Mac desktop app refuses the helper signed by Nous. Reported on 1.0, 1.0.3 and 1.0.4: https://github.com/NousResearch/hermes-agent/issues/167160 ; on 1.0.5: https://github.com/NousResearch/hermes-agent/issues/171280
- Checked again on 17 December 2026: 1.0.6 does not list a fix, and the three written fixes are still open: https://github.com/NousResearch/hermes-agent/pull/167636
- Fixes open and not merged at 23:15 UTC on 16 December: https://github.com/NousResearch/hermes-agent/pull/167636 , https://github.com/NousResearch/hermes-agent/pull/162779 , https://github.com/NousResearch/hermes-agent/pull/169863
- Version 1.0.6 came out at 23:03 UTC on 16 December; its list of accepted signers still leaves Nous out: https://github.com/NousResearch/hermes-agent/blob/v1.0.6/tools/computer_use/cua_backend_daemon.py

## Hermes has a voice mode, but it isn't Skydive
- Voice in the desktop app, "hey Hermes", speech to text on your own machine with no key, outside live voice services with one: https://hermes-agent.nousresearch.com/docs/user-guide/features/voice-mode

## Is the $899 Mac Mini with 16GB enough?
- Viewer question, "Should I buy mac mini m6?", under https://youtu.be/HRLhJjaCu-E
- MacDuty, Mac Mini M6 16GB, 2 bit: about 40 tok/s, 17,318 tokens read in 102 seconds: https://macduty.com/guides/qwen4-35b-a3b-on-mac-mini-m6-16gb
- Hermes local models: nothing under 4 bits, at least 64K of context: https://hermes-agent.nousresearch.com/docs/user-guide/local-models
- Strata: Apple chips from M1, smallest Qwen 4 pack 11.49GB: https://github.com/Niko1221/Strata
- 899 / 100 = 9 months (our maths)

## Mac Mini M6: 24GB or 32GB for a local AI agent?
- 24GB with 512GB and 32GB with 256GB, both $1,299: https://www.apple.com/shop/buy-mac/mac-mini
- MacDuty on 24GB (an M5 Pro Mini): 4 bit, 8K of context at the Mac's normal settings: https://macduty.com/guides/qwen4-35b-a3b-on-mac-mini-m5-pro
- Mac Mini M6 32GB owners: Splash with a 4 bit Qwen 4 at about 50 tok/s writing and 997 reading; a 6 bit build with pi, 37 tasks, 35 first time and 2 on a retry: https://llamaperf.com/mac/m6/reports
- 17,318 / 102 = 170 tok/s; 997 / 170 = 5.9x (our maths)
- UD-Q4_K_M download 35.2GB: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Memory drawn to scale: MacDuty's 4 bit build is 20.5GB for the model plus an 11.5GB lookup table, so the model is drawn at 20.5GB: https://macduty.com/guides/qwen4-35b-a3b-on-mac-mini-m5-pro

## Is the Mac Mini M5 Pro worth $2,499?
- ModelFit, Mac Mini M5 Pro 48GB, Splash: 122.5 tok/s with about 61K tokens loaded: https://modelfit.io/blog/mac-mini-48gb-local-llm-benchmark-qwen4-moe-vs-dense/
- 122.5 / 50 = 2.45x; 2,499 - 1,299 = $1,200 (our maths)

## A $1,299 Mac Mini pays for itself in 13 months
- Maximum power 155W: https://www.apple.com/mac-mini/specs ; 18.17 cents a kWh, US average home price: https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a
- 0.155 x 4 x 365 x 0.1817 = $41.12 a year; 1,299 / (100 - 3.43) = 13.45 months with power; 2,400 - 1,299 - 82.24 = $1,018.76 (our maths)
- Qwen 4 35B-A3B, cheapest host $0.024 in and $0.144 out a million: https://openrouter.ai/qwen/qwen4-35b-a3b ; 100M in and 1M out = $2.54; 100 tokens is about 75 words (our maths)
- FrontierCode: 49.0 against 16.1: https://artificialanalysis.ai/evaluations/frontiercode-2-0

## Is it safe to let an AI control your Mac?
- 18 red teamers, about 400 hours, 31 findings; 24 retested, 6 reproduced, 2 partly; not representative of normal use: https://deploymentsafety.openai.com/gpt-6-1-terra/skydive
- Esc twice stops Skydive; moving the mouse can pause it while some actions may continue: https://help.openai.com/en/articles/20001745
- Hermes approvals: manual, smart (the default) and off, also called yolo: https://hermes-agent.nousresearch.com/docs/user-guide/security

## How to set up Hermes Agent on a Mac Mini
- Settings, Providers, Local models, Install runtime: https://hermes-agent.nousresearch.com/docs/user-guide/local-models
- strata connect: https://github.com/Niko1221/Strata

## Who should pay for Skydive, and who should buy the Mac Mini
- Every figure here is sourced above.

## Not checked
- The Mac Mini M6 32GB speeds are two owners' own reports, with no raw logs linked.
- Nothing here was run by us: not Skydive, Hermes Agent, Qwen 4 or any of the Mac Minis.
- The Hermes invoice and briefing jobs ran on a MacBook Pro M5 Max, not a Mac Mini.
- No published score was found for Qwen 4 35B-A3B controlling a desktop.
- MacDuty's 24GB run was on an M5 Pro Mac Mini, not the M6 with the same memory.
{% endraw %}
