---
layout: post
title: "ComfyUI vs InvokeAI vs Forge in 2027: VRAM, Speed & Batch Pipeline Comparison"
description: "ComfyUI 0.49.2, Forge Neo 2.34 and InvokeAI 7.0.0 on the same files: 6.71 s SDXL ties, ComfyUI 2x faster when a 19 GiB model meets 16 GB, and the batch API of each."
date: 2027-01-25 10:00:00 +0900
categories: ["Local AI", "Tools"]
permalink: /comfyui-vs-invokeai-vs-forge-2027/
image: /assets/img/og-comfyui-vs-invokeai-vs-forge-2027.png
hero_image: /assets/img/posts/hero-comfyui-vs-invokeai-vs-forge-2027.png
hero_alt: "Three cards: ComfyUI 6.75 s per Z-Image Turbo image on a 16 GB card against Forge Neo 13.4 s; Forge Neo 13.9 GiB peak VRAM against ComfyUI 15.5 GiB; InvokeAI 7 at 4.27 s warm SDXL on an RTX 4090 against ComfyUI 3.95 s"
hero_caption: "Three tools, three December 2026 releases: ComfyUI 0.49.2, Forge Neo 2.34 and InvokeAI 7.0.0. They tie when SDXL fits; the gap opens when a 19 to 28 GiB model has to run on 16 GB."
tags: ["comfyui", "invokeai", "forge-neo", "vram", "batch-processing", "api", "local-ai"]
---
Three local image tools are still standing in January 2027. Automatic1111 stopped at v1.10.1 in July 2024 and the original Forge's main branch has had no commit since 26 June 2025, while the work moved on: Forge Neo released 2.34 on 11 December 2026, InvokeAI shipped 7.0.0 on 6 December, and ComfyUI has been at v0.49.2 since 16 December. Choosing a workbench is no longer a question of which one can make a picture. The questions that decide a studio's week are three: what stays in VRAM when a 19 to 28 GiB model meets a 16 GB card, how many seconds an image takes when the model fits and when it does not, and whether a Python script can submit 24 jobs and collect the results without a browser.

My December two-tool comparison ([ComfyUI vs InvokeAI in 2026]({{ '/comfyui-vs-invokeai-2026/' | relative_url }})) covered where a workflow lives. This one adds Forge Neo and stays on the three things that show up on the invoice: memory, measured speed on the same files, and the batch pipeline each tool exposes.

## Quick verdict


| | ComfyUI 0.49.2 | Forge Neo 2.34 | InvokeAI 7.0.0 |
| --- | --- | --- | --- |
| SDXL 1024, 30 steps, 16 GB card | 6.71 s | 6.71 s | not in that test |
| Z-Image Turbo, 16 GB card | 6.75 s | 13.4 s | not in that test |
| SDXL warm, RTX 4090 | 3.95 s | not in that test | 4.27 s |
| Peak VRAM on that SDXL run | 9,892 MiB | not in that test | 14,828 MiB |
| Batch entry point | POST /prompt, then /history | POST /sdapi/v1/txt2img with --api | POST /api/v1/queue/default/enqueue_batch |
| Pick it when | 24 poses in a script | one to four images in a form | editing one image for an hour |

One sentence per column. ComfyUI is a server with a viewer attached: it ties Forge Neo when models fit, runs up to twice as fast when they do not, and a Python loop drives 24 jobs through one endpoint. Forge Neo is the form-based A1111 experience with lower peak VRAM, but it moves weights for 7 to 9 seconds per image when the model overflows the card. InvokeAI 7 is a studio for mask-and-repaint work, with the heaviest VRAM footprint on the same SDXL file.

## The line-up in December 2026


**Automatic1111 is out and the original Forge is frozen.** Forge's original repository had its last main-branch commit on 26 June 2025 and only carries engines for SD 1.5, SD 2, SDXL, SD 3.5, Flux and Chroma. Its continuation is Forge Neo, maintained by Haoming02 in `sd-webui-forge-classic` where the default branch is `neo` (the name says classic; the branch is the active one). Forge Neo shipped 2.32 on 10 November, 2.33 on 21 November, 2.33.1 on 5 December and 2.34 on 11 December 2026 (preset system rewritten, PyTorch updated, clean reinstall recommended). Its README asks for Python 3.13 and PyTorch 2.15 (torch 2.15.0+cu134) on CUDA 13.

**ComfyUI ships weekly.** v0.46.0 was the build in the RTX 4090 test below and v0.49.2 arrived on 16 December 2026; the 16 GB benchmark pinned v0.41.3 in October. The raw REST and WebSocket API has no compatibility guarantee across releases, so pin the build your script was tested against.

