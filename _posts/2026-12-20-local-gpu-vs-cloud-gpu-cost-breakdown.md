---
layout: post
title: "Local GPU vs Cloud GPU (RunPod & Vast.ai): Real Cost Breakdown for AI Creators"
description: "A 16 GB card costs about $22 a month to own. An RTX 4090 rents for $0.46 an hour. Here is where the two lines cross, what the hourly rate leaves out, and the speed correction that changes the answer."
date: 2026-12-20 09:00:00 +0900
categories: ["Local AI"]
permalink: /local-gpu-vs-cloud-gpu-cost-breakdown/
image: /assets/img/og-local-vs-cloud-gpu.png
hero_image: /assets/img/posts/hero-local-vs-cloud-gpu.png
hero_alt: "A line chart comparing the flat monthly cost of owning a 16 GB card against the rising per-hour cost of a rented RTX 4090, crossing at 43 hours a month"
hero_caption: "Ownership is a fixed cost; renting is a meter. The only question that matters is how many hours a month you actually turn it on."
tags: ["cloud-gpu", "runpod", "vast-ai", "cost", "vram", "local-ai"]
---
I have kept this spreadsheet for a year, through two cards and around four hundred hours of rented 4090s. The result refuses to become a slogan. Renting is not cheaper than owning, and owning is not cheaper than renting. They are two different shapes of the same bill, and which one is smaller depends on a number most people guess wrong: how many hours a month you actually use the card.

So let me do the arithmetic in public, with this month's prices, and show where it breaks.

## The local side: what an hour actually costs

A card is not a monthly cost, it is a lump you amortise. My 16 GB card was $630 in this year's market. Spread it over three years, which is optimistic but not crazy for a card that will be superseded before it fails:

- **$630 / 36 months = $17.50 a month**, whether you turn it on or not.
- **Power**: 300 W at the wall under load, at the US household average of 18.17 cents per kWh (EIA, September 2026), is **5.5 cents an hour**.
- **Everything else** (case, PSU, motherboard, the machine that hosts it) already exists, and you would own it anyway.

That is the entire local cost curve: a flat $17.50 plus a nickel and a half for every hour. It is a line with a very shallow slope, which is why heavy users end up local and light users end up renting.

## The cloud side: what the meter says

Prices read on 17 December 2026, per GPU per hour, before storage and bandwidth:

| Card | Vast.ai median, on demand | RunPod on demand | Notes |
| --- | --- | --- | --- |
| RTX 3090 24 GB | $0.21 | $0.50 | Slowest, cheapest, still 24 GB |
| RTX 4090 24 GB | $0.46 | $0.89 | The default choice for image work |
| RTX 5090 32 GB | $0.66 | $1.39 | For video models and training |
| A100 80 GB | $0.80 | $2.09 | Only if something needs 80 GB |

Three things about that table that the marketing pages do not put in the first paragraph:

**The "from" price is not the price.** Vast is a marketplace of independent hosts. You will see a 4090 listed at $0.07, and that listing is either broken, gone, or attached to a host whose disk throughput will make you regret it. Budget with the median. I use $0.46 because that is what I actually paid.

**Everything is per second until it is not.** Compute bills per second. Storage bills continuously, including while the instance is stopped. Bandwidth bills both directions at rates that differ per host. A stopped instance is not a free instance.

**Interruptible is genuinely cheaper and genuinely risky.** The same 4090 runs around $0.37 interruptible, and I have seen it lower. It is fine for a batch that checkpoints every image. It is miserable for a session where you are iterating on a prompt and the machine disappears mid-idea.

## Where the lines cross

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/local-vs-cloud-breakeven-corrected.png' | relative_url }}" alt="Two cloud cost lines against a flat local line: the raw one crossing at 43 hours, and the speed-adjusted one crossing at 135 hours" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Two break-evens, one of them honest.</strong> Compare hours and the meter wins up to 43 hours a month. Compare frames, which is what you are actually buying, and the meter stays ahead to 135. The gap between the two lines is the value of the rented card's speed, and it is the number most cost comparisons quietly skip.</figcaption>
</figure>

43 hours a month is an hour and a half a day. That is the threshold for my card, and it is lower than most people expect, because a $630 card is cheap and an RTX 4090 hour is not.

But this calculation has a flaw, and it is not in the arithmetic.

## The speed correction

An hour of rented 4090 is not an hour of my 5060 Ti. The 4090 is roughly two and a half times faster on the same SDXL graph, and more than that on Flux, where its extra bandwidth compounds. So comparing hours directly is comparing apples to a different, much faster apple.

Put the cloud card in equivalent units: $0.46 per hour divided by 2.5 equals **about 18 cents per local-equivalent hour**. Now the equation changes:

- Local: $17.50 fixed plus 5.5 cents an hour.
- Cloud: 18 cents an hour, no fixed cost.

