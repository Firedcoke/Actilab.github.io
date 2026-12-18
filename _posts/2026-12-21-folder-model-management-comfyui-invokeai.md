---
layout: post
title: "Complete Folder & Model Management Guide for ComfyUI and InvokeAI"
description: "One model library, two tools, four installs and a 400 GB mess. The folder layout, the exact config for each app, the link type to use on Windows, and a naming convention that survives six months."
date: 2026-12-21 09:00:00 +0900
categories: ["Workflows"]
permalink: /folder-model-management-comfyui-invokeai/
image: /assets/img/og-model-library.png
hero_image: /assets/img/posts/hero-model-library.png
hero_alt: "Three duplicate 40 GB model folders on the left and a single shared library on the right with four programs reading it"
hero_caption: "Three installs, 120 GB of the same weights. One library, one backup, one name per file."
tags: ["comfyui", "invokeai", "models", "folder-structure", "deduplication", "workflow"]
---
There is a moment in every local AI setup when you realise you have downloaded the same 11.9 GB Flux checkpoint four times. Once for the portable ComfyUI build, once when you tried the desktop app, once for InvokeAI, and once more after a disk cleanup because you could not remember which folder was the real one. Mine arrived as `flux1-dev-fp8 (1).safetensors`, sitting in `D:/Downloads`, dated three weeks earlier.

That file is a symptom, not a mistake. Both programs treat their models folder as a database, and neither one is wrong to do it. The problem is that two databases holding the same 400 GB is not a workflow, it is a bill. What follows is the layout I have run for a year across four installs and two machines, and the exact configuration lines that make it work.

## The rule: one folder per model type, one name per file

Everything else follows from that sentence. The library is a plain folder, outside every application directory, with subfolders that match how the tools index models:

```
D:/AI/models/
  checkpoints/          full base models (sdxl, sd15, pony)
  diffusion_models/     Flux and other split UNet-only files, including GGUF
  text_encoders/        T5, CLIP-L, CLIP-G
  vae/                  standalone VAEs
  loras/                LoRAs and LyCORIS
  controlnet/           ControlNet and T2I adapters
  upscale_models/       ESRGAN, 4x-UltraSharp, SwinIR
  clip_vision/          vision towers for IP-Adapter
  embeddings/           textual inversion
  style_models/         style adapters
```

Why outside the application folder: a portable ComfyUI update replaces files under its own directory, and anything you put there has to be re-explained to every new copy. A library at `D:/AI/models` survives updates, reinstalls, and the day you move to a new machine by copying one folder.

Why per type rather than per model family: because that is what the loaders index. A Flux LoRA and an SDXL LoRA are both LoRAs and belong in the same folder; the base model is recorded in the file's metadata and in the name, not in the directory path.

## ComfyUI: one yaml, and it lives outside the app

ComfyUI reads `extra_model_paths.yaml` from its own root directory (the portable build ships `extra_model_paths.yaml.example`; copy it and drop the `.example`).

```yaml
actilab:
  base_path: D:/AI/models
  checkpoints: checkpoints
  loras: loras
  vae: vae
  controlnet: controlnet
  upscale_models: upscale_models
  clip_vision: clip_vision
  embeddings: embeddings
  diffusion_models: diffusion_models
  text_encoders: text_encoders
```

Three things that trip people up here:

**`unet` and `diffusion_models` are the same folder.** Older guides and older example files call it `unet`. Current builds show it as `diffusion_models` in the UI. Both keys work; pick one and be consistent, or you will eventually have two folders with the same files.

**The file must be at the root of that ComfyUI install.** Copy it into every new build, and keep your master copy in the library folder (`D:/AI/models/extra_model_paths.yaml`) so a fresh install is a copy and a restart.

**ComfyUI Desktop is different.** It keeps its config at `%APPDATA%/ComfyUI/extra_models_config.yaml`, and has a Storage tab in the app that writes the same file. Use the tab, then verify the file exists: I have had the tab silently not save on a build that was mid-update.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/model-wrong-folder-symptoms.png' | relative_url }}" alt="A table of seven model types filed in the wrong folder, each with the symptom it produces and the folder it belongs in" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>The folder is the index.</strong> A file in the wrong place is not corrupt, it is invisible, and the symptom usually appears in a node that has nothing to do with the mistake. If a loader will not list a file you know exists, check the folder before you check the download.</figcaption>
</figure>

## InvokeAI: its own layout, one setting to move it

InvokeAI keeps a root directory containing `models/`, `outputs/`, `databases/`, `workflows/` and `invokeai.yaml`. The models folder can be moved with a single key:

```yaml
# invokeai.yaml, in the InvokeAI root
models_dir: D:/AI/invokeai-models
```

InvokeAI is more rigid about the layout inside `models/` than ComfyUI is, because its Model Manager records every file in a database with a type, a base model and a variant. That database is why you should not rearrange its folders by hand: a file moved outside the app is an orphaned record, and the app will list a model that no longer exists.

The two features that make this manageable:

- **Scan models folder.** In Manage, Models, the button lists files already present in `models_dir` so you can register them without re-downloading. This is how you adopt a folder you copied from another machine.
- **Clean up orphaned models.** Same menu. It lists folders in `models_dir` with no database record, with file count and size, so you can delete what InvokeAI does not know about instead of guessing.

