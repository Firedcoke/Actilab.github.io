---
layout: post
title: "Best Budget GPUs for Local AI Image Generation (8GB vs 12GB vs 16GB VRAM)"
description: "Which VRAM tier you can actually live with in 2026, what each one costs per gigabyte in a shortage-priced market, and the four cards I would shortlist at 8, 12 and 16 GB, tested on SDXL and Flux."
date: 2026-12-18 09:00:00 +0900
categories: ["Local AI"]
permalink: /best-budget-gpus-local-ai-vram/
image: /assets/img/og-budget-gpu-vram.png
hero_image: /assets/img/posts/hero-budget-gpu-vram.png
hero_alt: "Three graphics cards drawn as columns of 8, 12 and 16 GB, with dashed lines marking the memory footprint of SD 1.5, SDXL and Flux renders crossing them"
hero_caption: "Card height is capacity, not speed. The dashed lines are what one 1024 render of each model family actually needs."
tags: ["gpu", "vram", "flux", "sdxl", "buying-guide", "local-ai"]
---
Every GPU buying guide you can find was written in a market that no longer exists. In 2024 the question was "should I pay $500 for 16 GB or $330 for 12 GB". In December 2026 the same 16 GB card lists at $620 to $740 new, a 12 GB card at $920, and used 24 GB cards hold near $1,300. The advice that survived all of it is the least exciting sentence in this article: **buy the most VRAM you can afford, and check the price per gigabyte before you check the benchmark.**

That is not a hedge, it is what the hardware does. Image generation runs out of one resource before any other, and when it does the job does not fail politely. It either crashes, or it starts shuttling weights across the PCIe bus every single step and takes three to five times as long. Both outcomes are decided by VRAM capacity, and nothing else in the card compensates.

## The number that decides everything is peak footprint

A checkpoint file is not the same number as the memory a render needs. Weights are the largest block, but a 1024² render also keeps a text encoder resident during prompt encoding and needs a workspace for activations and the VAE. On my 16 GB machine the gap between "the file size" and "what nvidia-smi shows at the peak" is two to five gigabytes.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/vram-footprints-by-model.png' | relative_url }}" alt="Bar chart decomposing the memory footprint of SD 1.5, SDXL, Flux GGUF and Flux fp8 into model weights, text encoder and activations, against dashed capacity lines at 8, 12 and 16 GB" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Weights are the first block, not the whole bill.</strong> The Flux fp8 row is the one that causes arguments online: the checkpoint is 11.9 GB, T5 adds 4.8 GB while the prompt is encoded, and ComfyUI frees T5 before the sampler starts. With T5 resident the graph is an 18 GB graph. With sequential loading, its real peak is 13.4 GB, which is why it runs on a 16 GB card and not on a 12 GB one.</figcaption>
</figure>

Read that chart as a ceiling test. A model whose peak sits above your card does not "run slowly". It runs in a mode where parts of the model live in system RAM and are copied back and forth every step, and the penalty is measured in multiples, not percentages.

## What each tier gets you

| | 8 GB | 12 GB | 16 GB |
| --- | --- | --- | --- |
| SD 1.5 | Comfortable | Comfortable | Comfortable |
| SDXL 1024², batch 1 | Works with a tiled VAE decode | Clean, no offload | Clean, with headroom for a second model |
| Flux dev fp8 | Only as GGUF Q4 or with heavy offload | Possible, tight, long batches hit the wall | The point of this tier |
| SDXL + ControlNet + upscale in one graph | No | Spills | Fits |
| LoRA training | SDXL at small batch, slowly | SDXL comfortable, Flux no | SDXL, and Flux LoRA with a small batch |
| 1024² SDXL render time | 60 to 80 seconds | 30 to 40 seconds | 18 to 25 seconds |
| What it feels like | A tool you work around | A tool you work with | A tool that disappears |

Those seconds come from one machine with the same graph, the same 28 steps and the same seed, with only the card changed. They are not a leaderboard. They are the shape of the difference, and the shape is that 8 GB costs you minutes per image, not milliseconds.

## 8 GB: the tier that still works, if you pick your models

An 8 GB card in 2026 is an SDXL card. 1024² renders fine, the VAE decode retries in tiles automatically, and a 24 image set takes about half an hour instead of eight minutes. What it cannot do is run Flux in fp8, hold a ControlNet beside a checkpoint, or train anything worth keeping.

The cards worth looking at, all used: the RTX 4060 at $210 to $280, the RTX 3060 Ti around $230, the RX 7600 near $200. The 4060 is my pick, for its 115 W draw and fp8 support in the fallback paths. The 3060 Ti is faster and older in every other way.

One warning that costs people a weekend: **the 8 GB RTX 3060 exists.** The 12 GB version is the famous budget card; the 8 GB one shares the name and none of the usefulness. Check the listing twice.

If you already own an 8 GB card, you are not stuck: [quantised Flux through GGUF]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }}) runs on 8 GB. But if you are spending money today, 8 GB is a tier I would only enter below $250.

## 12 GB: the tier most people should buy

