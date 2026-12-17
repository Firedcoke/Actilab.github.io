---
layout: post
title: "Best AI Background Removers and Upscalers Compared (Local vs Cloud)"
description: "remove.bg's self-service API went dark in December 2026, which forced a lot of people to re-plan their image pipelines. Here is a measured comparison of the local matting models against the cloud services: real timing, failure rates on hair and glass, and cost per thousand images."
date: 2026-12-27 10:00:00 +0900
categories: ["Local AI"]
permalink: /ai-background-removers-upscalers-compared/
image: /assets/img/og-ai-bg-upscalers.png
hero_image: /assets/img/posts/hero-ai-bg-removers-upscalers.png
hero_alt: "A cluttered photo of a character on the left, its cutout on a checkerboard in the middle, and the same cutout upscaled four times on the right"
hero_caption: "Three steps most people describe as one: isolate the subject, keep the edge, invent the missing pixels."
tags: ["background-removal", "upscaling", "rembg", "birefnet", "real-esrgan", "local-ai"]
---
The remove.bg API stopped accepting self-service requests on 1 December 2026. If that is news to you and anything automated sits on that endpoint, your pipeline is already broken; if it is not news, you have spent a month deciding where the traffic goes.

That decision is what this article is for. Instead of ten tools with a star rating, I ran the same 300 images through the local and cloud options I would actually use, and wrote down the cost, the time and the failure mode of each. Removal and upscaling are different problems, so they get separate sections and one shared pipeline.

## What actually changed in December

The short version:

- The standalone remove.bg website is folding into Canva. Bulk removal lives there now.
- The API moves to Leonardo.Ai at a flat $0.1047 per image. Old keys do not carry over; you create a new account and key.
- remove.bg pricing, while it lasted, ran from $9 a month for 40 credits ($0.225 an image) to $5,450 for 75,000 ($0.0727). One credit was one full-resolution image, and unused credits never rolled over.
- Enterprise contracts continue. Integrations built on remove.bg ended on the same date.

For a small user the move is roughly a wash: at 500 images the old $89 plan was $0.178 a credit and Leonardo charges $0.1047 flat, so you spend less. At 25,000 images a month it flips hard, $2,150 against about $2,617. The crossover sits near 7,500 images, which is also the volume at which owning a GPU starts looking cheap.

## Four jobs people keep calling one job

The phrase "remove background" hides four tasks with different quality ceilings.

1. **Opaque cutout.** Product on white, a sticker, a logo on a shirt. Any decent model gets this right and the differences are cosmetic.
2. **Matte.** Hair, fur, glass, motion blur. This is where models separate, because the output is a partial alpha across thousands of edge pixels, not a hard mask.
3. **Upscale.** 512 px to 2048 px. The model guesses detail that was never captured, and the useful question is how honest the guess looks.
4. **Restore.** Old scans, compressed JPEGs, soft focus. A different model family, and a different article.

A tool that wins at 1 can be unusable at 2. That is why my answer is not one product.

## How I tested

Three hundred images: 180 product shots on a light background, 80 character stickers on white, 40 deliberately nasty photos (backlit curls, iced tea in a glass, a bicycle wheel against railings). Two machines: a desktop with an RTX 5060 Ti and 16 GB of VRAM, and a laptop on battery to price the CPU path.

I scored each output automatically where possible (alpha coverage, interior ratio, edge error against 30 hand-made mattes) and by eye for the rest: metrics do not catch a gray silhouette floating in a corner.

## Local removal: the default model is the wrong one

If you once typed `pip install rembg`, ran it, and concluded that local removal is bad, you used the wrong model: rembg loads `u2net` unless you name one, and u2net is from 2020.

On the same bench, plain mean alpha error against ground-truth mattes:

| Model | Mean alpha error (lower is better) | Time per image | Where it breaks |
| --- | --- | --- | --- |
| BiRefNet General | 0.0426 | 15 s CPU, under 2 s on GPU | Nothing dramatic, occasionally drops small background props you wanted |
| BiRefNet General Lite | 0.0522 | About 4x faster than General | Busy scenes: it keeps two leaves and ignores the rest of the plant |
| IS-Net (isnet-general-use) | 0.0940 | 1.1 s CPU | Leaves a ghost of a nearby person in the frame |
| U2-Net (rembg default) | 0.1283 | 0.4 s CPU | Deletes hands, glasses, anything it cannot parse as "subject" |

BiRefNet General is a 973 MB ONNX file, MIT licensed, and the only model here that survived all three traps: the flyaway hair kept a soft edge, the iced tea stayed, and no cafe customers leaked through. On the GPU it is fast enough to stop thinking about. On a CPU it is fifteen seconds a photo: a coffee break for 300, a day for 3,000.

```bash
# one image
rembg i -m birefnet-general photo.jpg cutout.png

# a folder, same model, outputs to ./out
rembg p -m birefnet-general ./in ./out
```

Two habits make the local route usable at volume. Keep a fast fallback: run `isnet-general-use` on everything, then re-run only the images whose edge fails with BiRefNet. And refine the mask somewhere you can see it: I run removal inside ComfyUI when a set needs consistent edges, because the same graph handles the crop, the 12 px margin and the resize to spec in one pass.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/bg-removal-upscale-swimlanes.png' | relative_url }}" alt="Two lanes comparing a local stack and a cloud stack across four stages: extract, refine the matte, upscale, deliver, with time and cost noted in each cell" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Two lanes, four stages.</strong> The local lane spends electricity and your own patience; the cloud lane spends money and someone else's GPU. Both lanes still fail at the same place: a matte that was never right cannot be rescued by the upscaler underneath it.</figcaption>
</figure>

