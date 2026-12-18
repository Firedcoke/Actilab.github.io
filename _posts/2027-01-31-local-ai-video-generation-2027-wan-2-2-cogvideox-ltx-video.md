---
layout: post
title: "Local AI Video Generation in 2027: Wan 2.2 vs CogVideoX vs LTX-Video (VRAM, Speed & Cost)"
description: "Wan 2.2 TI2V-5B at 534.7 s and 22.9 GB on a 4090, LTX-Video 13B distilled at 18.0 s and 15.5 GB, CogVideoX1.5-5B from 10 GB: December 2026 specs, speed and the bill for each."
date: 2027-01-31 10:00:00 +0900
categories: ["Local AI", "Tools"]
permalink: /local-ai-video-generation-2027-wan-2-2-cogvideox-ltx-video/
image: /assets/img/og-local-ai-video-generation-2027-wan-2-2-cogvideox-ltx-video.png
hero_image: /assets/img/posts/hero-local-ai-video-generation-2027-wan-2-2-cogvideox-ltx-video.png
hero_alt: "Three cards: Wan 2.2 TI2V-5B at 534.7 seconds and 22.9 GB on an RTX 4090; CogVideoX1.5-5B from 10 GB in diffusers and 76 GB in SAT; LTX-Video 13B distilled at 18.0 seconds and 15.5 GB on the same RTX 4090"
hero_caption: "Three open video families in December 2026: Wan's open line stops at 2.2, CogVideoX's at 1.5, and LTX ships a new model every few months. The card decides which of them is usable."
tags: ["wan-2-2", "cogvideox", "ltx-video", "ltx-2", "vram", "local-ai", "video-generation", "gpu"]
---
Five seconds of 720p video is the unit everyone quotes, and it hides a spread of more than 30 times. On the same RTX 4090, an LTX-Video 13B distilled clip at 768x512 finishes in 18.0 seconds, Wan 2.2's TI2V-5B takes 534.7 seconds in the authors' own table, and CogVideoX1.5-5B takes about 1,000 seconds on an A100 and does not fit every consumer card in its reference code. Each family answers the same three questions differently: what has to be in VRAM, how long a clip takes, and what the clip costs once the card, the rental or the API invoice is counted.

I read the model cards, READMEs, Hugging Face listings and independent tests published through December 2026, and priced the power at the same 18.2 cents a kWh as the [VRAM, power and cost guide]({{ '/local-ai-gpu-vram-power-cost-guide/' | relative_url }}). This is a January 2027 install guide, not a beauty contest: a 22.9 GB peak on a 16 GB card is a fact.

## Quick verdict

| | Wan 2.2 TI2V-5B | CogVideoX1.5-5B | LTX-Video 13B 0.9.8 | LTX-2 / 2.5 |
| --- | --- | --- | --- | --- |
| Licence | Apache 2.0 | Apache 2.0 | LTXV open weights, under $10M ARR | LTX-2.x community, under $10M ARR |
| Released | 28 July 2025 | 8 November 2024 | 16 July 2025 | 6 Jan 2026 / 11 Aug 2026 |
| Output | 720p, 24 fps, 5 s | 1360x768, 16 fps, 5 or 10 s | 768x512 up to 1216x704, 24 fps | 4K up to 50 fps, with audio |
| Weights | 10.0 GB fp16, GGUF from 3.4 GB | 76 GB SAT, diffusers from 10 GB | 15.7 GB fp8 + 5.2 GB T5 | 43.3 GB BF16, 21.5 GB INT8, 18.7 GB NVFP4 |
| Card that fits | 8 GB with offloading (ComfyUI), 24 GB official | 10 to 12 GB diffusers, 80 GB SAT | 16 GB card measured, 15.5 GB peak | 24 GB INT8, 32 GB intended |
| Time on a 4090 | 534.7 s (official script) | not published for 4090 | 18.0 s at 768x512 | about 99 s (community) |
| Pick it for | the best open quality per VRAM | lowest VRAM, oldest model | speed and iteration | audio and 4K |

## The line-up in December 2026

**Wan: open weights stop at 2.2.** Alibaba released Wan2.2 on 28 July 2025 under Apache 2.0: T2V-A14B and I2V-A14B, a two-expert mixture with 27B parameters in total and 14B active per step; TI2V-5B, a dense 5B model for text-to-video and image-to-video at 720p and 24 fps; and S2V-14B. Wan-Animate-2 arrived on 7 August 2026, but Wan 2.5 (24 September 2025 preview), 2.6 (16 December 2025), 2.7 (April 2026) and Wan 3.0 (August 2026) have no public weights. Wan 3.0 runs up to 30 seconds in one pass and sells on Alibaba Cloud Model Studio at $0.05, $0.10 and $0.20 per second for 480p, 720p and 1080p; Wan 2.2 is the version local users still install.

