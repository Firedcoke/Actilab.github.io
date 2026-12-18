---
layout: post
title: "One model library, two apps: the Obsidian vault that remembers every prompt"
description: "One shared folder for every ComfyUI and InvokeAI model, linked instead of copied, plus the Obsidian vault where prompts, projects and failures live. Kit 02 in one post: 33 files, 2 scripts, 17 notes and 5 templates."
date: 2026-12-18 18:00:00 +0900
categories: ["Local AI", "Workflows"]
permalink: /creator-vault-shared-models-obsidian-prompts/
image: /assets/img/og-kit-creator-vault.png
hero_image: /assets/img/posts/hero-kit-creator-vault.png
hero_alt: "Kit 02 cover banner: an Obsidian prompt note with its front matter fields and prompt text beside the headline one model library, one vault that remembers"
hero_caption: "Kit 02 in one frame: a prompt note from the vault, with the eight fields that make it findable and the Failures section that keeps the lesson."
tags: ["comfyui", "invokeai", "obsidian", "models", "prompts", "kits", "workflow"]
---

Two leaks quietly cost a one-person AI studio time every week. One is disk space: ComfyUI and InvokeAI each expect their own `checkpoints`, `loras` and `vae` folders, so the same 12 GB model gets stored twice, and once there are two copies one gets a rename and the other gets re-downloaded. The other leak is memory: the prompt that worked in November is still sitting in a chat window, with no note of the settings that made it work or the ones that failed first.

Kit 02 is both fixes in one download. The library half keeps every model once, in one folder that both applications read. The vault half is an Obsidian vault where each prompt is a note with the fields that make it findable six weeks later.

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;" src="{{ '/assets/videos/actilab-model-library-intro.mp4' | relative_url }}"></video>

## The library: one folder outside both apps

`setup_model_library.py` creates a plain folder tree at the path you give `--root`, for example `D:/AI/models`: ten model-type folders (`checkpoints`, `diffusion_models`, `text_encoders`, `vae`, `loras`, `controlnet`, `upscale_models`, `clip_vision`, `embeddings`, `style_models`) plus `_inbox` for downloads and `_docs` for licence texts and source URLs. It lives outside the application folders on purpose: a portable ComfyUI update replaces files under its own directory, while a library outside survives updates, reinstalls and a move to a new machine.

Run it without `--apply` and it prints the whole plan and writes nothing:

```bash
python3 scripts/setup_model_library.py --root "D:/AI/models"
```

Add `--apply --comfyui ... --invokeai ...` and it does three things:

1. **ComfyUI** writes `extra_model_paths.yaml` into the library (the master copy) and into the ComfyUI root, with `is_default: true` so the folders appear in the normal loaders rather than an extra menu. The file is additive: your existing Model folder keeps working, and deleting the yaml is the whole undo.
2. **InvokeAI** gets links from its own model folders to the library instead of a second copy. On Windows the script calls `mklink /J` to make directory junctions (no admin rights needed); on Linux and macOS it uses symlinks. It also prints the `models_dir:` line for `invokeai.yaml` as the alternative.
3. **Nothing is overwritten:** a folder that already has files in it is reported as not linking, not merged. Moving the existing models into the library is a step you do once, on purpose.

The naming rule is part of the setup: `family-variant-precision-flavour-revision.extension`, lowercase and hyphenated, like `flux1-dev-fp8-karras-v1.safetensors`. The filename is the interface: it is what you read in a dropdown at 2 a.m., and the only metadata that survives a copy, a link and a backup.

## The audit: duplicates, misfiled files, bad names

`audit_library.py` reads the library and reports three things, in the order they save disk:

| Check | How | Why it matters |
| --- | --- | --- |
| duplicates | same byte size, then a hash of the head, middle and tail of each file | full hashing of 40 GB takes an afternoon; this takes a minute |
| misfiled | the filename says one type, the folder says another | a file in the wrong folder is not corrupt, it is invisible |
| names | spaces, uppercase, underscores, `(1)` suffixes, uppercase extensions | what you will misread when you are tired |

It writes the full report to CSV or JSON on request, and with `--fail-on-duplicates` it exits with code 1, so a scheduled run can tell you when the library has started drifting.

## The vault: prompts, projects and failures

<figure>
  <video controls playsinline preload="metadata" style="width:100%;border-radius:12px;display:block;" src="{{ '/assets/videos/actilab-prompt-vault-intro.mp4' | relative_url }}"></video>
  <figcaption>The vault in ten seconds: loose notes sorted into stacks, and a notebook where the links between them hold.</figcaption>
</figure>

The vault is a working Obsidian folder, not a demo with empty directories. It has folders numbered from `00 Home` to `06 References`, 17 notes, five templates wired to the Templates plugin, and an `.obsidian` config that arrives with the attachment path (`06 References/_files`), daily notes and templates already switched on.

Every prompt note carries the same eight front matter fields:

```yaml
---
id: prompt--character-lock      # the filename, so links never rot
task: character-lock            # the search key: ten hyphenated tasks, no tags
model: sdxl, flux-dev           # what it actually ran on, not what should work
rating: 5                       # written after a run
runs: 38                        # incremented by use
last_run: 2026-12-14
ref: "[[ref--character-sheet]]" # the image this prompt needs
tags: [prompt]
---
```

The body is fixed too: the prompt in one fenced block with no comments inside it, then `## Why it works`, `## Failures` and `## Variants`. The `## Failures` section is the one that earns the template: it is the only part you cannot get back from the internet. The vault ships with four real prompt notes filled in this way (character lock, pose sheet, cut-out review, thumbnail brief), three snippets and two workflows.

The index is a query, not a document: `prompts.index.md` runs a Dataview query over `02 Prompts`, so it cannot fall out of date with the notes it lists. Dataview is optional; without it, the note gives you the exact search strings to type instead. Next to it sit a project board with dates on it, a twenty-minute weekly review, and a delete rule: rated 2 or below with no runs in 60 days goes, and so does a rated 3 note left unopened for a year. That rule is what keeps the library small enough to trust.

## What is in the ZIP

The download is 33 files, version 1.0:

- `scripts/setup_model_library.py` and `scripts/audit_library.py`: two scripts, standard library only
- `vault-template/`: 17 notes, 5 templates and the `.obsidian` config, ready to open as a vault
- `README.md`, `LICENSE.txt`, `CHANGELOG.md`

It needs Python 3.10+ for the two scripts (no third-party packages) and Obsidian 1.4+ for the vault. No models are included: the kit is the library structure, the configs and the notes, and the weights are yours.

**Kit 02 — Local AI & Obsidian Creator Vault, $9 one-time:** <https://wingzz.gumroad.com/l/creator-vault>

Shipping a sticker set instead? Kit 01 turns 24 drawings into LINE and OGQ-ready files, with APNG and a validator that fails the build: <https://wingzz.gumroad.com/l/sticker-pipeline> ($12)