One more InvokeAI detail with a real disk cost: `models/.convert_cache`. It holds converted copies of models (fp8 storage, merged variants) and it grows quietly. On my install it reached 40 GB before I noticed. Clear it when the library changes shape; InvokeAI will rebuild what it needs.

So I do not point InvokeAI at the ComfyUI tree. I keep a second folder (`D:/AI/invokeai-models`) and link the big files into it. Which brings us to links.

## Links: junction, symlink, hardlink

You have three ways to make one file appear in two places, and they are not interchangeable.

| Type | Command | Works across drives | Needs admin | Space used |
| --- | --- | --- | --- | --- |
| Directory junction | `mklink /J link target` | Yes (local volumes) | No | None |
| Symbolic link | `mklink /D link target` | Yes | Yes, or Developer Mode | None |
| Hard link | `mklink /H link target` | No, same volume only | No | None |

On Windows, **junctions** are the ones to use for folders: no admin rights, work across local drives, and both applications see a normal directory. **Hard links** are better for individual files on the same volume because they survive a rename of the target and are invisible to applications; but two files on different drives cannot share one. **Symlinks** are the general-purpose answer on macOS and Linux (`ln -s`), and on Windows they need either an elevated prompt or Developer Mode turned on in Settings.

The practical layout I use:

```
C:/Users/me/invokeai/models/stable-diffusion  ->  junction to D:/AI/models/checkpoints
C:/Users/me/invokeai/models/lora              ->  junction to D:/AI/models/loras
C:/Users/me/invokeai/models/vae               ->  junction to D:/AI/models/vae
```

InvokeAI now reads the same files ComfyUI reads, with no second copy and no scan after every download, and adding a checkpoint means putting it in one place. The only thing to remember is that deleting through the link deletes the real file, in both apps.

## Names: six fields, in the same order

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/model-file-naming.png' | relative_url }}" alt="A filename broken into family, variant, precision, flavour and revision fields, with five naming rules and the sidecar files that should sit beside a model" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>The filename is the interface.</strong> It is what you read in a dropdown at 2 a.m., and it is the only metadata that survives a copy, a link and a backup. The sidecar files are what keep the trigger words and the base model attached to it.</figcaption>
</figure>

My convention is `family-variant-precision-flavour-revision.extension`, lowercase, hyphen separated:

```
sdxl-juggernaut-xl-v10-fp16.safetensors
flux1-dev-fp8-e4m3fn-v2.safetensors
flux1-dev-q4_k_s-gguf.gguf
sd15-banana-line-lora-v3.safetensors
```

It is not beautiful. It is sortable, greppable, and it answers the three questions you actually ask: which base model is this for, what precision is it, and is this the version my workflow expects. The revision field is the one that saves you. Two files that differ only in precision are not interchangeable, and a workflow that points at `flux1-dev-fp8` will silently produce worse output if you swap in `q4_k_s` to save space.

Keep the sidecars beside the file. `.preview.png` is the thumbnail both tools show in their dropdowns, `.civitai.info` is the JSON with the base model and trigger words, and the `.json` beside a LoRA holds the training metadata. If you download through Civitai's own downloader button it writes all three; if you download by hand, save the description somewhere or you will lose the trigger word that makes the LoRA work.

## Finding the duplicates you already have

Before you restructure anything, find out what you are actually storing. Same size first, then hash, because hashing 400 GB takes an hour and comparing sizes takes a second:

```bash
# 1. list everything with size, biggest first
find /d/AI -type f \( -name "*.safetensors" -o -name "*.gguf" -o -name "*.ckpt" \) \
  -printf "%s\t%p\n" | sort -rn > models.txt

# 2. show only the sizes that appear more than once
cut -f1 models.txt | uniq -d > dup-sizes.txt

# 3. hash just those candidates
while read -r size; do
  grep -P "^$size\t" models.txt | cut -f2 | xargs -d '\n' sha256sum
done < dup-sizes.txt | sort > dup-hashes.txt
```

On Windows, `Get-FileHash` does the same job and PowerShell can group by hash. What you are looking for is pairs of identical hashes with different paths. In my library, the first run found 61 GB of exact duplicates across three installs, which paid for the afternoon it took to set this up.

## What to back up, and what to re-download

The weights are replaceable. The workflows are not.

- **Back up:** `workflows/`, `extra_model_paths.yaml`, `invokeai.yaml`, the InvokeAI `databases/` folder, your prompt files, and any custom node you patched by hand.
- **Do not back up:** `checkpoints/`, `diffusion_models/`, `.convert_cache`, `outputs/` (unless a client paid for it), `__pycache__`.
- **Do keep a manifest:** a CSV of filename, size, sha256 and source URL. When a drive dies, the manifest is what lets you rebuild 400 GB in an evening instead of a week of guessing which version of a checkpoint you had.

A monthly habit that takes ten minutes: run the duplicate script, check the five largest files, and delete anything you have not opened in three months. Models you never load are the only part of this setup that grows without asking.

<p class="callout"><strong>The setup from this guide, scripted:</strong> <code>setup_model_library.py</code> creates the folder tree, writes <code>extra_model_paths.yaml</code> and links InvokeAI to the same files, and <code>audit_library.py</code> produces the duplicate, misfiled and naming report. Both scripts are in the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault ($9)</a>, together with the Obsidian vault for prompts and projects and the daily backup snippet. The sticker build and validation scripts are the other half; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> includes both kits for $18 ($21 bought separately).</p>
