---
layout: default
title: "Best GPU for Local AI Right Now (Buy or Wait for CES 2027)"
permalink: /best-gpu-local-ai-buy-or-wait-ces-2027/
date: 2026-12-17
---

# Best GPU for Local AI Right Now (Buy or Wait for CES 2027)

{% raw %}
Every figure in the video, with the page it comes from. Prices were read on 16 December 2026.
Speeds are other people's published runs on different PCs, files and engine versions, so they are a
guide and not a matched test. We did not test any of these cards ourselves.

## Intel Arc Pro B60: $650 in October, $1,000 now

- **$649.99 in early October 2026, $999.99 on 16 December 2026**: the same ASRock Arc Pro B60 24GB at
  Newegg. The October price is from our own dated price check.
  https://www.newegg.com/p/N82E16814930148
- **54%**: our arithmetic, (999.99 - 649.99) / 649.99.

## CES 2027 graphics cards: what is confirmed

- **CES runs January 6 to 9, 2027**: https://www.ces.tech/
- **AMD keynote on January 5**: https://www.ces.tech/
- **Intel event on the afternoon of January 5**:
  https://videocardz.com/newz/intel-confirms-ces-2027-flagship-event-for-january-5-nova-lake-announcement-expected
- **ASUS ROG event on the evening of January 5, listing "next-generation graphics cards" without naming
  a chip; it used the same wording before CES 2025, where Nvidia launched the RTX 50 series**:
  https://www.techpowerup.com/355806/asus-promises-next-generation-graphics-cards-for-ces-2027
- **Nvidia lists a hands-on showcase, and no keynote when we read the page**:
  https://www.nvidia.com/en-au/events/ces/

## RTX 5080 24GB, RTX 60 series and RDNA 5 rumors

Everything in this chapter is a rumor. Nvidia has announced none of these cards.

- **June leak: more memory on a family of RTX 50 cards around CES 2027, including a 24GB 5080, a 24GB
  5070 Ti Super and a 12GB 5060, with no prices**:
  https://videocardz.com/newz/nvidia-geforce-rtx-50-super-series-now-rumored-for-ces-2027
- **November forum post: the January launch is off, no new date**:
  https://www.techradar.com/computing/gpu/nvidia-rtx-5080-super-gpu-is-canned-rumor-claims-and-im-not-surprised-in-the-slightest
- **Memory prices blamed for the cancellation**:
  https://www.digitaltoday.co.kr/en/view/125288/nvidia-rtx-5080-super-launch-cancellation-24gb-memory-costs
- **RTX 60 series: earliest rumors say the first half of 2027, better known leakers say 2028**:
  https://tech.yahoo.com/computing/articles/nvidia-rtx-60-series-early-110614530.html

## GPU prices December 2026: what ten weeks of waiting cost

- **RX 9060 XT 16GB, $499.99 on 16 October, $749.99 now** (cheapest new at Newegg on each date):
  https://www.newegg.com/p/pl?d=rx+9060+xt+16gb&N=4131&Order=1
- **Used RTX 3090, $1,600 on 7 October, $1,897 now**: RigPrice's going rate, from eBay asking prices.
  https://rigprice.com/gpu/rtx-3090/
- **RTX 3060 12GB, $459.99 on 14 October, $399.99 now**: the same Gigabyte card.
  https://www.newegg.com/p/N82E16814932658
- **Contract memory prices up another 3 to 8% early next year**: TrendForce, reported by EE Times Japan.
  https://eetimes.itmedia.co.jp/ee/spv/2612/01/news042.html
- **Falling from early 2028**: TrendForce, reported by Hardware Busters.
  https://hwbusters.com/news/trendforce-sees-dram-contract-prices-peaking-in-2027-and-falling-from-early-2028-or-sooner-if-servers-stall/
- **A 16GB RTX 5060 Ti could approach $1,000 if memory hits its forecast peak**: Hardware Unboxed,
  reported by Notebookcheck.
  https://www.notebookcheck.net/Memory-crunch-could-double-GPU-prices-while-AMD-and-Nvidia-show-no-sign-to-ease-the-pain.1470965.0.html

## How much GPU does Qwen 4 35B need?

- **35B total, 3B active**: the model line on Magnitude's benchmark page. https://magnitude.dev/benchmarks
- **Strata is free and open source, splits the model between card, RAM and SSD, and starts on a card
  with 6GB**: https://github.com/Niko1221/Strata
- **New version on 16 December 2026**: https://github.com/Niko1221/Strata/releases/tag/v0.2.33
- **Reading speed of 5 to 10 tokens per second**: our arithmetic, about 230 to 450 words a minute at
  roughly 1.33 tokens a word.