**CogVideoX: the open line ends at 1.5.** Zhipu's CogVideoX-2B (6 August 2024), 5B (27 August 2024), 5B-I2V (19 September 2024) and the 1.5-5B pair (8 November 2024, 1360x768, 10-second clips) were all released in 2024. The last major repository event was CogKit on 24 March 2025; CogVideoX-2 and CogVideoX-3 after it are API-only. "CogVideoX locally" in 2027 therefore means CogVideoX1.5-5B: 16 fps, a 224-token prompt limit, English prompts.

**LTX: the fastest release cadence.** LTX-Video 0.9.8 (2B and 13B distilled, 16 July 2025) is video only. LTX-2, open-weighted on 6 January 2026, is 19B: a 14B video stream plus a 5B audio stream, with synchronized sound at up to 4K and 50 fps. LTX-2.3 (5 March 2026) and LTX-2.5 (11 August 2026) are 22B and both include audio; LTX Desktop 1.3.0 (9 October 2026) runs 2.5 Fast locally. The licence is free for commercial use under $10 million in annual revenue and asks for machine-generated labelling.

## VRAM: every number comes with a qualifier

A file size and a VRAM figure are different quantities; video adds activation memory that grows with resolution and frame count.

**Wan 2.2.** The official script asks for at least 24 GB for TI2V-5B and at least 80 GB for the A14B models. In Wan's own runs, TI2V-5B at 720p on an RTX 4090 peaks at 22.9 GB and takes 534.7 seconds for text-to-video; T2V-A14B on an A100 peaks at 41.3 GB at 480p and 59.8 GB at 720p (26.2 and 37.0 GB per card on eight GPUs). Those are measurements of Wan's Python script, not ComfyUI.

ComfyUI's documentation is blunter: "the Wan2.2 5B version should fit well on 8GB vram with the ComfyUI native offloading". The files are 10.0 GB for TI2V-5B fp16, 6.74 GB for the fp8 UMT5 text encoder and 1.41 GB for the Wan 2.2 VAE; each 14B expert is 14.29 GB in the fp8-scaled repackage (28.58 GB in fp16) and uses the Wan 2.1 VAE. GGUF builds put the 5B at 5.4 GB (Q8_0) or 3.4 GB (Q4_K_M), and each 14B expert at 9.65 GB (Q4_K_M), 12.0 GB (Q6_K) or 15.4 GB (Q8_0). Only one expert is active at a time, so a swapping runtime never holds both on the GPU, but the idle one waits in system RAM.

In practice, an 8 GB RTX 3070 Ti ran TI2V-5B fp16 at 1280x704 with 20 steps in 10 minutes 52 seconds (652 seconds), peaking at 7,686 MiB by streaming weights and retrying the VAE decode with tiling. An RTX 5080 16 GB took 228.1 seconds for a 5-second 1280x704 clip and 240.9 seconds capped at 8 GB, so streaming cost about 6 percent; a 4090 run at the same resolution peaked at 24,079 MiB. On an 8 GB RTX 4060 Laptop, A14B fp8 with a 4-step LoRA finished in 250 to 266 seconds against 491 to 524 seconds for the 20-step 5B on the same four prompts.

**CogVideoX.** With every diffusers optimisation on (CPU offload, VAE slicing and tiling), CogVideoX1.5-5B is listed at "from 10 GB" in BF16 (from 7 GB in INT8); the 5B at 5 GB (4.4 GB), the 2B at 4 GB (3.6 GB). The native SAT path wants 76 GB, 26 GB and 18 GB. With optimisations off the card is three to four times faster and needs roughly three times the memory: about 33 GB unoptimised for 1.5-5B, 19 GB with model CPU offload and 11 GB with VAE tiling added. FP8 needs an H100 or newer and a source build, so on a 4090 the diffusers BF16 figures are the ones that apply.

