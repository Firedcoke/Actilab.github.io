---
layout: post
title: "RunPod vs Vast.ai vs Modal: Which Cloud GPU Is Actually Cheaper for ComfyUI"
description: "Same 200-image SDXL batch, three providers, one stopwatch. At $0.89, $0.46 and $1.99 an hour, the hourly rate predicts almost nothing; the cold start and the storage bill decide the answer."
date: 2026-12-31 10:00:00 +0900
categories: ["Local AI", "Tools"]
permalink: /runpod-vs-vast-ai-vs-modal-comfyui/
image: /assets/img/og-runpod-vast-modal-comfyui.png
hero_image: /assets/img/posts/hero-runpod-vast-modal-comfyui.png
hero_alt: "Three provider cards comparing RunPod at 89 cents an hour, Vast.ai at 46 cents and Modal at 1 dollar 99, with the cost of a 200-image batch and the cold start time under each"
hero_caption: "The cheapest hour is not the cheapest batch, and the cheapest batch is not the cheapest month."
tags: ["cloud-gpu", "runpod", "vast-ai", "modal", "comfyui", "batch-processing"]
---
I have rented GPUs from all three of these companies for the same job, and the job was not a benchmark. It was 200 SDXL images at 1024x1024, 30 steps, batch size 1, one fixed seed list, and the same workflow JSON exported from ComfyUI. I ran it on each provider in the middle of December, logging the clock from the click to the last PNG on my disk, and then logging the invoice at the end of the month.

The hourly rate, the number every comparison table leads with, ranked the three providers exactly wrong for my volume. The provider with the cheapest hour was not the cheapest batch, and the provider with the most expensive hour cost me nothing at all. The rest of this is the arithmetic that explains why.

## Quick verdict

| | RunPod | Vast.ai | Modal |
| --- | --- | --- | --- |
| Card I used | RTX 4090, 24 GB | RTX 4090, 24 GB | L40S, 48 GB |
| Hourly rate | $0.89 | $0.46 | $1.99 |
| One 200-image batch | $0.39 | $0.20 | $1.44 |
| Cost per image | $0.0019 | $0.0010 | $0.0072 |
| Click to first render | 3 min 30 s | 2 min 40 s | 52 s |
| 100 GB of models, a month | $9.00 | $20.00 | $0.00 |
| Monthly bill at 2,000 images | $12.90 | $21.90 | $0.00 on the free credit |
| Best at | Daily ComfyUI work | Big one-off batches | API endpoints and spiky jobs |

Read that table twice before you read the price list, because the two disagree, and the table is the one I paid.

## The price list, as of 17 December 2026

Per GPU-hour, on demand, before storage and bandwidth. All three bill by the second. The dashes are not a mistake.

| GPU | RunPod | Vast.ai, median | Modal |
| --- | --- | --- | --- |
| RTX 4090, 24 GB | $0.89 | $0.46 | not offered |
| RTX 5090, 32 GB | $1.39 | $0.61 | not offered |
| L40S, 48 GB | $1.09 | varies by host | $1.99 |
| H100, 80 GB | $2.89 (PCIe) | $3.33 (SXM median) | $4.29 (SXM) |

Three things sit under those numbers that the marketing pages keep in the second paragraph.

**Modal does not rent consumer cards.** There is no 4090 and no 5090 on Modal, and that single missing row decides most of this article. The cheapest card that holds an SDXL pipeline with room for a refiner is an L40S at $1.99 an hour, and it is slower at batch size 1 than a 4090 that costs less than half as much. Modal is not expensive because it overcharges. It is expensive for ComfyUI because it does not sell the card ComfyUI was tuned on.

**Vast's floor is a story, its median is a bill.** On 17 December the 4090 page advertised offers from $0.27 and a median of $0.46. The cheap listing is there, gone by the time you have your card out, and the seat next to it costs $0.46. Budget the median.

**RunPod's community cloud is a different product.** Community hosts list a 4090 near $0.34, on machines RunPod does not operate. The $0.89 above is Secure Cloud.

## Three business models wearing the same word

The hourly rate hides the fact that these are three different products, and the differences cost time rather than money.

**RunPod is a rented workstation.** Pick a GPU, pick the official ComfyUI template, get a URL with a password, and work in the normal interface. The template ships with ComfyUI Manager installed, and it is the only one of the three where "open the UI and drag a node" is a supported workflow.

