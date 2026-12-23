---
layout: default
title: "Mac vs Nvidia vs AMD: Best For Local AI In 2027?"
permalink: /mac-vs-nvidia-vs-amd-local-ai-2027/
date: 2026-12-23
---

# Mac vs Nvidia vs AMD: Best For Local AI In 2027?

{% raw %}
Every figure in the video, with the page it comes from. Prices were read on 23 December 2026, before
CES 2027 opened. Speeds are other people's published runs. We did not test any of these machines.

## The matched speeds (Strata's own release notes)

Mistral 5 Nano is listed in Strata as NemoChonk-Nano-95B-A7B, a preview model. All rows: Strata 0.2.36,
128K context setting, one chat at a time, drafting on. https://github.com/Niko1221/Strata/releases/tag/v0.2.36

| hardware | smaller file (35.53 GiB) | bigger file (47.22 GiB) | bigger file, reading a 32K prompt |
|---|---|---|---|
| RTX 5060 Ti 16GB (Linux) | 85.3 tok/s | 58.6 | 2,836.2 |
| RTX 3090 24GB (Linux) | 146.6 | 119.7 | 3,178.0 |
| RTX 5090 32GB (Linux) | 367.8 | 326.5 | 10,116.3 |
| Radeon AI PRO R9700 32GB (Windows) | 118.5 | 101.8 | 1,128.7 |
| Apple M5 Max 128GB | 96.22 | 108.54 | 1,793.2 |
| Ryzen AI Max+ 395, Strix Halo (Windows) | 55.8 | 53.1 | 801.2 |
| NVIDIA DGX Spark | 46.4 | 45.5 | 855 |

- The notes name the chips, not the computers they sat in.
- **Waits on a 32K prompt, our arithmetic**: 32,768 divided by the reading speed. RTX 3090 10.3 s, RTX 5060 Ti
  11.6 s, M5 Max 18.3 s, R9700 29.0 s, Strix Halo 40.9 s, RTX 5090 3.2 s.
- **Qwen 4 35B, R9700 335.7 tok/s against M5 Max 245.2**: one file, Strata's fastest writing test, drafting on.
  **Reading a 4K prompt: R9700 7,491 against M5 Max 3,457.**
  https://github.com/Niko1221/Strata/releases/tag/v0.2.37
- **A Windows bug cut hybrid CPU and GPU speed on Nano "nearly in half", fixed in 0.2.41**:
  https://github.com/Niko1221/Strata/releases/tag/v0.2.41
- **Nano on a Mac needs macOS 27**: https://github.com/Niko1221/Strata/releases/tag/v0.2.35
- **Qwen 4 moved to the main engine on Radeons, prompts up to three times faster on some cards**:
  https://github.com/Niko1221/Strata/releases/tag/v0.2.33
- **Hardware support**: https://github.com/Niko1221/Strata

## Single owner runs on Qwen 4 35B (never ranked against each other)

- RTX 5060 Ti 16GB, 126 to 133 tok/s, PC with 96GB of RAM: https://github.com/Niko1221/Strata/issues/8107
- RX 9060 XT 16GB, 77.5 tok/s average over a long coding session: https://github.com/Niko1221/Strata/issues/10002
- M6 with 32GB, 50 tok/s: https://llamaperf.com/gpu/m6-32gb
- M5 Pro 48GB, owners between 103.9 and 161 tok/s: https://llamaperf.com/gpu/m5-pro-48gb

## Quality

- Artificial Analysis index: Mistral 5 Nano 33, Qwen 4 35B 24: https://artificialanalysis.ai/leaderboards/models

## Memory

- macOS gives the graphics side two thirds of memory up to 32GB and three quarters above it. On 48GB that is
  36 GiB, and Nano's smaller file is 35.53 GiB. Loading on a 48GB M3 Max was fixed in Strata 0.2.36:
  https://github.com/Niko1221/Strata/issues/10360

## Power and noise

- Mac mini M6 4 W idle, 70 W maximum: https://support.apple.com/en-us/103253
- Mac Studio M5 Max 200 W maximum: https://support.apple.com/en-us/102027
- EVO-X2 147 to 160 W running a 70B model at 41 to 43 dBA:
  https://www.servethehome.com/gmktec-evo-x2-review-an-amd-ryzen-ai-max-395-powerhouse/4/
- RTX 3090 350 W: https://rigprice.com/gpu/rtx-3090/ · RTX 5060 Ti 180 W:
  https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5060-family/
- Mac mini idle for a year, our arithmetic: 4 W, 8,760 hours, 18.17 cents a kWh, $6.37:
  https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a

## Resale

- RTX 3090: $1,499 at launch in 2020, used asking price $1,899: https://rigprice.com/gpu/rtx-3090/
- RX 7900 XTX: $999 at launch, used asking price $1,400: https://rigprice.com/gpu/rx-7900-xtx/
- Mac Studio M4 Max 36GB: $1,999 at launch, sold for $1,800 to $2,170 used in September and October 2026:
  https://macpro-la.com/blogs/news/mac-studio-price-guide-2026

## CES 2027, as of 23 December 2026

- Show dates, January 6 to 9: https://www.ces.tech/
- **On sale**: EVO-X5 Pro with the Ryzen AI Max+ PRO 495, from $6,799: https://www.gmktec.com/ · RTX Spark mini PCs
  since November, from $4,399: https://finance.biggo.com/news/192b70d6-7e65-40b7-ab8d-45ea29c56852
- **Announced**: AMD keynote, January 5, 10:00 am PT, products not named:
  https://www.amd.com/en/corporate/events/ces.html · GMKtec NEO-X3 with the Ryzen AI Max+ 388, no price or date:
  https://finance.yahoo.com/technology/ai/articles/gmktec-showcase-next-generation-ai-102100238.html
- **Rumor**: 24GB RTX 5080, tipped for January, then reported cancelled, never announced by Nvidia:
  https://www.techradar.com/computing/gpu/nvidia-rtx-5080-super-gpu-is-canned-rumor-claims-and-im-not-surprised-in-the-slightest
- GMKtec's site says "Price increase coming soon": https://www.gmktec.com/

## Viewer comment

- "A 2500,- PC should compete with another 2500,- PC, not with a $5000 PC", under our AMD vs Mac Studio Mini PC
  video: https://youtu.be/X3xrlELNbZo
{% endraw %}