**InvokeAI 7.0.0 arrived on 6 December 2026**, after 6.14.4 on 3 November 2026. The notes are mostly memory work: working memory is measured per model, a failed generation gives its VRAM back, a LoRA patch that could strand about 5 GB is fixed, fp8 checkpoints no longer keep their whole file in RAM, and two opt-in switches arrived for RTX 30-series and newer: `int8_compute` (1.3 to 2x faster denoising on an RTX 4090) and SageAttention (FLUX.1 dev FP8 at 1024 drops from 13.8 to 12.7 seconds; SDXL at 1024 from 3.2 to 3.1).

## VRAM: what each tool keeps on the card


Z-Image Turbo is 11.5 GiB of model plus a 7.5 GiB text encoder, 19 GiB together; Qwen-Image 2512 fp8 is 19 GiB plus an 8.7 GiB encoder, about 28 GiB. Neither fits a 16 GB card, so each tool chooses which layers stay on the GPU and when the rest moves.

**ComfyUI keeps its unload counter at zero.** In a 16 GB benchmark (RTX 4070 Ti SUPER, PyTorch 2.13, no xformers or attention patch), ComfyUI v0.41.3 logged "dynamic VRAM loading" and "async weight offloading with 2 streams", and from the first image on reported "0 models unloaded": it streams weights instead of unloading models. The peak sits near the ceiling, 15.5 GiB of the 16 GB card with Z-Image and with Qwen-Image, against 13.9 and 14.2 GiB for Forge Neo. On an RTX 4090 with SDXL base at 1024 and 30 steps, ComfyUI v0.46.0 peaked at 9,892 MiB and idled at 396 MiB, about 5 GB below InvokeAI 7.

**Forge Neo trades peak for motion.** Its backend keeps six VRAM states and decides per model how much to move; the visible control is the GPU Weights slider under Settings, System, default 1. The flags that matter on a tight card are `--cuda-malloc`, `--cuda-stream` (async weight offloading), `--pin-shared-memory`, `--expandable-segments` and `--pynvml` (helps prevent a freeze when another program uses the GPU); `--lowvram` exists but is not required. On an RTX 4090 with Flux 2 Dev TN1, Forge idled at 16 GB against 18 GB for ComfyUI and peaked at 21 GB against 22 GB. On an 8 GB RTX 3060 Ti with Flux 2 Dev, a July 2026 test put Forge at 14 images an hour against 12 for ComfyUI.

**InvokeAI 7 caches and streams.** `enable_partial_loading` is on by default: a model that does not fit keeps as many layers on the GPU as fit and streams the rest from RAM, so the vendor VRAM figure is a minimum for good speed, not a pass-fail line. Three `invokeai.yaml` settings shape it: `device_working_mem_gb` (default 3, VRAM kept free for computation; raise it first when a VAE decode runs out), `reserve_vram_gb` (default 0) and `max_cache_ram_gb` (unset, sized by Invoke; 13.63 GB on a 31 GB host). Invoke's "VRAM in use" counts weights only: on SDXL it reported 5.04 GB in use while `nvidia-smi` peaked at 13,160 MiB for Juggernaut-XL and 14,828 MiB for the base checkpoint. Vendor minimums are 8 GB VRAM with 16 GB RAM for SDXL, 10 GB with 32 GB for FLUX.1, and 12 GB with 32 GB for FLUX.3 Klein.

| InvokeAI 7, RTX 4090 24 GB | Cold s | Warm s | nvidia-smi peak | Vendor min VRAM / RAM |
| --- | --- | --- | --- | --- |
| SD 1.5 (512 x 512, 30 steps) | 2.88 | 1.26 | 4,132 MiB | 4 GB / 8 GB |
| SDXL (1024, 30 steps) | 8.87 | 4.21 | 13,160 MiB | 8 GB / 16 GB |
| FLUX.1 schnell nf4 (1024, 4 steps) | 8.78 | 2.78 | 12,050 MiB | 10 GB / 32 GB |
| Z-Image Turbo Q4 (1024, 9 steps) | 17.73 | 5.57 | 10,924 MiB | 8 GB / 16 GB |
| FLUX.3 Klein Q8 (1024, 16 steps) | 12.98 | 6.58 | 11,212 MiB | 12 GB / 32 GB |
| Qwen-Image 2.1 Turbo int8 (1024, 8 steps) | 11.39 | 5.24 | 15,994 MiB | 16 GB / 32 GB |

## Speed: a tie when the model fits, a gap when it does not