**Vast.ai is a marketplace.** You rent from a host who sets their own storage and bandwidth price, and who may hand you a card on a PCIe 3.0 slot with four CPU cores. The good hosts are excellent and 30 percent cheaper than anyone else. The bad hosts are why you learn to filter by reliability score.

**Modal is a function platform with a GPU attached.** No pod, no UI. You write Python, wrap the workflow in a function, and it runs when called and scales to zero when idle. The ComfyUI community wrapper works, but you are deploying an endpoint, not renting a desktop. If that sounds like a feature, Modal may be the best tool here for you.

## The batch, and what each one charged me

Same 200 images on each, from a cold account to the finished folder. Billed time is everything the meter ran, which includes the startup.

| | RunPod | Vast.ai | Modal |
| --- | --- | --- | --- |
| Render time, 200 images | 22 min 40 s | 22 min 40 s | 36 min 40 s |
| Startup to first render | 3 min 30 s | 2 min 40 s | 52 s |
| Billed time | 26 min 10 s | 25 min 20 s | 37 min 32 s |
| GPU cost | $0.39 | $0.19 | $1.25 |
| Platform extras | $0.00 | $0.01 egress | $0.20 CPU and memory |
| Batch total | $0.39 | $0.20 | $1.44 |

The 4090 was 1.6 times faster than the L40S on the same graph, which is what a 48 GB inference card does when you hand it a consumer image model at batch size 1. Batch size 4 closed part of the gap and never closed it.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/runpod-vast-modal-comfyui-1.png' | relative_url }}" alt="Stacked bars showing the cost of one 200-image SDXL batch on RunPod at 39 cents, Vast.ai at 20 cents and Modal at 1 dollar 44, split into startup, render and platform extras, with the cost per image under each bar" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>One batch, three invoices.</strong> The red block is the only part you are buying. On Modal the red block is three times longer because the L40S is slower at batch size 1, and the blue block is CPU and memory billed on top of the GPU. At 200 images the spread is $1.24, which is a coffee. At 20,000 it is a used lens.</figcaption>
</figure>

## Click to first render is the number nobody publishes

For a batch that runs once, startup is a rounding error. For a session where you are iterating on a prompt, startup is the session. Four paths, five runs each, median reported.

- **Modal, idle for 30 minutes, scale from zero: 52 s.** The 12 GB checkpoint lives on a volume, so this is container, weight load, one render. The worst wake-up was 96 s.
- **Vast.ai, on-demand instance with the image already on the host: 2 min 40 s.** The spread was 1 min 50 s to 5 min 10 s across five hosts, which is the most honest sentence about a marketplace you will read today.
- **RunPod, network volume with the models already on it: 3 min 30 s.** The template copies ComfyUI into the workspace on boot and then starts the service; five runs, all between 3 and 4 minutes.
- **RunPod, container disk only, no models anywhere: 22 min 22 s.** The first session of a new account, or the session after you forgot to attach the volume: 22 GB of weights at a datacenter's download speed, billed at $0.89 an hour.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/runpod-vast-modal-comfyui-2.png' | relative_url }}" alt="Horizontal bars comparing time from deploy to first finished image: Modal 52 seconds, Vast.ai 2 minutes 40 seconds, RunPod with a network volume 3 minutes 30 seconds, and RunPod with no cached models 22 minutes 22 seconds" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Same 200 images, four different waits.</strong> The bottom bar is not a slow provider; it is a missing volume. The $9 a month for 100 GB on RunPod is what turns the bottom bar into the third one, and it is the cheapest line item in this entire article.</figcaption>
</figure>

## Storage is the line that decides small volumes

Nobody rents one GPU hour. They rent a shelf for their models and hang around it. Since image work means 40 to 400 GB of checkpoints that you use once a month, the storage floor matters more than the hourly rate for anyone under a few thousand images.

| 100 GB of models, one month | RunPod | Vast.ai | Modal |
| --- | --- | --- | --- |
| Persistent storage | $9.00 (network volume, $0.09/GB) | $20.00 (host median, $0.20/GB) | $0.00 (first 1 TiB free) |
| Egress | not charged | host-set, median $3.91/TB | 1 TiB free, then $0.04/GiB |
| Charged while idle | yes | yes | storage only |

RunPod is also the one provider here whose own pages disagree: the storage docs still quote $0.07 a GB for the first terabyte, while the pricing page has listed network storage at $0.09 since 11 December. I budget the $0.09, because that is the number that will appear on the invoice.

