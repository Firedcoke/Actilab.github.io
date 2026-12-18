---
layout: post
title: "Local AI GPU VRAM & Power Cost Guide: RTX 4060 Ti 16 GB vs RTX 3090 24 GB vs Mac mini M6"
description: "Used RTX 4060 Ti 16 GB at $684, RTX 3090 24 GB at $1,608, Mac mini M6 24 GB at $1,099. What fits in each memory, what 90 hours of power costs, and the monthly bill for each."
date: 2027-01-19 10:00:00 +0900
categories: ["Local AI", "Tools"]
permalink: /local-ai-gpu-vram-power-cost-guide/
image: /assets/img/og-local-ai-gpu-vram-power-cost-guide.png
hero_image: /assets/img/posts/hero-local-ai-gpu-vram-power-cost-guide.png
hero_alt: "Three hardware cards: RTX 4060 Ti 16 GB at $684 and $23.34 a month, RTX 3090 24 GB at $1,608 and $52.04 a month, and Mac mini M6 24 GB at $1,099 and $31.13 a month"
hero_caption: "Three ways to buy 16 to 24 GB of memory for local AI in December 2026. The purchase price decides the first line; the memory ceiling and the wall socket decide the rest."
tags: ["gpu", "vram", "local-llm", "rtx-4060-ti", "rtx-3090", "mac-mini", "electricity"]
---
Three machines, one question. In December 2026 the cheapest way into 16 GB of memory for a local model is a used GeForce RTX 4060 Ti 16 GB at $684. The cheapest way into 24 GB at 936 GB/s is a used RTX 3090 at $1,608. The quietest way into 24 GB is a Mac mini, $899 at the base and $1,099 with the 24 GB memory step. They are not three prices for the same thing, and the sticker price is not the bill.

I priced all three on 18 December 2026 with the same two questions: what runs inside the memory, and what does the machine cost a month to own and run for 90 hours of generation.

## Quick verdict

| | RTX 4060 Ti 16 GB | RTX 3090 24 GB | Mac mini M6 24 GB |
| --- | --- | --- | --- |
| What it is | used two-fan Ada card | used three-slot Ampere card | new small desktop, unified memory |
| Street price, 18 Dec 2026 | $684 (eBay sold median) | $1,608 (eBay sold median) | $1,099 (Apple, 24 GB / 256 GB) |
| Memory | 16 GB GDDR6, 288 GB/s | 24 GB GDDR6X, 936 GB/s | 24 GB unified, 170 GB/s |
| Rated power | 165 W TGP | 350 W | 70 W maximum (Apple) |
| Electricity, 90 h a month | $4.34 | $7.37 | $0.60 |
| Cost of ownership a month | $23.34 | $52.04 | $31.13 |
| Largest model at Q4 | Qwen3 14B, gpt-oss 20B | Qwen3.8 27B, Qwen3 32B, 35B MoE | Qwen3.8 27B (limit raised) |
| gpt-oss 20B speed | 57.8 tok/s at 16K | 112.6 tok/s at 32K | 47.2 tok/s |
| Tokens per second per watt | 0.22 | 0.25 | 1.29 |

One sentence per column: the 4060 Ti is the cheapest way to run 14B-class and 20B mixture models, and it cannot run a dense 27B at all. The 3090 is the cheapest way to run 27B to 32B models at 30 to 41 tokens a second, and it draws 450 W at the wall to do it. The Mac mini reads memory at a fifth of the 3090's bandwidth, yet it is the only one of the three you can leave switched on: its electricity is $0.60 a month against $7.37.

## What the money buys in December 2026

Prices for the two cards are eBay sold medians over 90 days across seven markets, read on 18 December. The Mac mini is Apple's US list price.

| | RTX 4060 Ti 16 GB | RTX 3090 24 GB | Mac mini M6 24 GB |
| --- | --- | --- | --- |
| Price used here | $684 | $1,608 | $1,099 |
| Middle half of sales or list | $644 to $707 | $1,518 to $1,718 | $1,299 with 512 GB |
| Sales counted or source | 88 eBay sales | 1,112 eBay sales | Apple US store |
| Launch price | $499 (July 2023) | $1,499 (September 2020) | $899 base, $200 for 24 GB |
| Price per GB of memory | $42.75 | $67.00 | $45.79 |

This site's earlier GPU guide quoted the 4060 Ti 16 GB around $650 and the 3090 around $1,300; on 18 December the sold medians were $684 and $1,608, and the 3090's 30-day median is higher again at $1,674. US sellers ask $850 for the 4060 Ti while completed sales stay near $644 to $707, so there is room to offer. Every buyer chasing 24 GB for a local model is bidding for the same six-year-old card.