**LTX.** Lightricks publishes no single VRAM figure for LTX-Video. LTX-Video 13B 0.9.8 distilled fp8 is 15.7 GB plus a 5.2 GB fp8 T5 encoder; on an RTX 4090 a 5-second clip peaked at 15.3 to 15.6 GB at 768x512 and 16.4 GB at 1216x704. The 2B fp8 file is 4.5 GB. LTX-2's ComfyUI README asks for a 32 GB+ card; its 19B files are 43.3 GB BF16, 27.1 GB fp8 and 20 GB fp4. LTX-2.5 (22B) needs the custom Gemma 4 12B encoder (15.37 GB INT8, 26.26 GB BF16): the INT8 set is 38.71 GB with a 23.34 GB sampling phase, a 24 GB card with little headroom; the NVFP4 set is 35.93 GB with a 20.56 GB sampling phase, a 16 GB card with streaming, and community GGUF builds reach 16.63 GB at Q2_K with a visible quality cost. The LTX-2.5 page says "min VRAM: 16GB" while the system requirements say 32 GB; both are true for different setups, because LTX Desktop on 16 GB sends prompts to the cloud encoder by default.

The pattern: 8 GB for Wan TI2V-5B with offloading; 16 GB is comfortable for Wan 5B fp16, LTX-Video 13B and quantised A14B; 24 GB for A14B fp8 and LTX-2.5 INT8; 32 GB for LTX-2 fp8; 80 GB for Wan's own A14B script and CogVideoX SAT.

## Speed: 18 seconds against 9 minutes on the same card

All times below are for one clip, with the settings the source used. They are not a controlled benchmark: different GPUs, step counts and offload settings sit in the same table. Read them as what the authors and testers actually saw.

| Model and settings | GPU | Time per clip |
| --- | --- | --- |
| LTX-Video 13B 0.9.8 distilled, 768x512, 121 f, 8 steps | RTX 4090 | 18.0 to 20.2 s (63.2 s cold) |
| LTX-Video 13B 0.9.8 distilled, 1216x704, 121 f, 8 steps | RTX 4090 | 36.5 to 37.1 s |
| LTX-2.5, community optimised pipeline | RTX 4090 | about 99 s |
| Wan 2.2 TI2V-5B, 1280x704, 121 f, 50 steps, official script | RTX 4090 | 534.7 s (Wan table); 667 s independent |
| Wan 2.2 TI2V-5B, 1280x704, 20 steps, ComfyUI | RTX 3070 Ti 8 GB | 652 s |
| Wan 2.2 T2V-A14B GGUF Q4_K_M, 832x480, 81 f, 20 steps | RTX 4090 | 516 s |
| Wan 2.2 I2V-A14B GGUF Q4_K_M + 4-step LoRA, 640x640, 33 f | RTX 4090 | 713 s, 24,070 MiB peak |
| CogVideoX1.5-5B, 5 s, 50 steps | A100 80 GB | about 1,000 s |
| CogVideoX1.5-5B, 5 s, 50 steps | H100 80 GB | about 550 s |
| CogVideoX-5B, 6 s, 50 steps | A100 / H100 | 180 s / 90 s |

The LTX-2 paper gives the cleanest cross-model number: at 121 frames of 720p on an H100 with a single-step Euler solver and CFG 1, Wan 2.2-14B takes 22.30 seconds per diffusion step and LTX-2 takes 1.22 seconds, about 18 times faster. It is LTX's own test on a data-centre card, but the 4090 rows above point the same way: LTX-Video 13B distilled finishes in 18 to 37 seconds where Wan 5B needs four to nine minutes.

The same pattern holds inside the Wan family: a quantised 14B model in 20 steps took 516 seconds, and a 4-step distilled LoRA on the 14B still took 713 seconds because every step swapped experts and the peak reached 24,070 MiB, so the card ran exclusively.

The gap comes down to the latent. Wan 2.2's 5B uses a high-compression VAE at 4x16x16, 64 times overall, which is what lets a 5B model reach 720p on a consumer card; LTX's latent and its 8-step distilled schedule turn the same 121 frames into seconds. CogVideoX1.5-5B renders 81 frames at 1360x768 and 16 fps, four times the compute of CogVideoX-5B by the maintainers' estimate, and its low-VRAM recipe leans on sequential CPU offload, slow by design. Turning optimisations off makes it three to four times faster and three times hungrier for VRAM. The maintainer's answer on the issue tracker was that 1.5-5B "generates a video in about 900 seconds, which is roughly 15 minutes".

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/local-ai-video-generation-2027-wan-2-2-cogvideox-ltx-video-1.png' | relative_url }}" alt="Left top: log-scale bars of seconds per clip, LTX-Video 13B distilled at 18.0 and 36.5 seconds, Wan 2.2 TI2V-5B at 534.7 seconds on an RTX 4090 and 652 seconds on a 3070 Ti, CogVideoX1.5-5B at 1,000 seconds on an A100. Left bottom: bars of the memory each source states, from 10 GB diffusers minimum to 80 GB Wan A14B floor. Right: log-scale bars of USD per 5-second clip from $0.0010 for LTX on an owned 4090 to $1.00 for Wan 3.0 API at 1080p. Bottom strip: payback in GPU-hours a month against the Vast.ai median rental" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Three walls in one view.</strong> Left: seconds per clip on log scale, with the GPU in each label. Bottom left: the memory figure each source states, which is sometimes a measured peak, sometimes a floor and sometimes files on disk (LTX-2.5 BF16, 70.12 GB). Right: one 5-second clip in dollars, from electricity on an owned card to a hosted API. The bottom strip is the monthly GPU-hours a purchase needs to beat renting, from the arithmetic in the next section.</figcaption>
</figure>