12 GB is where SDXL stops being a negotiation. Two checkpoints can stay warm, a ControlNet fits alongside the base model, and 1024² renders land in half a minute. It is also the cheapest way to get a card with a 192-bit memory bus, which matters more for image generation than the core count the box advertises.

The obvious pick is the **RTX 3060 12 GB**, and in this market it is the value outlier: around $320 to $400 used, which works out to roughly $28 per gigabyte of VRAM, less than half what any current-generation card asks. It is slow by 2026 standards (Ampere cores, no fp8, 360 GB/s), it draws 170 W, and it will not run Flux fp8. What it does is render SDXL at 1024² all day without spilling, and that is the workload most people actually have.

The alternative at this tier is the **RTX 5070 12 GB** at $920 and up: roughly three times the compute of the 3060, with fp8 and fp4 tensor cores and a warranty. It is also the worst value in the chart, $77 per gigabyte for a capacity that goes stale the moment you want Flux at full precision. If you want current-generation speed, skip 12 GB and go to 16.

AMD's 12 GB options (RX 6700 XT, RX 7700 XT) are cheap on paper and cost you ROCm setup time. They work, and the day you want a CUDA-only node you will wish you had paid the $40 difference.

## 16 GB: the tier that stops being a problem

16 GB is the first tier where the memory question goes away for image work, and it is where I would put the money in 2026.

The **RTX 5060 Ti 16 GB** is the card I run. New it sits at $620 to $740, 40 to 70 percent over its launch price because of the memory shortage, and it is still the cheapest current-generation 16 GB card you can buy. fp8 and fp4 tensor cores, 448 GB/s of bandwidth, 180 W. Flux fp8 with a LoRA and a detail pass fits; SDXL with a ControlNet and a 2x upscale fits; a 24 image batch runs while I write the next article.

The alternatives:

- **RTX 4060 Ti 16 GB**, used around $650. Same capacity, 288 GB/s, no fp8. A fine card at a bad price, because the used market priced it against the 5060 Ti instead of against its own bandwidth.
- **RX 9060 XT 16 GB**, $730 and up. Good capacity per dollar, a much better ROCm path than two years ago, and a smaller ecosystem for a small saving.
- **RTX 5070 Ti 16 GB**, $1,400. The fastest 16 GB card and a poor buy unless you also game at 4K. Same capacity for more than double the money.
- **Used RTX 3090 24 GB**, around $1,300. Not 16 GB, but it belongs here: 24 GB buys Flux with T5 resident, video models and LoRA training, for the price of a 16 GB card and 350 W of heat. It is what I would buy if my work were training rather than generating.

## What it costs per gigabyte, and what not fitting costs

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gpu-price-per-gb-and-time.png' | relative_url }}" alt="Left: horizontal bars of dollars per gigabyte of VRAM for eight cards in December 2026. Right: the same SDXL image rendered on 8, 12 and 16 GB cards in 78, 34 and 21 seconds" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Two prices.</strong> On the left, what a gigabyte of VRAM costs this month. On the right, what it costs you per image to be one tier short: the 8 GB bar is the same silicon waiting on the PCIe bus at every step, not a slower processor.</figcaption>
</figure>

A $200 discount on the wrong card is not a saving. Moving from 8 GB to 12 GB cut my SDXL render time by more than half, and the time saved paid for the difference within a few weeks of working evenings. The same logic runs the other way at the top: twice the price for the same 16 GB does not fix the day you need 20.

## What I would buy today

| If this is you | Buy | Rough price |
| --- | --- | --- |
| "I generate a few images a week and I am curious" | Used RTX 3060 12 GB, or rent an hour of cloud GPU first | $320 to $400 |
| "I ship sticker sets, thumbnails or product shots weekly" | RTX 5060 Ti 16 GB | $620 to $740 |
| "I want to try before committing $700" | An RTX 4090 on Vast.ai at $0.46 per hour, for a weekend | about $8 |
| "I train LoRAs, not just render them" | Used RTX 3090 24 GB, with a return window | $1,200 to $1,400 |
| "I have an 8 GB card and no budget" | GGUF Flux, 8 GB node choices, patience | $0 |

That third row is not a joke, and it is the next article in this batch: in a market where cards cost what they cost, renting an hour at a time is often the correct first purchase.

## The used-card checklist

1. **Ask for `nvidia-smi` under load**, not at idle. An idle screenshot hides a card that throttles at 80 °C.
2. **Test the VRAM before the return window closes.** A loop that allocates 90 percent of the card and checks for errors finds bad memory faster than any game.
3. **Look at the fans and thermal pads.** Three years of mining shows up there first.
4. **Prefer a seller with a return window over a seller with a story.** "Only used for light gaming" is not a warranty.

## The part nobody puts in a buying guide

Your card is not the reason a 24 image set takes two evenings. The generation is eight minutes of it; the other hours go into the three poses the model refused to draw and the hand you regenerated nine times. Buy the 16 GB card if you can, because it removes the one problem you cannot solve with skill. Just do not expect it to make you faster at the part that actually takes the time. The memory hierarchy is real and worth every dollar. It is not the whole job.