The 16 GB test from 18 October 2026 ran ComfyUI v0.41.3, Forge Neo (commit f7f23149) and the original Forge (commit dfdcbab6) with 12 fixed prompts and 3 seeds, 36 paired images per tool and model, interleaved blocks with the server restarted between blocks, and one outside stopwatch around each HTTP request. Same files, same seeds, same settings.

| RTX 4070 Ti SUPER 16 GB | ComfyUI | Forge Neo | Forge (original) | diffusers |
| --- | --- | --- | --- | --- |
| SDXL 1024, 30 steps | 6.71 s | 6.71 s | 6.76 s | 6.85 s |
| Z-Image Turbo 1024, 8 steps (19 GiB) | 6.75 s | 13.4 s | not supported | 15.8 s |
| Qwen-Image 2512 fp8 1328, 20 steps (28 GiB) | 75.7 s | 96.0 s | not supported | no baseline |

With SDXL, which fits entirely in 16 GB, the three tools tie: the ComfyUI-to-Forge-Neo ratio is 1.004 (interval 0.997 to 1.007). With Z-Image Turbo, ComfyUI took 6.75 seconds and Forge Neo 13.4, a ratio of 0.506. With Qwen-Image fp8, 75.7 against 96.0 seconds, 21 percent less time on ComfyUI. With the same seed, ComfyUI and Forge Neo produced practically the same image (CLIP averages 30.0 to 30.9 for every tool).

The logs show where the seconds went. On every image, Forge Neo writes three "Moving model(s) has taken X seconds" lines: with Z-Image a median 7.2 seconds per image against a 6.6-second gap; with Qwen-Image 9.4 seconds of the 20.3-second gap. Cold start: Z-Image 24 to 29 seconds from launch to first image on ComfyUI against 37 to 55 on Forge Neo, Qwen-Image 100 to 121 against 127 to 147, SDXL 10 to 23 on all three.

One trap is worth stealing: ComfyUI caches the output of any node whose inputs did not change, so the first smoke-test image came back in 0.05 seconds because the warm-up shared its prompt and seed. In a batch that is an advantage for repeat prompts and a false speed number when timing one.

On the RTX 4090 with SDXL base at 1024 and 30 steps, InvokeAI 7 took 7.13 seconds cold and 4.27 warm against ComfyUI v0.46.0 at 8.65 cold and 3.95 warm: Invoke is about 1.5 seconds faster cold, ComfyUI a third of a second faster warm, and ComfyUI's peak VRAM is about 5 GB lower (9.9 versus 14.8 GiB). A two-week Windows test on the same card with Flux 2 Dev TN1 and JuggernautXL v9 found the same shape: a single Flux 2 image took 11.2 seconds in ComfyUI, 10.8 in Forge and 11.4 in SwarmUI; a 32-image SDXL batch took 4:12, 4:38 and 4:18.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/comfyui-vs-invokeai-vs-forge-2027-1.png' | relative_url }}" alt="Left: grouped bars on an RTX 4070 Ti SUPER 16 GB show SDXL at 6.71 seconds for ComfyUI and Forge Neo and Z-Image Turbo at 6.75 against 13.4 seconds. Right top: Qwen-Image 2512 fp8 on the same card at 75.7 seconds for ComfyUI and 96.0 for Forge Neo. Right bottom: SDXL on an RTX 4090, warm time 3.95 seconds for ComfyUI against 4.27 for InvokeAI 7, and peak VRAM 9,892 MiB against 14,828 MiB. Bottom strip: the batch endpoint of each tool" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Fits means tie; overflow means ComfyUI.</strong> Left and top right: the same files, seeds and settings on one 16 GB card (Efraingaray, October 2026). Bottom right: two tools on SDXL base, RTX 4090 (ComputingForGeeks, November 2026). The bottom strip is the one HTTP call that starts a batch in each tool.</figcaption>
</figure>

## Batch pipelines: one job, one HTTP call


| | ComfyUI | Forge Neo | InvokeAI 7 |
| --- | --- | --- | --- |
| Start headless | `python main.py --disable-auto-launch` | `python launch.py --api` (or `--nowebui`) | `invokeai-web` |
| Port | 8188 | 7860 with UI, 7861 with --nowebui | 9090 |
| Auth | none, loopback | none; `--api-auth user:pass` | sign-in on, Bearer token |
| Submit | POST /prompt with an API-format graph | POST /sdapi/v1/txt2img | POST /api/v1/queue/default/enqueue_batch |
| Batch | one graph per job; loop client-side | batch_size x n_iter | runs, plus batch data into node fields |
| Collect | GET /history/{prompt_id}, /view, WS /ws | images[0] as base64 | poll queue item, then GET /api/v1/images/i/{name}/full |
| Gotcha | node cache can return an old result | HTTP 200 even when a model name is wrong | a saved workflow is not executable |

