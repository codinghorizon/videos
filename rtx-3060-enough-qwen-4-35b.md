---
layout: default
title: "You Don't Need an RTX 5090 for Local AI (77 tok/s)"
permalink: /rtx-3060-enough-qwen-4-35b/
date: 2026-12-10
---

# You Don't Need an RTX 5090 for Local AI (77 tok/s)

{% raw %}
Pages were read on 10 December 2026. Prices and their sums are in PRICES.md. Speeds are the figures their
own authors published; none is ours.

| what the video says | source | note |
|---|---|---|
| Magnitude, free and open source; a new version this week; RTX 3060 12GB from 46 to 77 tokens a second, RTX 3090 from 88 to 276, RTX 5090 from 241 to 710 on Qwen 4 35B | https://x.com/tomgreenwald/status/2130096388117795168 | Tom Greenwald, the developer, 8 December 2026. Version 0.3.20 |
| 4 bit file (NVFP4, 44GB on disk), 64K context, speculative decoding on; RTX 3090 at 277; prompt reading 1,788 (RTX 3060) and 14,696 (RTX 5090); test boxes: RTX 3060 with 32GB of RAM and a PCIe 3.0 SSD, RTX 5090 with 64GB and a PCIe 5.0 SSD; a slower drive gives slower decode | https://magnitude.dev/benchmarks | the developer's own figures |
| Flash Next at 2 bits: 179 on the RTX 5090, 28 on the RTX 3060 | https://magnitude.dev/benchmarks | |
| The core was rewritten to cut the time the card waits on the PC; get the latest installer (0.3.25 on the day) | https://github.com/magnitudedev/magnitude | README and release notes |
| RTX 5060 Ti 16GB at 125 tokens a second; the 710 and 77 story | https://wccftech.com/alibabas-free-qwen4-ai-now-runs-at-a-blistering-710-tokens-per-second-on-an-rtx-5090-while-even-the-rtx-3060-manages-77/ | quoting the developer |
| Qwen 4 35B is a mixture of experts with 3B of 35B active (less than a tenth); thinks by default, thinking can be set to low or off | https://huggingface.co/Qwen/Qwen4-35B-A3B | |
| Adults read 238 words a minute, a review of 190 studies | https://biblio.ugent.be/publication/8647789 | Brysbaert |
| A token is about three quarters of a word | https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens | |
| Strata on one RTX 3060: 125 in a short chat and about 70 at 240K of context with 16GB of RAM and a 3.25 bit file; 20 coding tasks, 17 passed in 3h13m against 16 in 5h50m on llama.cpp | https://x.com/DogukanUrker/status/2130286285990625316 | one owner |
| Strata on one RTX 3060: 119 on Unsloth's 4 bit file with 32GB of DDR5 6000; Strata's balanced file 2.5 times slower. 92 on one card and 90 on two cards with UD IQ4 XS; Qwen 3.8 27B at 25 on the two card PC and around 20 on a single card; an older 27B 3 bit setup remembered at 47 | https://llamaperf.com/gpu/rtx-3060-12gb | owner reports |
| What Strata is | https://github.com/Niko1221/Strata | |
| Qwen 3.8 27B on an RTX 5090: median 80 of seven plain runs; Basalt up to 4,351 tokens a second across 8 requests with Qwen 4 35B | https://llamaperf.com/gpu/rtx-5090 | owner reports |
| Qwen 3.8 27B is around 17GB at 4 bits | https://www.tomshardware.com/tech-industry/artificial-intelligence/benchmarking-qwen-3-8-27b-on-rtx-5090-and-beyond-vram-capacity-alone-cant-overcome-severe-software-and-inference-engine-bottlenecks | |
| Graded jobs: Qwen 4 35B solved 106 and Qwen 3.8 27B 111 of 136; 8,341 tokens per solved job for Qwen 4, failed tries included | https://youtu.be/hiKaZa2NZjY | The Dark Factory |
| RTX 3060: 170W | https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3060-3060ti/ | |
| RTX 5090: 575W, 1000W required system power | https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/ | |
| 18.17 cents a kWh, US residential, September 2026 | https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a | |
| RTX 3060 12GB new $399.99 | https://www.newegg.com/p/N82E16814932658 | |
| RTX 3060 12GB used going rate $399 | https://rigprice.com/gpu/rtx-3060-12gb/ | |
| RTX 5090 new $7,099.99 | https://www.newegg.com/p/N82E16814932761 | |
| RTX 5060 Ti 16GB new $799.99 | https://www.newegg.com/p/N82E16814137958 | |
| RTX 3090 refurbished $1,799 | https://rigprice.com/gpu/rtx-3090/ | cheapest screened |
| 32GB DDR4 3200 kit $183.99 on sale | https://www.newegg.com/p/N82E16820991076 | |
| The viewer's question, "What to run on a 5090?" | https://youtu.be/gs2Vqh5Jz6c | a comment under our Qwen 4 GPU video |

## Our own sums

- 77 x 0.75 x 60 = 3,465 words a minute; / 238 = 14.56 times. 710 is 134 times. 28 is 5.3 times.
- 500 words is 667 tokens: 8.7 s at 77, 0.94 s at 710; 2.1 minutes to read.
- 8,341 tokens: 108.3 s at 77, 11.7 s at 710. Forty of them: 72.2 minutes and 7.8 minutes.
- 60,000 prompt tokens: 33.6 s at 1,788 and 4.1 s at 14,696. Ten a day is 5.6 minutes, a hundred 56 minutes.
- $399.99 / 77 = $5.19; $7,099.99 / 710 = $10.00; $1,799 / 277 = $6.49; $799.99 / 125 = $6.40.
- $7,099.99 / $399.99 = 17.75 times the price for 9.22 times the speed. The $6,700 gap is 335 months of a $20 plan.
- 575W / 710 = 0.81 joules a token; 170W / 77 = 2.21. Rated watts, not measured.
- 170W x 4 h x 365 x $0.1817 = $45.10 a year; $6,700 / $45.10 = 149 years.
- 4,351 / 8 = 544 each.

## Caveats

- The 77 and 710 are the developer's own early figures; independent runs on 0.3.20 or later were not found.
- The test PCs differed in RAM and drive, not only in the card.
- The graded set and the owner reports are each one source.
{% endraw %}