## Around $400: RTX 3060 12GB

- **$399.99 new, $33 per GB**: https://www.newegg.com/p/N82E16814932658 (399.99 / 12, our arithmetic).
- **125 tokens per second in a short chat, about 70 at 240K of context, with 16GB of RAM**: one owner,
  Qwen 4 35B in Strata, a smaller file and some tuning.
  https://x.com/DogukanUrker/status/2130286285990625316
- **32GB DDR5 kit, $444.99**: https://www.newegg.com/p/N82E16820225430
- **Used Arc B580 12GB, $525**: https://rigprice.com/gpu/arc-b580/

## Around $800: RTX 5060 Ti 16GB

- **$819.99 new, $51 per GB**: https://www.newegg.com/p/N82E16814137957
- **126 to 133 tokens per second on Qwen 4 35B, in a PC with 96GB of RAM**: one owner.
  https://github.com/Niko1221/Strata/issues/8107
- **RX 9060 XT 16GB, 77.5 tokens per second averaged over a long coding session**: one owner.
  https://github.com/Niko1221/Strata/issues/10002
- **Strata's DFlash2 speed boost ran on Nvidia first and reached every kind of card on 16 December**:
  https://github.com/Niko1221/Strata/releases/tag/v0.2.33 and
  https://github.com/Niko1221/Strata/issues/8915

## Around $1,400: RX 7900 XTX 24GB

- **$1,400 used going rate, cheapest screened one $1,350, refurbished with a one year warranty**:
  https://rigprice.com/gpu/rx-7900-xtx/
- **Qwen 3.8 27B at 4 bits: 39.3 tokens per second on the RX 7900 XTX, 37.4 on the RTX 3090** (medians of
  8 plain runs each): https://llamaperf.com/gpu/rx-7900-xtx and https://llamaperf.com/gpu/rtx-3090
- **Qwen 4 35B: 116 tokens per second in one Strata run on the RX 7900 XTX**:
  https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md
- **Qwen 4 35B: 199 to 212 on one RTX 3090**: https://github.com/Niko1221/Strata/issues/8107
- **"You have to pay the Nvidia tax"**: a comment under our own Arc Pro B60 video.

## Under $2,000: Arc Pro B70 32GB

- **$1,839.99 new, $1,299.99 on 20 October**: https://www.newegg.com/p/N82E16814930149
- **106 to 114 tokens per second on Qwen 4 35B**: one Linux user.
  https://github.com/Niko1221/Strata/issues/7960
- **25.6 tokens per second on Qwen 3.8 27B at 4 bits**: one run. https://llamaperf.com/gpu/arc-pro-b70
- **RTX 5080 16GB, from $1,999.99 new, $125 per GB**:
  https://www.newegg.com/p/pl?d=geforce+rtx+5080+graphics+card&N=4131&Order=1

## The two to skip: RTX 5080 and Arc Pro B60

- **76 tokens per second on Qwen 4 35B on the Arc Pro B60**: one owner, Linux, an engine they built
  themselves, empty context. https://github.com/Niko1221/Strata/issues/9614
- **Open report of long answers getting stuck in loops on the B60**:
  https://github.com/Niko1221/Strata/issues/8165

## RTX 5090 at $7,000

- **$6,999.99 new, sold by Newegg; $6,499.99 was the cheapest on 29 November**:
  https://www.newegg.com/p/N82E16814126752
- **710 tokens per second on Qwen 4 35B**: Magnitude's own figure for its own engine.
  https://magnitude.dev/benchmarks

## Newegg's January 31 returns

- **Eligible items bought November 1 to December 31, 2026 can go back until January 31, 2027, and the
  restocking fee is waived for them**:
  https://kb.newegg.com/knowledge-base/extended-holiday-return-policy

## Not checked

- The RDNA 5 dates are from leaks we read about second hand. AMD has announced no date.
- Whether the Arc Pro B60 loops still happen on the newest Strata engine: the report names engine
  0.1.74 and was still open on 17 December 2026.
- Nobody here ran any of these cards, and no source tested them all on one PC.

## Rechecked before the render, 17 December 2026

- Strata issue 8165 (Arc Pro B60 repetition loops): still open. Issues 8107, 9614, 10002 and 7960: open, unchanged.
- Strata's newest release is still 0.2.33, published 16 December 2026.
- Nvidia: no keynote confirmed and no new GeForce card announced. One event listing site shows a 6 January keynote, with nothing from Nvidia behind it.
- 24GB RTX 5080: the newest reports are still the November cancellation rumors. Notebookcheck's "leaker clarifies" story (four Super cards) is dated 4 November, before them.
{% endraw %}