The Mac mini is a new machine in a market where nothing new got cheaper. Apple announced the M6 and M5 Pro Mac mini on 25 August 2026 and started shipping them on 22 September, replacing the M4 and M4 Pro. The M6 starts at $899 with 16 GB and 256 GB of storage, and Apple charges $200 for the 24 GB memory step: $1,099 with 256 GB, $1,299 with 512 GB. The 170 GB/s bandwidth only comes with the 24 GB or 32 GB configuration; the 16 GB model runs at 153 GB/s. The M5 Pro starts at $1,699 with 24 GB and 307 GB/s, the one to pick if 27B at 10 tokens a second feels too slow.

## The VRAM ceiling is the first decision

A model that does not fit does not fail politely. It either refuses to load or shuffles weights over PCIe and falls to single-digit tokens a second. So the first table is not speed: it is what fits, at Q4, with a usable context.

| Model, Q4 class | Weights + 8K context | 16 GB card (14.5 GB usable) | 24 GB card (22.5 GB usable) | Mac mini 24 GB (about 16 GB, 20 GB raised) |
| --- | --- | --- | --- | --- |
| Qwen3 14B Q4_K_M | 10.9 GB | fits, to 32K | fits | fits |
| gpt-oss 20B MXFP4 | 13.5 GB | fits | fits | fits |
| Qwen3.8 27B Q4_K_M | 18.7 GB | no | fits | fits at 30K when the limit is raised |
| Qwen3.6 35B-A3B Q4 | 19.8 GB | no | fits | tight; 3-bit at best |
| Qwen3 32B Q4_K_M | 22.6 GB | no | fits, about 8K context | no |
| Llama 3.3 70B Q4_K_M | 43 GB | no | no | no |

A Q4_K_M file is not 4 bits per parameter, it is about 4.87, or roughly 0.61 GB for every billion parameters: a 14B model is about 10 GB of weights before the cache, a 32B model about 20 GB. Context then adds to it. Qwen3 14B needs 10.9 GB at 8K and 13.9 GB at 32K, which is why the 16 GB card is comfortable at short context and tight at long context.

The 16 GB card's hard boundary is the 27B class. Qwen3.8 27B at Q4_K_M needs about 18.7 GB with an 8K context, 4 GB over the card's usable memory. That is the whole difference between a $684 purchase and a $1,608 one. If your work fits inside 14B or a 20B mixture model, 16 GB is enough; if you want the dense 27B class, 16 GB is the wrong card.

The Mac mini's 24 GB is not a 24 GB graphics card. macOS leaves the GPU about 16 GB by default, so a 27B at Q4 does not fit at a long working context. Raising the GPU wired-memory limit to 20 GB with `sudo sysctl iogpu.wired_limit_mb=20480` gets Qwen3.8 27B Q4 running to roughly 30K of context on the 24 GB machine; the setting resets on reboot. The 3090 has 22.5 GB usable with none of that negotiation.

## What each one generates

| Model | RTX 4060 Ti 16 GB | RTX 3090 24 GB | Mac mini M6 24 GB |
| --- | --- | --- | --- |
| gpt-oss 20B MXFP4 (mixture) | 57.8 tok/s at 16K | 112.6 tok/s at 32K | 47.2 tok/s |
| Qwen3 14B Q4_K (dense) | 22.4 tok/s at 16K | not measured | not measured |
| Qwen3.8 27B Q4_K (dense) | does not fit | 41.3 tok/s at 350 W | 9.8 tok/s, 17.5 with MTP |
| Qwen3 32B Q4_K_M (dense) | does not fit | 30.3 tok/s at 16K | does not fit |
| Qwen3.6 35B-A3B (mixture) | does not fit | 157.7 tok/s | not measured |

Three patterns. A dense model is limited by memory bandwidth: 288, 936 and 170 GB/s put the three machines in the order you would expect, and the 3090 is about four times the Mac mini on the same 27B file. A mixture model is not limited the same way, because it reads a small active slice of its weights per token: gpt-oss 20B holds 31.1 tokens a second at 128K on the 16 GB card while dense Qwen3 14B drops from 27.4 to 17.9 between 4K and 32K. And the 16 GB card's 27B line is not slow, it is empty: the model does not fit.

The 3090 also has a power limit worth knowing. At its reference 350 W it decoded the 27B at 41.28 tokens a second; 320 W lost 1.4% (40.69), 280 W lost 12.4% (36.17), and a partner card allowed to draw 420 W gained only 1.7% (42.0). The reference cap is the sweet spot.

## The wall socket: 265 W, 450 W or 36.6 W

I price electricity at 18.2 cents a kWh, the US residential average in the EIA's September 2026 data (18.17 cents), for 90 hours of generation a month, three hours a day. For the cards I add 100 W for the rest of the desktop to the rated power; the Mac mini is measured at the wall as a whole machine.