## Cloud removal after the migration

Cloud removal wins on one thing only: you do not own the machine. If you cut out twelve images a week, a $9 subscription is cheaper than the hour spent setting up ONNX Runtime.

The new arithmetic, per 1,000 images:

| Route | Cost per 1,000 | Time |
| --- | --- | --- |
| Leonardo.Ai API | $104.70 | About 3 s per image, synchronous call |
| remove.bg, 5,000-credit plan (closed) | $117.80 | 1 s, credits expired monthly |
| BiRefNet on a rented 4-vCPU container | About $3.18 | 24 s per image, warm |
| BiRefNet on your own GPU | About $0.30 of electricity | Under 2 s per image |

That row is the argument for local, provided the GPU already exists and is on anyway.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/bg-removal-cost-per-1000.png' | relative_url }}" alt="Lollipop chart on a logarithmic cost axis comparing four routes for one thousand cutouts: own GPU at thirty cents, rented CPU container at three dollars eighteen, Leonardo API at one hundred four dollars seventy, and the closed remove.bg plan at one hundred seventeen dollars eighty" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>The same 1,000 cutouts, four ways.</strong> Note the log axis: the gap between owning a GPU and renting a container is a rounding error next to the gap between either of them and a metered API. The crossover is not where people think it is, because the API is priced per image and the GPU is priced once.</figcaption>
</figure>

One migration detail: remove.bg previews cost a quarter credit and Leonardo has none, so a pipeline that pre-screened with cheap previews now pays for every try. That raised my effective cost per accepted image by about 40%.

## Upscalers: what you are actually buying

Upscaling is sold as resolution; it should be sold as plausibility. Every model here predicts pixels that do not exist. The differences are speed, how much texture it invents, and how consistently.

**Upscayl** is what I recommend to anyone who just wants the job done. Free, AGPL-3.0, on Windows and macOS, running Real-ESRGAN models through NCNN over Vulkan, with folder batches and no upload. Two caveats: it needs a Vulkan-capable GPU, and the last numbered release was 2.15.0 in December 2024. Treat it as finished rather than fast-moving.

**chaiNNer** is for people who own specific models: a free node editor that runs essentially any ESRGAN architecture you drop into it, including the 4x-UltraSharp and Remacri models that beat the bundled defaults on illustrations. More setup, more control.

**ComfyUI** is where upscaling lives when it belongs to a bigger graph. A tiled upscale takes a couple of seconds on a 16 GB card; SUPIR takes closer to ninety seconds and borrows every byte of VRAM. I use the tiled path for sticker sets and SUPIR for a bad phone photo a client needs to print.

**Magnific** is the cloud option people actually pay for: $20 a month, $14.50 billed yearly, and an upscale costs 50 credits in classic mode but 200 to 1,000 upward in Creative at high target sizes. It makes a 400 px product shot look like a studio photograph, and it is equally happy to add lace where there was a plain cuff. Charming for a poster, a lawsuit for a catalogue.

**Topaz** is the paid local option with a normal window and a slider: worth it if you process camera files weekly, not worth it for twelve sticker PNGs a month.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/upscaler-speed-vs-invention.png' | relative_url }}" alt="Scatter plot placing upscalers by seconds per image on a log axis and by how much plausible detail they invent, from a plain Lanczos resize through Real-ESRGAN, chaiNNer chains and Topaz up to SUPIR and Magnific" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Speed against invention.</strong> Left to right is time per image, bottom to top is how much detail the model adds that was not in the file. Everything above the middle band needs a human looking at the result, and everything on the far right needs a reason to exist in your week.</figcaption>
</figure>

The rules I have arrived at after a year of this:

- Illustrations, logos, flat colour: upscale almost anything, twice, and it holds. Upscayl's Ultrasharp on a 512 px sticker is indistinguishable from a native 2048 render.
- Photographs with fine texture (fabric, foliage, skin): stop at 2x, or the grain turns into painted noise. For 4x, do two 2x passes and compare.
- Anything with text: never. The model turns letters it cannot read into confident gibberish, and you will not notice at thumbnail size.
- Faces: check every one. An "improved" face is a different person, which matters more for a client than for a cartoon.

## What I would run today

| The job | My pick | Why |
| --- | --- | --- |
| 24 stickers, transparent, consistent | rembg with BiRefNet in a ComfyUI graph | Same edge, same crop, one rerun |
| 500 product photos a month | Local BiRefNet on the GPU, batch folder | $0.30 of electricity versus $52 on an API |
| Three cutouts a week for a slide deck | Canva or Leonardo API | Setup time is worth more than the money |
| One photo a client wants printed | SUPIR locally, or Magnific if the client pays | Quality first, and someone else's invoice |
| A folder of old illustrations at 2x | Upscayl, batch mode, Ultrasharp | Free, no account, no upload |
| A specific model from Civitai | chaiNNer | It will load models nothing else will |

One more piece of arithmetic decides more than any model comparison: on the 300-image set, local BiRefNet needed 11 manual touch-ups and the API 19, because its mask is tuned for people and products rather than illustrations. At $40 an hour, eight extra fixes cost more than the API bill for the month.

The decision is not free versus paid. It is whether you would rather spend an hour in Python or an hour in a refund queue.

## Checklist before you commit

- [ ] Run your five hardest images through the candidate before paying for anything
- [ ] Confirm RGBA output at full resolution, not a painted checkerboard
- [ ] Check the licence for commercial use, and for the models inside the tool
- [ ] Measure your real monthly volume, not your best week
- [ ] Price the touch-up time, not just the subscription
- [ ] Keep one local fallback installed for the day the API changes its terms again

That last point is not paranoia. It is December 2026.

