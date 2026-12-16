---
layout: default
title: "Washington Is Coming for Your Local AI Models"
permalink: /trace-act-local-ai-models/
date: 2026-12-16
---

# Washington Is Coming for Your Local AI Models

{% raw %}
Read on 16 December 2026. congress.gov sits behind a browser check and could not be opened, so the bill's
text and status were read from govinfo.gov, the US Government Publishing Office's own copies.

## The TRACE Act (H.R. 11301)
- Text as introduced: https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm
- Status record, updated 12 December 2026, last action "Referred to the House Committee on Energy and Commerce": https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr11301.xml
- Introduced 9 December 2026 by Josh Gottheimer (D, New Jersey) with John Moolenaar (R, Michigan).
- Downloaders, section 2(a)(1): "the name, country, affiliation, and verified email and phone number, and payment information (if applicable)".
- Uploaders, section 2(a)(2): a government ID for an individual; formation documents, EIN and beneficial owners for an organization.
- The record kept, section 2(f)(13): "the date, time, internet protocol address, and identity of the covered model".
- Fines, section 2(d): a platform "up to $50,000 per violation"; a user who "knowingly gives false information" "up to $10,000 per violation".
- Access, section 2(e)(1): nothing in the section authorizes "the denial of access to a user that is in compliance". Safe harbor, section 2(d)(3)(C): a platform requires registration "or removes the model from the platform".
- Covered model, section 2(f)(5): developed or provided by, or derived from a foundation model of, a foreign entity of concern, AND at or above the parameter level, or designated by the Secretary, or declared by its uploader as for a covered use.
- Derived from, section 2(f)(8): "fine-tuning, distilling, merging, quantizing, or otherwise modifying the weights".
- The parameter level is due within 1 year of enactment and is updated at least annually, section 2(c)(1).
- Privacy, section 2(b): no sale, no ad targeting, no AI training; deletion within 2 years of last access; disclosure to the Secretary or law enforcement by warrant, court order or subpoena; breach notice within 30 days.
- The text says nothing about files already downloaded.
- Foreign entity of concern: https://www.law.cornell.edu/uscode/text/42/18741 and https://www.law.cornell.edu/uscode/text/10/4872
- That Qwen, DeepSeek and Kimi would meet the first test is our reading. The bill names no model.

## The SAFE AI Act (discussion draft)
- Draft text, 2 December 2026: https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf
- Release, Sara Jacobs, Celeste Maloy and Don Beyer: https://sarajacobs.house.gov/news/press-releases/reps-sara-jacobs-celeste-maloy-don-beyer-release-discussion-draft-text-of-bold-bipartisan-ai-safety-legislation
- Frontier model: at least 10^26 operations. Covered developer: at least $100 million on training in 12 months. Developer of a modified model: at least $10 million.
- Notice period 30 days by default, up to 60 for a weight release. After a findings letter, no weight release until a remediation plan is accepted or the findings are ruled not to bear on it (section 703).
- Penalties up to $1 million a day, up to $10 million a day if knowing or willful (section 702). Emergency orders are in section 706.
- Jacobs on approval: https://x.com/RepSaraJacobs/status/2130766383495389541

## The arguments
- Gottheimer and Moolenaar's statements: https://idtechwire.com/trace-act-would-require-ai-model-platforms-to-collect-ids-from-uploaders-and-register-downloaders/ and https://www.advanceintelligence.ai/story/2026-12-09-17
- FIRE: https://cryptobriefing.com/fire-warns-safe-ai-trace-acts-open-source/
- Peter Van Valkenburgh, "constitutionally suspect", and Clem Delangue asking Gottheimer to meet: https://www.bankless.com/read/news/trace-act-would-put-kyc-on-open-weight-ai-downloads
- Clem Delangue, 10 December 2026: https://x.com/ClementDelangue
- Chances "rather slim": https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface

## Will it pass
- House terms end at noon on January 3 (20th Amendment): https://www.law.cornell.edu/constitution/amendmentxx
- Bills can become law only "during the two-year Congress in which they were introduced" (Congressional Research Service): https://www.everycrsreport.com/reports/R42843.html

## Models, sizes and licenses (decimal gigabytes, from the file lists)
- Qwen 4 35B GGUF, 31,858,394 downloads last month; the repository was created 3 December 2026: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Qwen 4 35B for Strata: Compact 11.49, Balanced 22.64, lookup table 11.52 (21.76 on PCs with plenty of RAM), Apache 2.0: https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata
- Qwen 3.8 27B Q4_K_M 16.56: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF . Original 55.56, 27.78 billion parameters, Apache 2.0: https://huggingface.co/Qwen/Qwen3.8-27B
- Qwen 3.5 9B Q4_K_M 5.68: https://huggingface.co/unsloth/Qwen3.5-9B-GGUF
- Gemma 4 12B QAT Q4_0 6.98: https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf
- Gemma 4 31B Q4_K_M 18.32: https://huggingface.co/unsloth/gemma-4-31B-it-GGUF
- gpt-oss-20b 12.11: https://huggingface.co/ggml-org/gpt-oss-20b-GGUF
- Qwen 3.8 Flash Next Q2_0 66.42: https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF . Original license, Qwen Community License 1.0: https://huggingface.co/Qwen/Qwen3.8-Flash-Next
- DeepSeek V4.1 Flash 510.30, 763 billion parameters: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017
- Kimi K3.1 Pro 1,561.29, 2.78 trillion parameters: https://huggingface.co/moonshotai/Kimi-K3.1-Pro
- Index scores, Qwen 4 35B 25 and Qwen 3.8 27B 20: https://artificialanalysis.ai/models/qwen4-35b-a3b and https://artificialanalysis.ai/models/qwen3-8-27b
- RTX 3060, 125 tokens a second in short chats, one owner: https://x.com/DogukanUrker/status/2130286285990625316
- Strata: https://github.com/Niko1221/Strata
- Apache 2.0, "perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license": https://www.apache.org/licenses/LICENSE-2.0

## Storage
- Toshiba Canvio Ready 4TB, $184.99 at Newegg: https://www.newegg.com/toshiba-model-hdtp340xk3ca-4tb/p/1B4-0019-015D9
- Our sum: 227.28 GB of files at $184.99 / 4,000 GB is $10.51, and 4,000 / 227.28 is 17.6 kits.
- The SHA256 of a file is shown on its page: https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/blob/main/Qwen3.8-27B-UD-Q4_K_M.gguf

## Not checked
- congress.gov's own page for the bill, which would not open for an automated reader.
- FIRE's own statement page; its words are quoted from Crypto Briefing.
{% endraw %}