| | RTX 4060 Ti 16 GB | RTX 3090 24 GB | Mac mini M6 24 GB |
| --- | --- | --- | --- |
| Power while generating | 265 W (165 + 100) | 450 W (350 + 100) | 36.6 W average load |
| kWh a month, 90 h | 23.85 | 40.50 | 3.29 |
| Electricity a month | $4.34 | $7.37 | $0.60 |
| Electricity per million tokens | $0.23 | $0.20 | $0.04 |
| Tokens per kWh (gpt-oss 20B) | 785,000 | 901,000 | 4.64 million |
| Idle | 7 W card only | 16 W card only | 4 W whole machine |

Two corrections to the rated numbers. The 4060 Ti rarely pulls its 165 W rating in LLM work: a 23-setting study on one card measured 63 to 130 W of board power while generating, so 265 W at the wall is a ceiling. The 3090 drew about 350 W decoding a 27B at its 350 W cap. The Mac mini's 36.6 W is Notebookcheck's average load against Apple's 70 W maximum; the same review measured 2.1 to 2.4 W at idle.

That idle figure changes how you use the machine. A Mac mini left on 24 hours a day at a 4 W idle burns 2.92 kWh a month, about $0.53. The 3090's card alone idles at 16 W before the rest of the desktop. If the job is a machine that waits for a cron job or an agent at 3 a.m., the Mac mini's bill is $0.60 for the work and $0.53 for being awake.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/local-ai-gpu-vram-power-cost-guide-1.png' | relative_url }}" alt="Left: stacked monthly cost bars of $23.34 for the RTX 4060 Ti 16 GB, $31.13 for the Mac mini M6 24 GB and $52.04 for the RTX 3090 24 GB, split into hardware over 36 months and electricity for 90 hours. Right: model memory footprints of 10.9 to 22.6 GB against capacity lines at 14.5, 20 and 22.5 GB, and tokens per second per watt of 0.22, 1.29 and 0.25" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Three machines, three bills.</strong> Electricity is 18.6 percent of the 4060 Ti's month, 14.2 percent of the 3090's and 1.9 percent of the Mac mini's. The dashed lines on the right are what decides the model list: 14.5 GB on a 16 GB card, about 20 GB on a 24 GB Mac with the wired limit raised, 22.5 GB on a 24 GB card.</figcaption>
</figure>

Per million generated tokens the Mac mini is five times cheaper to run than the 3090 and six times cheaper than the 4060 Ti, but that comparison flatters it: it generated 15.3 million tokens in the month against the 3090's 36.5 million, because it is slower. Tokens per second per watt puts it fairly: 1.29 for the Mac mini, 0.25 for the 3090, 0.22 for the 4060 Ti.

## The monthly bill, totalled

Amortise each purchase over 36 months with no resale value, add 90 hours of electricity:

| | RTX 4060 Ti 16 GB | Mac mini M6 24 GB | RTX 3090 24 GB |
| --- | --- | --- | --- |
| Purchase price | $684 | $1,099 | $1,608 |
| Hardware a month, 36 months | $19.00 | $30.53 | $44.67 |
| Electricity a month | $4.34 | $0.60 | $7.37 |
| Total a month | $23.34 | $31.13 | $52.04 |
| Total over 36 months | $840.24 | $1,120.68 | $1,873.44 |

The 3090 costs $28.70 a month more than the 4060 Ti to own and run, $1,033 more over three years. In exchange it runs the 27B to 32B class, which the 4060 Ti cannot run at all. The Mac mini costs $7.79 a month more than the 4060 Ti and $20.91 less than the 3090; what that buys is the 24 GB ceiling at 10 tokens a second on a 27B, a 4 W idle and no noise.

One comparison is unfair in the Mac mini's favour: the cards assume a desktop you already own. Into an existing PC the true monthly cost is $23.34 or $52.04. From nothing, add a case, power supply, CPU, memory and storage -- another $400 to $600 -- and the 4060 Ti build lands within a few hundred dollars of the Mac mini.

## What I would buy

For 14B-class dense models and gpt-oss 20B, buy the used RTX 4060 Ti 16 GB at $684. It is the cheapest entry into 16 GB, its 165 W is easy on a 550 W supply, and its ceiling only shows when you want a 27B. If you are buying new at 16 GB, compare the 5060 Ti 16 GB first, which this site runs on its image desk at 448 GB/s and 180 W.

