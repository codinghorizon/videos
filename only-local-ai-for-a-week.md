---
layout: default
title: "What If You Used Only Local AI For A Week?"
permalink: /only-local-ai-for-a-week/
date: 2026-11-30
---

# What If You Used Only Local AI For A Week?

{% raw %}
Every timing and output in this video comes from our own runs on one PC on 2026-11-30 (raw logs in TEST-LOG/, summary in TEST-LOG/FINDINGS.md). It is a week's worth of jobs run back to back, not seven days of living with it. The PC was running other jobs at times.

## The machine and the models
- Machine: RTX 3060 12GB, Ryzen 5 5600X, 32GB RAM, Windows 11 + WSL2.
- Gemma 4 26B A4B, unsloth UD-Q4_K_XL GGUF: 25.2B total, 3.8B active parameters, 262,144-token maximum context. https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF
- llama.cpp build b12849 (Linux CUDA 12.8, in WSL). https://github.com/ggml-org/llama.cpp
  - Our run: 413.83 tok/s reading (4,574-token prompt), 27.72 tok/s writing; experts in system RAM, a 4,500 MiB expert cache on the card, 65,536-token window.
- Strata 0.2.23 with Inkling 2 Mini SQ-10. https://github.com/Niko1221/Strata
  - Our run at 16K context: 511.5 tok/s reading (4,348-token prompt); Strata placed 1,985 experts on the card and 1,087 in system RAM at load.
- Z-Image Turbo (Q4_K GGUF) through diffusers 0.36.0. https://huggingface.co/Tongyi-MAI/Z-Image-Turbo
- faster-whisper small.en. https://github.com/SYSTRAN/faster-whisper
- Qwen3-TTS 12Hz 1.7B CustomVoice. Its page says the model can stream; our loop made each clip whole before playing it. https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice

## Monday: email (TEST-LOG/mon-gemma, mon-inkling)
- 10 test messages we wrote (TEST-LOG/inputs/inbox.txt), including a $1.99 parcel scam and a spam offer.
- Gemma: 318.8 s total (inbox 267.2 s, 6,321 tokens; landlord 51.6 s). Flagged the scam and spam. Filed the weekend-deadline message under "can wait"; wrote two landlord options (54 words each) where one was asked for.
- Inkling on Strata: 191.0 s; wrote 2,216 tokens; missed the scam; left one message out.

## Tuesday: research (TEST-LOG/tue-gemma, tue-inkling)
- Gemma: 224.0 s, 4 searches, 0 pages opened, 6 sources cited. Said 25D is still active: wrong.
- IRS: 25C not allowed for property placed in service after Dec 31, 2025; 25D not allowed for expenditures after Dec 31, 2025. https://www.irs.gov/newsroom/faqs-for-modification-of-sections-25c-25d-25e-30c-30d-45l-45w-and-179d-under-public-law-119-21-139-stat-72-july-4-2025-commonly-known-as-the-one-big-beautiful-bill-act-obbb and https://www.everycrsreport.com/reports/IN12611.html
- Inkling on Strata: 117.4 s, 3 pages opened (a 4th returned HTTP 403), both credits right, 2 sources listed but never opened.

## Wednesday: code (TEST-LOG/wed-gemma)
- 5 planted bugs in TEST-LOG/inputs/expenses.py; all fixed; the requested monthly_report written with 6 new checks; "all tests passed". 374.3 s.

## Thursday: documents (TEST-LOG/thu-gemma-attempt1, thu-gemma, thu17-gemma)
- IRS Publication 501 (2025), 31 pages, 58,003 tokens. https://www.irs.gov/pub/irs-pdf/p501.pdf
- Attempt 1: card full, 2.21 tok/s, no answer after about 20.5 minutes; stopped.
- Attempt 2: 186.7 s; read at 517.6 tok/s; 5 of 5 answers right with pages ($15,750 standard deduction, Table 6, p25); declined to invent a 2026 figure.
- IRS Publication 17 (2025), 142 pages, 342,361 tokens: refused in 0.77 s. 342,361 - 262,144 = 80,217 tokens over Gemma's own maximum. https://www.irs.gov/pub/irs-pdf/p17.pdf

## Friday: planning (TEST-LOG/fri-gemma)
- 105.3 s. Monthly maths right: $4,850 - $3,185 = $1,665; half is $832.50; about 2 months to $900.
- Budgeted the Art Institute and Skydeck at $100 for two. Art Institute adult $32 (https://www.artic.edu/visit); Skydeck from $32 (https://theskydeck.com/ticketsshop/general-pricing/): at least $128 for two. Sunday's museum not budgeted.

## Saturday: images (TEST-LOG/sat)
- 6 images at 1024x1024, 9 steps: 91.3 s first, then 43.6 to 52.2 s. Flyer and card text spelled right; market price signs gibberish; the diagram lost its "Plastic" label.

## Sunday: voice (TEST-LOG/sun, sun-nothink)
- The spoken questions were made with Qwen3-TTS (a synthetic voice).
- Gemma with a 1 GB expert cache and 8K window to fit beside the voice models: 8.55 tok/s writing.
- Thinking on: silences 98.79 / 96.85 / 56.19 / 53.36 s. Turn 1: Gemma 49.86 s, TTS 48.09 s.
- Thinking off: Gemma replies 2.07 to 3.59 s; silences 87.56 / 42.66 / 18.82 / 81.12 s. Turn 1 TTS 83.38 s for 15.36 s of speech = 5.43x.
- 7 of 8 answers came 40 s or more after the question. "I've set a timer for 4 minutes" in both runs, with no timer.

## Our maths
- Week of Gemma and image runs: 318.8 + 224.0 + 374.3 + 186.7 + 105.3 + 324.6 + 305.19 = 1,838.89 s = 30.65 minutes.
- Window used on this card: 65,536 = a quarter of 262,144.
{% endraw %}