## The bill: owned, rented or per second

Electricity is the smallest line once a card is bought and the largest once it is not. I price power at 18.2 cents a kWh, the US residential average in the EIA's September 2026 data, add 100 W for the rest of the desktop to each card's rated power, and use the same December 2026 prices and rental rates as the site's [cloud GPU comparison]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }}).

| One 5-second clip, Wan 2.2 TI2V-5B at 720p | Basis | Cost |
| --- | --- | --- |
| Owned RTX 4090, electricity only | 550 W, 534.7 s | $0.0149 |
| Owned RTX 4090, electricity plus card | $4,799 over 36 months at 90 h a month | $0.2349 |
| Rented RTX 4090, Vast.ai median | $0.46/h | $0.0683 |
| Rented RTX 4090, RunPod Secure Cloud | $0.89/h | $0.1322 |
| CogVideoX1.5-5B, A100 80 GB | $1.09/h, 1,000 s | $0.3028 |
| CogVideoX1.5-5B, H100 | $2.60/h, 550 s | $0.3972 |
| Wan 2.2 API, 1080p | $0.10 per second | $0.50 |
| Wan 2.2 API, 480p | $0.02 per second | $0.10 |
| Wan 3.0 API, 1080p | $0.20 per second | $1.00 |

The LTX row is the outlier: 36.5 seconds on an owned 4090 is 0.0056 kWh, about $0.0010 of electricity per clip, and even with the card spread over 36 months at 90 hours a month it is $0.0160. That is why the speed gap matters more than it looks: at $0.001 a clip you can afford to reroll twenty times while you tune a prompt; at $0.50 per API call you cannot.

The ownership arithmetic is starker for video because a fast card is used for long stretches. An RTX 4090 at $4,799 costs $133.31 a month over 36 months before electricity. Owning instead of renting at the Vast.ai median of $0.46 an hour saves $0.36 an hour after power, so the card pays itself back at about 370 hours a month, or 12.3 hours a day. The RTX 5090 at $6,499.99 against $0.61 an hour lands in the same place: 371 hours a month. The used RTX 3090 at $1,608 needs 118 hours; the used RTX 4060 Ti 16 GB at $684 needs 46 (it is slower per clip, so treat that as generous). Rule of thumb: rent a 4090 for $0.46 an hour or own a used 3090; a new 4090 or 5090 is a full-time render box.

One more line is missing from the table: API prices per second of finished video include the failed takes. Wan 2.2 at 1080p is $0.50 for 5 seconds, about seven times a rented 4090 at $0.46 an hour. For a few clips a month the API wins on convenience; for a hundred the rental wins; for thousands the card wins if it has the memory. For a 16 GB card bought for images, see [which VRAM tier you can actually live with]({{ '/best-budget-gpus-local-ai-vram/' | relative_url }}) and the [out-of-memory fix ladder]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }}), which applies to video too; the [folder guide]({{ '/folder-model-management-comfyui-invokeai/' | relative_url }}) keeps the files in order.

## Quality per gigabyte, and the traps I would watch

- **Wan 2.2 A14B is the quality pick when it fits.** The 14B mixture spends more parameters on the denoising path, and its 720p output is what community guides compare with closed models. The price is memory: 14.29 GB per fp8 expert, a 6.74 GB text encoder and an 80 GB official floor.
- **GGUF is not a free lunch.** A July 2026 comparison put Q8_0 at about 99 percent of fp8 quality, Q6_K at 98, Q5_K_M at 97, Q4_K_M at 95 and Q3_K_M at 92, with face drift below Q5_K_M. It also reports 720p 81-frame 4-step times on a 4090 of 83 seconds for Q4_K_M and 95 for Q8_0: the smaller files are only slightly faster.
- **LTX-Video 0.9.8 is video only.** LTX-2.x adds synchronized audio; the trade is a 22B model whose text encoder alone is nearly a full 16 GB card.
- **Offload flags are not optional.** On the 4090 official run, the documented command finished all 50 steps and died at the VAE decode with 2.19 GiB free and 24,037 MiB at peak; setting PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True let it finish in 667 seconds. A 24 GB card running TI2V-5B has less than 500 MiB to spare.
- **Resolutions are fixed per model.** Wan TI2V-5B accepts 1280x704 or 704x1280 and nothing else; the 14B models accept 480x832 and 1280x720. You cannot drop resolution to save memory on the 5B the way you can with an image model.