For a dense 27B or 32B at interactive speed, the used RTX 3090 24 GB at $1,608 is the only sensible purchase of the three. The same 24 GB new is a $4,799 RTX 4090, and an hour of rented 4090 is 46 cents, so for occasional work rent instead. For a machine that stays on all day, runs a 27B slowly on $0.60 a month and makes no noise, the Mac mini M6 24 GB at $1,099 is the one; the M5 Pro at $1,699 is the upgrade if 9.8 tokens a second is too slow.

If you are not sure local is worth any of it, the break-even arithmetic against cloud APIs is in a separate article, and it is less generous than any of these three purchases.

## Where this arithmetic lies to you

**Speed is not capability.** The 3090 runs a 27B at 41 tokens a second and the 4060 Ti runs a 14B at 22. The 27B is the better model for a reason, and no electricity table prices that.

**The Mac mini's usable memory is smaller than its badge.** 24 GB of unified memory is about 16 GB for the GPU until the limit is raised to 20 GB, and even then a 32B at Q4 does not fit.

**Used cards are three and six years old.** Ask for a load test inside the return window.

**Your electricity rate is not the US average.** The EIA's December outlook puts residential averages from 13.6 cents a kWh in the west north central region to 24.3 on the Pacific coast, and 29.4 in New England; at 30 cents a kWh the 3090's month becomes $12.15 and the Mac mini's $0.99.

**Prices are still moving.** The 3090's 7-day sold median is $1,641, 11 percent below its December peak of $1,847. Re-read sold prices, not asking prices, the week you buy.

## Actionable Next Steps

1. Measure what you actually run before you buy. Load your largest model, read peak memory in `nvidia-smi` or Activity Monitor, and write the number down.
2. Pick by ceiling, not speed: under 14.5 GB goes on the 4060 Ti; 18 to 22 GB needs the 3090 or a Mac with the wired limit raised; a 70B at 43 GB needs none of the three.
3. Cap a 3090 at its 350 W reference; 320 W loses 1.4% and 280 W loses 12.4%, and a 420 W setting buys 1.7%.
4. Do your own electricity line: watts times 90 hours times your rate. At 18.2 cents it is $4.34, $7.37 and $0.60 a month.
5. If the machine will idle most of the day, count the idle watts: the Mac mini's 4 W is $0.53 a month.

Before you buy:

- [Best Budget GPUs for Local AI Image Generation (8GB vs 12GB vs 16GB VRAM)]({{ '/best-budget-gpus-local-ai-vram/' | relative_url }})
- [Local GPU vs Cloud GPU (RunPod & Vast.ai): Real Cost Breakdown for AI Creators]({{ '/local-gpu-vs-cloud-gpu-cost-breakdown/' | relative_url }})
- [Local LLM vs Cloud API in 2026: The Exact Month a GPU Stops Being a Bad Idea]({{ '/local-llm-vs-cloud-api-breakeven/' | relative_url }})
- [RunPod vs Vast.ai vs Modal: Which Cloud GPU Is Actually Cheaper for ComfyUI]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }})
- [How to Fix ComfyUI Out-of-Memory (VRAM) Errors Without Buying a New GPU]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }})
- [Complete Folder & Model Management Guide for ComfyUI and InvokeAI]({{ '/folder-model-management-comfyui-invokeai/' | relative_url }})

Street prices: pcprice.watch eBay sold medians for the RTX 4060 Ti 16 GB (88 sales) and RTX 3090 (1,112 sales) over 90 days to 18 December 2026; sharpest.ai US listing data for the 4060 Ti; Apple US store Mac mini specifications and prices, read 18 December 2026; NVIDIA specifications for the RTX 4060 Ti and RTX 3090; gpu-monkey for bandwidth and launch prices. Electricity: EIA Electric Power Monthly, September 2026 (18.17 cents a kWh residential) and the Short-Term Energy Outlook, December 2026. Power: Notebookcheck Mac mini M6 review (21 September 2026), Apple's Mac mini power consumption support note (4 W idle, 70 W maximum), arXiv 2608.00008 for RTX 4060 Ti 16 GB mean load power (63.5 to 129.9 W), InsiderLLM's RTX 3090 power-limit test. Speeds: Hardware Corner llama.cpp benchmarks for the RTX 4060 Ti 16 GB and RTX 3090; Kingy AI measured runs on a 24 GB Mac mini M6 (30 November 2026); mlx-community Qwen3.8 27B benchmark on a 24 GB M6 Mac mini (29 September 2026); localai.computer VRAM study (9 December 2026); llmvram.com Qwen3 14B VRAM table; CanRun RTX 3090 page. Prices and rates change; the arithmetic is reproducible.

<p class="callout"><strong>The two kits that keep this desk running:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> is the one model library and prompt vault this site uses to track which card runs what; the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the batch that turns a 16 GB card into review-ready sticker sets. Both are also sold in one download as the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> (saves $3).</p>