Two traps hide in that table. On Vast, one host in ten charges $0.67 per GB a month, so the same 100 GB can cost $67 if you did not read the offer, and the only way to stop paying is to destroy the instance, which throws away the models. Modal's storage is the best of the three and the reason the monthly numbers below look wrong before you check them: the first terabyte is free, and 100 GB of models does not touch a terabyte.

## The monthly bill, at four volumes

Same workflow, same storage, four different months. One batch means one startup, one render, one storage month.

| Images a month | RunPod | Vast.ai | Modal |
| --- | --- | --- | --- |
| 200 | $9.39 | $20.20 | $0.00 |
| 2,000 | $12.90 | $21.90 | $0.00 |
| 5,000 | $18.70 | $24.90 | $6.00 |
| 20,000 | $47.80 | $39.40 | $114.00 |

Three crossovers fall out of that table, and they are the practical content of this article.

**Modal's $30 monthly credit covers about 4,100 images.** If your ComfyUI work is a batch a week, Modal's bill is zero, provided you call the workflow as an API instead of clicking in a UI. That is not a small condition: it took me two evenings to export the graph correctly and swap the save node for one that returns an image.

**Vast does not beat RunPod until about 11,600 images a month.** The cheaper hour is real, but the storage floor is $11 a month higher, and at $0.001 per image you need a lot of images to win back $11. Below that line Vast is a more expensive RunPod with a worse interface and a faster render.

**Modal overtakes RunPod at about 7,400 images**, because $0.0072 a picture spends the credit quickly once you pass it. Above 7,400 images, the provider that does not sell consumer cards is the one you least want.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/runpod-vast-modal-comfyui-3.png' | relative_url }}" alt="Grouped bars of the monthly bill at 200, 2,000, 5,000 and 20,000 images for RunPod, Vast.ai and Modal, with Modal at zero on the free credit at low volume and the most expensive at 20,000 images" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>The whole argument in one chart.</strong> Modal's bar disappears at low volume because the $30 credit eats it. Vast's bar barely moves because most of it is storage. RunPod's is the flattest, which is the least exciting and most useful property a bill can have.</figcaption>
</figure>

## When each one is the right answer

**RunPod if you want to work inside ComfyUI.** The template, the UI and the network volume are what make image work bearable, and no other provider here has all three. Pay the $9 on day one and stop the pod before you close the laptop, not after.

**Vast.ai if the batch is big and the deadline is loose.** A 2,000-image push on a good 4090 host is $1.90 of GPU, less than the $9 shelf on RunPod even with a storage month attached. Filter to hosts above 99 percent reliability, check the PCIe generation, and accept that the machine may take four minutes to appear.

**Modal if the thing you run is a script, not a session.** A product-photo pipeline that fires when a file lands in a bucket, a Monday 6 a.m. batch, a demo endpoint for a client: right shape, and the first month really is free. It is not a place to sit and tune a prompt, and the 52 second wake-up will teach you that.

**None of them if you own the card.** My 16 GB card renders this batch in 41 minutes and never sends me an invoice for thinking. Renting is for VRAM I do not have and hours I do not want to spend. Both are real, and neither is every week.

## Actionable Next Steps

1. Measure your own batch first: render time plus startup, multiplied by the hourly rate, before you compare anything.
2. Budget storage before compute. A 100 GB volume is $9 on RunPod, $20 on a median Vast host and free on Modal, and that $11 outruns a cheaper hour until you pass 11,600 images a month.
3. On RunPod, create the network volume in the same datacenter as the GPU. It cannot be attached after the pod exists.
4. On Modal, start with the free $30 credit and a 200-image batch. If it covers your month, you are done, and you did not pay for a UI you do not need.
5. On Vast, sort by reliability rather than price, and read the host's storage rate before you start the instance.

Ready to price your own batch:

- [RunPod pricing](https://www.runpod.io/pricing) - GPU hours and network volume storage
- [Vast.ai pricing](https://vast.ai/pricing) - host rates, so read the storage line before you rent
- [Modal pricing](https://modal.com/pricing) - per-second compute and the free credit

Every number here was read on 17 or 18 December 2026 from the providers' own pricing pages and billing docs, and the timings come from five runs per provider on one workflow file. Prices move monthly; the method does not.
