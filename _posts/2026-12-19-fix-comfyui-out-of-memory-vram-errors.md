---
layout: post
title: "How to Fix ComfyUI Out-of-Memory (VRAM) Errors Without Buying a New GPU"
description: "The error names a node, not a cause. Here is how to read a CUDA out-of-memory message in ComfyUI, why the old --lowvram advice stopped working in v0.16, and the eight fixes I try in order, cheapest first."
date: 2026-12-19 09:00:00 +0900
categories: ["Local AI"]
permalink: /fix-comfyui-out-of-memory-vram-errors/
image: /assets/img/og-comfyui-oom.png
hero_image: /assets/img/posts/hero-comfyui-oom.png
hero_alt: "A memory bar for a 16 GB card filled with OS, ComfyUI, SDXL weights, text encoders and activations, with the requested allocation drawn as a hatched block just past the ceiling"
hero_caption: "The card was not empty. It had 210 MB free and a 512 MB request, which is a different problem from being out of memory."
tags: ["comfyui", "vram", "out-of-memory", "troubleshooting", "local-ai"]
---
The graph worked on Tuesday. On Thursday, after an update you do not remember agreeing to, it fails thirty seconds in with a wall of red text about CUDA and a node you have never clicked on. You did not change the resolution. You did not add a model. The card is the same card.

This is the most common shape of a ComfyUI out-of-memory error in 2026, and it is not a memory shortage. It is a management problem: something allocated badly, something stayed resident that should have been freed, or something reserved a block that no longer exists. A 24 GB card fixes it by brute force, which is why so many people buy one and never learn what happened.

Here is the order I work through, from free to painful.

## First: which memory ran out

There are two memories and the fixes do not overlap.

**VRAM** is the card. It fails fast and loud, with `torch.OutOfMemoryError: CUDA out of memory`, while your desktop keeps working and ComfyUI prints a stack trace naming a node.

**System RAM** is the motherboard. It fails slowly: Windows thrashes, the machine freezes for ten seconds at a time, and ComfyUI dies with a `MemoryError`, gets killed by the OS, or ends in a black screen. If your symptom is "everything got slow and then it crashed", no GPU flag will help you.

Watch both at once next time. In a terminal:

```bash
nvidia-smi --query-gpu=memory.used,memory.total --format=csv -l 1
```

In Task Manager, open Performance, then GPU, and watch **Shared GPU memory** rather than the dedicated number. That pool is system RAM the driver is using as overflow. If it climbs while a render runs, you are already in the slow path: the four minutes instead of forty seconds is a model being copied across the PCIe bus on every step.

## Second: read the numbers in the error

A CUDA OOM message has four useful numbers in it, and people read only the first.

```
torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 512.00 MiB.
GPU 0 has a total capacity of 15.86 GiB of which 210.12 MiB is free.
Of the allocated memory 12.20 GiB is allocated by PyTorch,
and 3.10 GiB is reserved by PyTorch but unallocated.
```

- **Tried to allocate**: the size of the single block that failed. 512 MiB next to a large reserved figure means fragmentation; 6 GiB means a model.
- **Free**: what the driver had left.
- **Reserved but unallocated**: memory PyTorch holds but cannot use as one piece. Over 1 GB, this is the answer, and it has nothing to do with capacity.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/comfyui-oom-by-stage.png' | relative_url }}" alt="Four diagnostic cards for Load Checkpoint, CLIP Text Encode, KSampler and VAE Decode, each with the error text it produces, the reason and the fix" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>The node in the traceback is a symptom, not a verdict.</strong> Each stage of a graph has its own memory regime, so the same error text points to four different fixes. The KSampler card is the one worth reading twice, because a 512 MiB request next to 3.1 GiB of reserved memory is never a capacity problem.</figcaption>
</figure>

## The fix ladder, cheapest first

### 1. Close what is holding the card

A browser playing a video can hold 500 MB to 2 GB. Discord's overlay, a Wallpaper Engine background, the OBS preview window, a second ComfyUI tab someone forgot about: all of it counts against the same 16 GB. On Windows, check Settings, System, Display, Graphics, and make sure Chrome is not set to run on the high-performance GPU unless you need it to.

This costs you nothing and it is the fix about a third of the time, which is why it is first.

### 2. Reserve headroom the OS can actually use

ComfyUI keeps a small buffer free by default (400 MB on Linux, 600 MB on Windows). If your workflow peaks near the card's ceiling, that buffer is not enough, and the process dies at the moment the driver needs a few hundred megabytes for the desktop.

```bash
python main.py --reserve-vram 1.5
```

On builds with dynamic VRAM enabled, `--vram-headroom 2` is the flag whose behaviour matches what you want: it keeps that much free counting what other applications are using, not just what ComfyUI thinks it allocated.

### 3. Turn on expandable segments

If the message says the reserved-but-unallocated number is large, this is the fix, and it is a single environment variable set before launch:

```bash
# Linux / macOS
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# Windows, in the .bat file you launch from
set PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
python main.py --reserve-vram 1.5
```

It lets the allocator merge adjacent free blocks instead of insisting on one contiguous reservation. Fragmenting a session is normal: you generate at 1024, try 832, go back to 1024 with a bigger batch, and the allocator ends up with holes. This makes the holes reusable.