## Which one I would install in January 2027

- **8 to 12 GB card:** LTX-Video 0.9.8 13B distilled (or 2B on 8 GB) in ComfyUI with the 8-step schedule; it finishes in seconds and lets you fail fast.
- **16 GB card:** Wan 2.2 A14B fp8-scaled with the two LightX2V 4-step LoRAs, or Q4_K_M GGUF for 12 to 16 GB; expect 4 to 10 minutes per clip.
- **24 GB card:** the same plus Wan TI2V-5B fp16 for the official 720p path, and LTX-2.5 NVFP4 or INT8 if you want audio.
- **32 GB card:** LTX-2.x in fp8, the configuration Lightricks intends.
- **80 GB or rented A100/H100:** Wan's own A14B script and CogVideoX1.5-5B in SAT.

The workbench side is in the [ComfyUI vs InvokeAI vs Forge 2027 comparison]({{ '/comfyui-vs-invokeai-vs-forge-2027/' | relative_url }}) and the [2026 two-tool comparison]({{ '/comfyui-vs-invokeai-2026/' | relative_url }}); cloud batch cost is in [the cloud GPU comparison]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }}) and the [local vs cloud breakdown]({{ '/local-gpu-vs-cloud-gpu-cost-breakdown/' | relative_url }}).

## Actionable Next Steps

1. Write down the card first: 8 to 12 GB, LTX-Video 0.9.8 distilled; 16 GB, Wan 2.2 A14B fp8 with 4-step LoRAs or Q4_K_M; 24 GB, add Wan TI2V-5B fp16 and LTX-2.5 NVFP4.
2. Measure your own clip: run one 720p clip and sample nvidia-smi every half second. If the peak is within a gigabyte of capacity, the next purchase is memory, not speed.
3. For a 24 GB card, set PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True before the Wan 5B run and expect the card to be exclusive.
4. Use the payback line: a new 4090 or 5090 needs about 370 hours a month to beat a $0.46 to $0.61 rental; below that, rent or buy a used 3090.
5. Keep prompts, seeds and settings beside the model file, as the [prompt and failure tracking workflow]({{ '/obsidian-prompt-failure-tracking-reruns/' | relative_url }}) does; video rerolls cost minutes.

Before you install:

- [ComfyUI vs InvokeAI vs Forge in 2027]({{ '/comfyui-vs-invokeai-vs-forge-2027/' | relative_url }})
- [Local AI GPU VRAM & Power Cost Guide]({{ '/local-ai-gpu-vram-power-cost-guide/' | relative_url }})
- [How to Fix ComfyUI Out-of-Memory Errors]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }})
- [RunPod vs Vast.ai vs Modal for ComfyUI]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }})
- [Best Budget GPUs for Local AI (8 to 16 GB VRAM)]({{ '/best-budget-gpus-local-ai-vram/' | relative_url }})
- [Folder & Model Management for ComfyUI and InvokeAI]({{ '/folder-model-management-comfyui-invokeai/' | relative_url }})

Sources read 19 December 2026. Wan 2.2 README, Hugging Face model cards, ComfyUI Wan 2.2 docs and the 28 July 2025 launch post; Alibaba Cloud Model Studio pricing and the November 2026 Wan version comparison; CogVideoX model card, README and issue tracker; NexGPU and Biegao notes on CogVideoX diffusers memory; LTX-Video model card, the LTX-2 paper (arXiv 2601.03233, Table 1), LTX-2.5 model page and release notes; Quantslant LTX-Video RTX 4090 test (1 November 2026); OpenClaw and smeltcore LTX-2.5 file listings (24 September 2026); Pixelrope Wan 2.2 notes (4 December 2026); ComputingForGeeks (15 December 2026); Alexander Harte 8 GB test (16 October 2026); VRAM16 capped test (27 October 2026); iconic18 and lilting RTX 4060 tests; wan27.org GGUF comparison (10 July 2026); EIA September 2026 electricity price; the desk's December 2026 GPU price and rental articles. Arithmetic: cost_model.py.

<p class="callout"><strong>The kits this desk sells around local video:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> keeps one shared model library for ComfyUI and InvokeAI and the vault that records which prompt ran on which card; the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the batch-side validator and APNG builder for sets that start life as generated stills; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> packages both (saves $3).</p>