**ComfyUI: the server is the product.** It starts an HTTP server on 127.0.0.1:8188 on every launch; `--disable-auto-launch` stops it opening a browser, `--port` moves it and `--listen 0.0.0.0` exposes it. Export the workflow in API format ("Export (API)"), edit node inputs, and post the graph. A valid submission returns a `prompt_id` and its queue position; an invalid one returns `error` and `node_errors`. Read `GET /history/{prompt_id}` and download from `/view`; pass a `client_id` and use `/ws?clientId=...` for live progress; `GET /object_info` returns every node's input schema. The node IDs below are defaults of the text-to-image workflow (prompt node 6, sampler node 3); yours come from the export.

```python
import json, urllib.request, uuid
HOST = "127.0.0.1:8188"
CLIENT = str(uuid.uuid4())

def queue(graph):
    body = json.dumps({"prompt": graph, "client_id": CLIENT}).encode()
    req = urllib.request.Request("http://" + HOST + "/prompt", data=body,
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as r:
        return json.load(r)["prompt_id"]

template = json.load(open("workflow_api.json"))
for i, pose in enumerate(poses, start=1):
    graph = json.loads(json.dumps(template))
    graph["6"]["inputs"]["text"] = pose["prompt"]
    graph["3"]["inputs"]["seed"] = 41000 + i
    print(i, queue(graph))
```

Twenty-four poses are 24 POSTs with a shared base seed plus the index, so a failed pose can be re-run alone. Comfy Cloud exposes a newer API v2 (`POST /api/v2/jobs`); the local routes above are what the numbers here come from.

**Forge Neo: the familiar API, with sharp edges.** Without `--api` the `/sdapi/v1/*` routes are missing; `--api` keeps the UI and adds them, while `--nowebui` starts an API-only service (7861 unless you pass `--port`), and `--api-auth user:pass` adds basic auth. Responses carry base64 images in `images[]` and an `info` string. Batch repeats live in the request (`batch_size: 4` with `n_iter: 2` is eight images), but the server processes one job at a time, and wrappers on 8 GB cards keep batch size at 1 because concurrency triggers out-of-memory errors. The edge that costs hours: `/sdapi/v1/txt2img` returns HTTP 200 even when the model or sampler name is wrong and generates with defaults. Check names against `/sdapi/v1/sd-models` and `/sdapi/v1/samplers` first.

```python
import base64, json, urllib.request

def txt2img(base, prompt, seed, out):
    body = {"prompt": prompt, "negative_prompt": "text, watermark",
            "steps": 28, "cfg_scale": 6.0, "width": 1024, "height": 1024,
            "sampler_name": "DPM++ 2M", "scheduler": "Karras", "seed": seed,
            "batch_size": 1, "n_iter": 1}
    req = urllib.request.Request(base + "/sdapi/v1/txt2img",
                                 data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as r:
        images = json.load(r)["images"]
    open(out, "wb").write(base64.b64decode(images[0]))
```

**InvokeAI 7: capable, but a graph payload.** Its HTTP API is the one the app uses, and in 7.0 sign-in is on by default (`multiuser` default true), so calls need `Authorization: Bearer <token>`. A saved workflow is not executed directly: enqueue an executable graph with `POST /api/v1/queue/default/enqueue_batch`, whose `batch` carries `graph`, `runs` and optional batch data that substitutes values into named node fields (`node_path`, `field_name`, `items`). Poll `GET /api/v1/queue/default/i/{item_id}` for `completed`, `failed` or `canceled`, read `session.results`, then download from `GET /api/v1/images/i/{image_name}/full`. Version 7 reconciles a submission whose acknowledgement was lost, and catches up missed completion events every 15 seconds. The maintainers call the REST API a contract for Invoke itself, not a stable public API.

**For a 24-pose batch**, ComfyUI is the least friction: a JSON file, one POST per pose, one history lookup. Forge Neo suits single jobs or an existing A1111 script; InvokeAI can do it, but the graph payload is a morning of work and its queue contract is the most likely to change.

## Headless does not mean open to the network