The break-even moves to roughly **135 hours a month**, which is four and a half hours a day, every day. That is a very different threshold, and it is the one I would defend.

Two consequences follow, and they explain most of the contradictory advice you will read:

1. **If you generate an hour a day, rent.** You will spend about $16 a month, all in, and never think about VRAM again.
2. **If you generate four hours a day, buy.** The same workload costs around $80 a month in the cloud, and the card pays for itself in eight months.

And a third, less comfortable one: on a slow card, the cloud's speed advantage is so large that "but I already own the hardware" is not a financial argument. It is a convenience argument. There is nothing wrong with that, as long as you know which one you are making.

## The same month, three ways

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gpu-cost-30-days.png' | relative_url }}" alt="Three groups of stacked bars comparing local and cloud cost for a hobbyist doing 30 hours a month, a semi-pro doing 120 hours, and a trainer renting 20 hours of a 5090" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Thirty days, priced three ways.</strong> The hobbyist saves $3 by renting, before the model downloads. The semi-pro saves $60 by owning. The trainer is the case where the cloud is not close: 20 hours on a 5090 costs less than owning a 3090, and there is no 32 GB card in this house.</figcaption>
</figure>

The storage block on the semi-pro's cloud bar is the part people forget. A 120-hour month needs models on a persistent volume, or you spend the first 20 minutes of every session pulling 22 GB of weights. A 100 GB volume runs about $10 to $15 a month on Vast and similar on RunPod, and it bills whether you use it or not. That single line is what makes renting feel more expensive than the hourly rate promised.

## What the hourly rate leaves out

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/cloud-session-cost.png' | relative_url }}" alt="A timeline of a single cloud session split into container start, model pull, render, result download and an instance left running, with the cost accreting and only 20 minutes of useful work" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Twenty minutes of work, three hours of meter.</strong> Every block is billed at the same rate. The mistake in the last block is not a rare one: it is the single most common way people spend $30 a month on cloud GPUs and produce ten images.</figcaption>
</figure>

Here is what I have actually paid for, in rough order of how much it stung:

**Cold starts and model pulls.** A fresh instance has no models. Pulling 22 GB of checkpoints and text encoders takes 5 to 25 minutes depending on the host's disk, and you are billed for all of it. A persistent volume fixes this and adds a fixed monthly cost.

**The instance left running.** The most expensive mistake in this whole article. You close the laptop, the pod keeps billing, and the next morning you have paid for nine hours of nothing. Every provider has a stop button. Use it before you get up, not when you remember.

**Bandwidth.** Downloading a 24 image set is nothing. Uploading a 5 GB dataset for a fine-tune, or pulling a 60 GB model, is charged per byte and the rate varies wildly by host. Check the per-TB figure on the offer before you rent, not after.

**Failed runs you cannot debug.** A local crash is free. In the cloud, a workflow that fails after 18 minutes of sampling costs the same as one that succeeded. This is why I prototype graphs locally and only move them to the cloud once they run.

## Where the cloud is obviously right

- **Training.** A LoRA run on a 5090 for four hours costs $2.60. Doing it locally means owning 32 GB. There is no version of this where the cloud loses.
- **Video models.** Wan and friends want more VRAM than most people own, and they want it for minutes at a time, not hours.
- **Trying before buying.** An evening on a rented 4090 is the best $3 you can spend before a $700 purchase. Generate the models you actually care about, on the card you are considering, and see whether the workflow survives.
- **Laptops and shared machines.** If the computer is also the living room, a rented hour is a much better fit than a 350 W space heater under the desk.
- **One-off batches.** A 200 image campaign does not justify hardware. A weekend on RunPod does.

## Where local is obviously right

- **Daily iteration.** The cost of a cloud session starts with a 3 to 25 minute setup. When you are changing one word in a prompt to see what happens, that setup is the whole session.
- **Privacy.** Client work, family photos, anything under NDA. Local means it never leaves the machine, and no host ever sees the image.
- **A model library you can browse.** My `D:/AI/models` folder has 400 GB of checkpoints I use once a month. Renting that library means paying for storage every month, forever.
- **No metered thinking.** The psychological difference is real. When every minute bills, you stop experimenting, and experimenting is where the good prompts come from.

## What I actually do

Both. My 16 GB card handles the daily loop: prompt iteration, batch sets, the sticker pipeline, everything that needs to be answered in seconds. When a job needs more VRAM than I own, or needs to run for hours without me watching, I rent a 4090 or a 5090 for as long as the job takes and stop it the moment it finishes.

That split costs me about $22 a month in fixed local cost plus $5 to $15 in cloud hours, and it removes the two problems that would otherwise force a $1,300 purchase: 32 GB of VRAM for training, and someone else's machine for long jobs. If you take one thing from this article, take the split. It is not a compromise between the two options. It is the correct answer for a one-person studio in a year when a 16 GB card costs $630 and a 24 GB hour costs $0.46.