### 4. If it broke after an update, disable dynamic VRAM

Since v0.16, ComfyUI loads models with a dynamic VRAM manager by default on NVIDIA cards (and on AMD with ROCm 7.14 and later, with PyTorch 2.8 or later). It probes the card at runtime and moves weights around to fit; the startup log says `DynamicVRAM support detected and enabled` when it is active.

It is a good system with one bad week: on some cards the probing itself causes allocation failures on graphs that worked the day before. Same workflow, same settings, OOM after an update is the signature. Try:

```bash
python main.py --disable-dynamic-vram
```

The flag prints a deprecation warning and will not be around forever, but while the bug is open it is the difference between a working evening and a lost one.

This also explains why half the advice online is stale. **`--lowvram` does nothing when dynamic VRAM is on.** Its own help text says so. Every guide written before v0.16 tells you to add it, and on a current build you can add it all day without a change. `--novram`, `--highvram`, `--gpu-only` and `--cpu` all turn dynamic VRAM off as a side effect, which is why people report that "novram fixed it": it did not fix the capacity, it switched off the manager.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/comfyui-oom-ladder.png' | relative_url }}" alt="A table of eight fixes with the memory each one buys, a bar showing its speed cost, and the situation each one is meant for" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Climb only as far as the error forces you.</strong> Rungs one to four cost nothing but a flag. By rung seven you are trading quality for capacity, which is the point where the honest answer might be a different model rather than a different card.</figcaption>
</figure>

### 5. Cut the ask, not the model

If you are 300 MB over, do not quantise anything. Encode the prompt with the text encoder in fp8 (`--fp8_e4m3fn-text-enc`) and change nothing else. If the OOM lands in the sampler, drop the latent from 1024 to 832 and upscale after: SDXL at 832 with a 1.5x second pass looks better than 1024 with a spilled model.

Batch size is the other lever, and it is usually already 1.

### 6. Stop keeping models warm

`--disable-smart-memory` makes ComfyUI unload a model before loading the next instead of holding it in VRAM. That is the fix for the OOM that happens at a handover: SDXL finishes, the upscaler loads, and the peak is both of them at once. `--cache-none` goes further and re-runs every node on every run, which costs time and saves memory.

### 7. Quantise or tile

GGUF checkpoints at Q4 or Q5 are the honest way to run Flux on 8 or 12 GB, and the quality difference at Q5_K_M is smaller than the difference between a good and a bad seed. For the decode, let ComfyUI tile: a normal VAE Decode node already retries in tiles when it runs out, and the log line `Warning: Ran out of memory when regular VAE decoding, retrying with tiled VAE decoding` means it worked. Only act if the retry fails too.

### 8. The last rung

`--novram` puts almost all weights in system RAM. `--cpu-vae` moves the decode to the CPU, which is slow enough that you can watch it. Both will get a set finished at 2 a.m., and neither is a way to work. If you live here, the problem is the card, and the buying guide in this batch covers what to replace it with.

## The Windows-specific trap nobody mentions

On Windows, the NVIDIA driver will happily let a CUDA allocation spill into system memory instead of failing. That sounds helpful and it is the worst setting in the stack: instead of an error you can fix, you get a render that takes five times as long and a machine that stutters. Open the NVIDIA Control Panel, Manage 3D Settings, Program Settings, pick python.exe, and set **CUDA - Sysmem Fallback Policy** to "Prefer No Sysmem Fallback". Now it fails fast, with a real error, at the real cause. You will see more crashes and finish more work.

Two more Windows details that cost people whole evenings:

**The pagefile.** If you are deliberately offloading to system RAM, Windows needs somewhere to put it. A fixed pagefile of 32 to 64 GB on an NVMe drive prevents the "system RAM out of memory" crash that looks like a ComfyUI bug and is not.

**The TDR timeout.** A long CPU decode can trip the display driver's timeout and reset it, killing the run. Raising `TdrDelay` in the registry to 60 seconds is a two-minute change that saves the 40-minute render.

## When it is not ComfyUI at all

A few failures wear the same costume:

- **The model switched to the integrated GPU.** On a laptop, ComfyUI can land on the iGPU and report an OOM with a total capacity of 2 GB. Check the total capacity in the error against the card you think you have.
- **A custom node is holding tensors.** Preview nodes, image comparers and anything that caches a batch keep memory alive between runs. Restart ComfyUI after a failed run before trying again, and if a specific pack is always involved, update it.
- **A second server is running.** A forgotten terminal or a Jupyter notebook with a model loaded takes gigabytes without showing a window.

## The habit that prevents all of this

Keep a launch file. Mine is a `run-comfyui.bat` next to the portable build, with the flags that suit my card commented in and out:

```bat
set PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
python main.py --reserve-vram 1.5 --fp8_e4m3fn-text-enc
```

And keep one known-good copy of the portable build, models linked by `extra_model_paths.yaml`, that you never update. When an update breaks a graph the night before a deadline, you launch the copy, finish the job, and debug on Monday. That habit has saved me more time than any upgrade, and it costs one folder.

The card is not the problem most of the time. The graph grew, the manager changed, or a browser tab is holding two gigabytes. Check those three before you open a store page.