All three bind to loopback by default, and that default is the security model. ComfyUI has no authentication of its own; `--listen 0.0.0.0` publishes an endpoint that can queue arbitrary graphs to anyone who can reach the port. Forge's `--api-auth` is one shared credential, and Invoke's bearer token protects a server that still expects to be inside your network. On a rented GPU or a LAN box, use Tailscale or a reverse proxy with TLS, or `--api-auth` plus a firewall rule. Pin the version next to the script: the 16 GB benchmark nearly ran against a production ComfyUI on port 8188 before the tester moved the pinned build to 8288.

## Which one I would install in January 2027


- **24 poses, one variable changed, run tonight while I sleep:** ComfyUI with the Python loop above. Its speed does not fall off a cliff when a model has to stream, and the batch is a file plus 24 POSTs.
- **A 6 to 8 GB card and a form I already know:** Forge Neo. It has the lower peak VRAM and was the only one of the three that a June 2026 comparison got to render SDXL at 1024 on a 6 GB card without an out-of-memory error.
- **One image edited for an hour, mask and repaint:** InvokeAI 7. The canvas is the reason it exists.
- **Both ComfyUI and Forge Neo:** one model library, two readers, no second 40 GB copy ([folder and model management guide]({{ '/folder-model-management-comfyui-invokeai/' | relative_url }})).

If you are still choosing a card, the [VRAM, power and cost guide]({{ '/local-ai-gpu-vram-power-cost-guide/' | relative_url }}) does the monthly bill and [Best Budget GPUs for Local AI Image Generation]({{ '/best-budget-gpus-local-ai-vram/' | relative_url }}) covers the 8, 12 and 16 GB tiers. If a run dies with an out-of-memory error, [How to Fix ComfyUI Out-of-Memory Errors]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }}) is the fix ladder, and when cloud cards look cheaper than a purchase, [RunPod vs Vast.ai vs Modal for ComfyUI]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }}) is the price check.

## Actionable Next Steps


1. Measure before choosing: sample `nvidia-smi` peak during a 1024 render of your largest checkpoint. If the gap to capacity is under a gigabyte, peak VRAM decides before speed does.
2. For batch work, pick ComfyUI and pin the version; export the API workflow, write the 24-pose loop, and record the tool version beside it so an update cannot silently change the graph schema.
3. For forms and single images, use Forge Neo with `--api`, check `/sdapi/v1/sd-models` and `/sdapi/v1/samplers` first, and add `--pynvml` on Windows so another program's VRAM use does not freeze the system.
4. For iterative editing, use InvokeAI 7; on a 16 GB card raise `device_working_mem_gb` first when a VAE decode runs out, and read `nvidia-smi` peaks rather than Invoke's "in use" number.
5. Never expose a headless API to the open network: keep it on loopback, or behind a private network or `--api-auth`, and treat the GPU port like a shell.

Before you choose:

- [ComfyUI vs InvokeAI in 2026: Which Local AI Image Tool Should You Actually Use?]({{ '/comfyui-vs-invokeai-2026/' | relative_url }})
- [How to Batch-Process 24+ Consistent Character Stickers with AI (Workflow & Specs)]({{ '/batch-process-24-consistent-character-stickers/' | relative_url }})
- [How to Fix ComfyUI Out-of-Memory (VRAM) Errors Without Buying a New GPU]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }})
- [Complete Folder & Model Management Guide for ComfyUI and InvokeAI]({{ '/folder-model-management-comfyui-invokeai/' | relative_url }})
- [RunPod vs Vast.ai vs Modal: Which Cloud GPU Is Actually Cheaper for ComfyUI]({{ '/runpod-vs-vast-ai-vs-modal-comfyui/' | relative_url }})

Versions: Automatic1111 v1.10.1 (27 July 2024), original Forge main-branch last commit (26 June 2025), Forge Neo 2.32 to 2.34 and its README, ComfyUI changelog v0.41.3 to v0.49.2, InvokeAI 7.0.0 notes and v7 docs. 16 GB speed and VRAM: Efraingaray, 18 October 2026 (36 paired images per model). RTX 4090 SDXL and six-family table: ComputingForGeeks, November 2026. RTX 4090 Flux 2 and JuggernautXL: Apatero, 21 July 2026; 8 GB RTX 3060 Ti and 6 GB RTX 3050: the same test and local-llm.net, June 2026. API routes and flags: ComfyUI server routes, the Forge API guide, and the InvokeAI v7 Workflow Execution and Multi-User API guides. All read 19 December 2026.

<p class="callout"><strong>The tools this desk sells around the three workbenches:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the batch-side validator and APNG builder for 24-pose sets, the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> keeps one shared model library for ComfyUI and Forge and the vault that records which prompt ran on which card, and the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> packages both (saves $3).</p>
