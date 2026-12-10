---
layout: default
title: "Don't Buy a $16 Xeon for Local AI (Do This)"
permalink: /16-dollar-xeon-local-ai-real-cost/
date: 2026-12-10
---

# Don't Buy a $16 Xeon for Local AI (Do This)

{% raw %}
Every page was opened on 10 December 2026. Prices and their sums are in PRICES.md. Nothing here was tested
by us: every speed is somebody else's published run.

| what the video says | source | note |
|---|---|---|
| Junk GPU Lab: Xeon E5-2690 v4, Qwen 4 35B A3B at 18.8 tok/s writing and 102 reading, no GPU; a Dell the lab already had; $15.99 in September, used ones about $17.50 over 30 days; 4 bits, 36GB file, a 48GB machine; a processor tuned llama.cpp; 512 token prompt, longer work slower; at least 2 h 25 min for the small game | https://youtu.be/Uzqa1tA9m38 | one person's result, said so in the video |
| Four memory channels, 135 W, 2016, no graphics built in | https://www.intel.com/content/www/us/en/products/sku/91770/intel-xeon-processor-e52690-v4-35m-cache-2-60-ghz/specifications.html | |
| 35 billion parameters, 3 billion active | https://huggingface.co/Qwen/Qwen4-35B-A3B | |
| Machinist X99 board $56.99, "Dual-channel DDR4", up to 128GB | https://www.amazon.com/dp/B0D5D6BGJ9 | |
| 64GB DDR4 server memory, four sticks of 16, $179.99; two sticks $99 | https://pergb.com/memory/ddr4-rdimm-2133/16gb/ | eBay listings read through PerGB |
| ASRock 550W $39.99 | https://www.newegg.com/p/N82E16817955019 | |
| Cooler $37.30 | https://www.newegg.com/p/0X6-0FCD-00K43 | |
| Case $33.96 | https://www.newegg.com/p/N82E16811353299 | |
| SSD $34.99 | https://www.newegg.com/p/0D9-00MX-00002 | |
| GT 710 $49.99 open box | https://www.newegg.com/p/N82E16814125899R | |
| Refurbished Dell T5810 $297.94: older 12 core Xeon, 16GB, Quadro, new SSD, no OS, 30 day returns | https://www.newegg.com/p/1VK-0001-5KWS9 | |
| Dell T5810: 256GB maximum, power supply of 685 W or 425 W | https://www.dell.com/support/manuals/en-us/precision-t5810-workstation/precision_t5810_om_pub/technical-specifications | owner's manual, tables on pages 49 and 52 |
| RTX 3060 12GB used $399 going rate | https://rigprice.com/gpu/rtx-3060-12gb/ | asking prices |
| RTX 3060 12GB new $399.99 | https://www.newegg.com/p/N82E16814932658 | |
| RTX 3060 at 69.1 writing, 1,093 reading at 28K, Strata's compact file, Ryzen PC | https://github.com/Niko1221/Strata/issues/8853 | one owner |
| RTX 3060 beside a Xeon v4 at 45.2 | https://github.com/Niko1221/Strata/pull/8884 | one run |
| RTX 3060 slowest found, 36.4 on llama.cpp | https://thomaswildetech.com/software-development/ai-agents/hardware-comparison/qwen4-35b-a3b/ | |
| RTX 3060 fastest found, 125 on a smaller file | https://x.com/DogukanUrker/status/2130286285990625316 | |
| RX 7600 8GB with 32GB of memory, 51.6 to 53.4 | https://github.com/Niko1221/Strata/issues/8188 | a Ryzen 5 5600 PC |
| RTX 3090 at 199 | https://github.com/Niko1221/Strata/issues/8107 | "3090 alone" row, low end of 199 to 212 |
| Used RTX 3090 $1,934 | https://rigprice.com/gpu/rtx-3090/ | read in the afternoon; the same page read $1,900 that evening |
| Tesla P100 16GB $189.99 | https://pergb.com/gpu/p100-pcie-16/ | |
| P100 at 95.1 writing code, 38GB of system memory, the pair under 25 minutes on the game | https://www.youtube.com/watch?v=WdmcMlgWvmQ | Junk GPU Lab |
| X99 box at 38 to 40 W idle stripped down, about 110 W with drives and cards | https://forums.overclockers.co.uk/threads/asus-x99-ws-being-re-used-as-truenas-server-power-usage.18936651/ | one owner's power meters |
| 18.17 cents per kWh | https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a | US residential |
| The viewer with an old Dell and an RX 7600 | the comments under our own 16GB video | on screen in their own words |
| Flash Next at 60 tok/s on an RTX 3060 with 128GB of DDR4, a 2 bit file | the comments under our own Qwen 4.0 video | one viewer's report, described not quoted |

## Photos
Board, cooler, case, SSD, GT 710, Dell T5810: the product listings above. Power supply: ASRock. RX 7600: AMD.
Xeon die: cole8888, CC BY SA 2.0. Memory: ITEagle, CC BY SA 4.0. RTX 3060: Geekerwan, CC BY 3.0. RTX 3090:
PantheraLeo1359531, CC BY 4.0. P100: Fritzchens Fritz, CC0. All five via Wikimedia Commons.
{% endraw %}
