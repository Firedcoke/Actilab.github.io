---
layout: post
title: "Clean Alpha Edges for Stickers: BiRefNet vs Rembg vs Photoshop Batch Pipeline"
description: "A sticker store does not reject a mask for being soft. It rejects the white halo, the semi-transparent rim and the thin line cut in half. How BiRefNet, rembg's edge flags and a Photoshop Action compare on alpha edges, plus an alpha audit script that prints numbers instead of opinions."
date: 2027-02-13 10:00:00 +0900
categories: ["Local AI", "Tools"]
permalink: /clean-alpha-edges-stickers-birefnet-rembg-photoshop/
image: /assets/img/og-sticker-alpha-edges.png
hero_image: /assets/img/posts/hero-sticker-alpha-edges.png
hero_alt: "Three cards comparing BiRefNet, rembg edge flags and a Photoshop batch Action on sticker alpha edges"
hero_caption: "Removing the background is one job. Cleaning the edge is the one the store checks."
tags: ["stickers", "alpha", "birefnet", "rembg", "photoshop", "background-removal", "pipeline"]
---
Every sticker set I have shipped failed my own review in the same two places: a drawing that was off-model, and an edge that looked clean on my white canvas and dirty in a chat bubble. The second failure is the sneaky one. A background remover can score well on a benchmark and still hand you a sticker with a pale rim that is invisible in the editor and obvious on a dark theme.

That is why the tool choice matters less than the edge policy. BiRefNet, rembg and Photoshop all remove backgrounds; they differ in what they leave along the boundary, and each has a specific lever for the boundary itself. This is how the three compare on the four defects a sticker store actually punishes, what flags and Photoshop commands fix each one, and a small script that measures the alpha before anyone argues about taste.

## Quick verdict

| | BiRefNet (local model) | Rembg CLI | Photoshop batch |
| --- | --- | --- | --- |
| What it is | segmentation model family; weights released under MIT; 1024 x 1024 inference (HR 2048, V2 up to 12160) | Python runner around ONNX models; MIT tool; `rembg p` processes a folder | Select Subject or Remove Background, Select and Mask, Actions and Batch |
| Edge output | soft, well-shaped alpha; `-dc` cleans colour | `-dc` colour only, `-a` and `-vm` shape, `-ppm` binary alpha | Decontaminate Colors, Layer > Matting > Remove White Matte and Defringe; editable masks |
| Batch | `rembg p -m birefnet-general in/ out/` | one command plus flags | one Action replayed on a folder; no per-image decisions |
| Cost | $0, your own CPU or GPU time | $0 | $22.99/month single app or $19.99/month Photography plan (US, Nov 2026) |
| Best for | the first pass on illustration stickers | flag-driven, scriptable edge policy | hand-fixing the frames a number flagged |

The one-line version: run BiRefNet through rembg for the first pass, choose `-dc` or `-ppm` as the edge policy, and keep Photoshop for the last few frames that fail a numeric check.

## What "clean alpha" means on a sticker

A PNG stores straight (non-premultiplied) alpha: every pixel has R, G, B and a coverage value from 0 to 255. On a soft edge the renderer produced a blend of foreground and background:

`captured = alpha * foreground + (1 - alpha) * background`

When you make that pixel semi-transparent, the background colour is still mixed into its RGB. Put the sticker on a dark chat bubble and the old white background shows up as a pale halo around the line art. That is the entire halo problem in one line: removing the background is not the same operation as cleaning the edge.

Four defects matter for a sticker set:

1. **Colour fringe.** The background colour surviving in edge pixels. White is the usual culprit because renders come on white; green grass and blue walls do the same thing.
2. **Semi-transparent rim.** Pixels with alpha between 1 and 254. Your editor may anti-alias them one way and the store's chat app another; on a dark theme a 1-pixel rim is visible at 370 x 320.
3. **Edge shape.** Stair-stepped or wobbly boundaries, and thin lines or hair cut through by the mask. This is a shape error, not a colour error, and no colour fix repairs it.
4. **Stray islands and holes.** A speck of background kept inside the outline, or a bite taken out of a light-coloured part of the character.

Flat sticker art has one extra wrinkle: line work is thin, and stores composite your PNG on their own colours. A mask that looks perfect on white can carry a grey fringe that only appears on charcoal.

## BiRefNet: soft, shaped alpha from an MIT-licensed model

BiRefNet comes from the paper "Bilateral Reference for High-Resolution Dichotomous Image Segmentation" (CAAI AIR 2024, arXiv 2401.03407) and the ZhengPeng7/BiRefNet repository. The repository's commercial-use note says the released weights may be used commercially under the MIT License, without having to comply with the training-dataset terms; the BiRefNet-V2 checkpoints add Meta's DINOv3 License for the embedded backbone, which permits commercial use with its own restrictions (the author's own assessment, not legal advice). For a store whose output is sold, that licence note is a practical reason to start here.

The family has grown beyond the original model. The repository lists BiRefNet general at 1024 x 1024 inference, BiRefNet_HR and BiRefNet_HR-matting trained at 2048 x 2048, and BiRefNet_dynamic trained on sizes from 256 x 256 to 2304 x 2304. **BiRefNet-V2** was released in November 2026 (paper arXiv 2611.11272): native inference up to 12160 x 12160, and much lighter training; its released weights cover the paper's benchmark tasks, and the author says the general-use weights of BiRefNet (v1, the family rembg ships) remain the ones to use in applications. On DIS5K at 1024 x 1024 on an RTX 5090, the README's numbers are: V2 standard .936 maxF at 18.4 FPS using 3.2 GB, V2 lite .911 at 34.1 FPS using 2.0 GB, and the earlier BiRefNet .896 at 15.3 FPS using 3.5 GB. For 370 x 320 stickers, resolution is not the bottleneck; the soft, well-shaped alpha is the reason to use it.

Inside rembg the family is reached with `-m`: `birefnet-general`, `birefnet-general-lite`, `birefnet-general-fp16`, `birefnet-portrait`, `birefnet-dis`, `birefnet-hrsod`, `birefnet-cod`, `birefnet-massive`, `birefnet-dynamic`. For flat character stickers on a plain background, `birefnet-general` and `birefnet-general-lite` are the two to test; `isnet-anime` is rembg's older anime-specific model and is worth one slot in a bake-off, not the default.

## Rembg: the flags that decide your edge

Rembg (danielgatis/rembg, MIT) is a CLI, Python library, HTTP server and Docker image around ONNX models. One current fact changes how Korean and global sticker sellers should call it: the README now lists **`bria-rmbg`** (BRIA RMBG-2.0, about 1.02 GB) as the default model, and its model card says the weights require a **paid agreement for commercial use**. Rembg itself is MIT; model weights carry their own licences. So always pass a model explicitly, for example `-m birefnet-general`, before feeding it paid work. The README also lists `ben3` (about 434 MB, faster and lighter than birefnet-general, with a DINOv3 encoder licence attached), which is another candidate for your five-image test.

Rembg's "Choosing an edge mode" section is the part that matters for stickers. There are four ways to turn a mask into a cutout, and they are alternatives, not layers:

| Mode | Flag | Fixes edge colour | Refines mask shape | Cost |
| --- | --- | --- | --- | --- |
| Naive | default | no | no | free |
| Decontaminate | `-dc` | yes | no | negligible |
| Alpha matting | `-a` | yes | yes | slow |
| ViTMatte | `-vm` | yes | yes | slower; about 110 MB extra for the default small checkpoint, about 380 MB for the base one |

What the flags actually do, from the README:

- **`-dc` changes colour, never coverage.** It estimates the true foreground colour and writes that instead of the blended pixel; the alpha channel is untouched. The cost is negligible next to model inference, so it can stay on for a whole batch.
- **`-a` already decontaminates internally**, so `-dc` is ignored when `-a` is on. The closed-form solver re-estimates coverage along genuinely soft edges; on some images it fails to converge, and rembg falls back to a decontaminated cutout.
- **`-vm` (ViTMatte) predicts alpha with a network** instead of solving it. It recovers wispy strands that `-a` clips and cannot fail to converge, at the cost of speed and a checkpoint download. The default is `small-distinctions-646`; `base-distinctions-646` is about 2.5 times slower.
- **`-ppm` (post-process mask) thresholds the mask into a fully binary alpha**, leaving no semi-transparent pixels at all. The README notes that combining `-ppm` with `-dc` is pointless because there is nothing left to correct. It also means you cannot run both flags on the same pass and expect `-dc` to have done anything.

The guidance the README itself gives is worth repeating: newer models (`birefnet-*`, `isnet-general-use`, and `bria-rmbg` where its licence fits) already produce a soft, well-shaped alpha, so reach for `-dc` first and try `-a` only if the edge shape is wrong. For flat sticker art, that means `-dc` or `-ppm` will be your edge policy in almost every case; `-a` and `-vm` are for hair and fur, which stickers rarely have.

```
pip install "rembg[cpu,cli]"                        # or "rembg[gpu,cli]" with onnxruntime-gpu
rembg p -m birefnet-general in/ out/                # model only
rembg p -m birefnet-general -dc in/ out/            # colour decontamination, alpha untouched
rembg p -m birefnet-general -ppm in/ out/           # binary alpha, no semi-transparent rim
rembg i -m birefnet-general -om in.png mask.png     # mask only, for your own compositor
```

`rembg p` is the folder batch; `rembg i` is one file; `-w` watches a folder for new files; `-om` returns only the mask. In Python, `new_session("birefnet-general")` followed by `remove(..., session=session)` reuses a loaded model across a list of files if you need logic beyond flags.

## Photoshop: the batch is an Action, and the fix is manual

Photoshop's edge tools are the most controllable and the least automatic. The route in current Photoshop is to select the layer, run **Remove Background** from Quick Actions (also on the Contextual Task Bar or in the Discover panel's Quick Actions), or **Select > Subject** when you want a selection you can add to or subtract from before you mask. Then open **Select and Mask** (Ctrl+Alt+R) for the boundary itself.

The control that matters for halos is **Decontaminate Colors** with its Amount slider. It replaces the background colour bleeding into edge pixels with colour from nearby subject pixels. Because it has to add new pixels, it limits the output to a new layer or a new document; choose "New Layer with Layer Mask". The "Remember Settings" checkbox keeps your settings for the next image; without it, each run starts from defaults. For art taken off a plain white or black background, the direct commands under **Layer > Matting** are often faster than the dialog: **Remove White Matte**, **Remove Black Matte**, **Defringe** and **Color Decontaminate**.

To batch, record an **Action** in the Actions panel with the steps that replay reliably (Remove Background, the matting command, the save or export) and run **File > Automate > Batch** with Source "Folder" and Destination "Folder". The setup the help page describes includes telling Batch to ignore the recorded Open command so it works on the folder you pick, and to include subfolders if your set is organised that way. The honest caveat: an Action replays clicks without understanding the image. It does well on consistent framing and lighting, and on the seventh file with a different silhouette it silently produces a wrong mask. Interactive Select and Mask steps are the least reliable to record, so test the Action on one copy, then on a sample folder, and inspect the results. Remove Background is an ordinary command and can be recorded; the rest of the edge work may need a human.

Photoshop is subscription-only: the US list price in November 2026 was $22.99 a month for the single-app plan (annual plan, billed monthly; $263.88 a year prepaid) and $19.99 a month for the Photography plan, which includes Lightroom. For a 24-sticker set once a month that costs more than the rest of the pipeline combined. The reason to pay is the last 10 percent of frames, and any typography or layout work you do in the same file.

## Head-to-head on the four defects

| Defect | BiRefNet via rembg, model only | Rembg `-dc` and `-ppm` | Photoshop Action plus manual |
| --- | --- | --- | --- |
| White halo on a dark theme | soft alpha helps, but the white is still mixed into edge RGB | `-dc` corrects the colour, alpha is not changed | Decontaminate Colors, or Remove White Matte and Defringe; the most control |
| Semi-transparent rim (alpha 1-254) | model output usually keeps a 1-2 px soft rim | `-ppm` thresholds to binary alpha; `-dc` does not touch coverage | apply the mask and threshold it, or paint the mask at 100 percent |
| Thin line cut or wobbly shape | strong on general art; occasional thin strokes lost | `-a` or `-vm` when the shape is wrong; slow, may fall back | Refine Edge brush and a hand-edited mask; most accurate, most time |
| A 24-frame set in one run | `rembg p -m birefnet-general in/ out/` | same command plus `-dc` or `-ppm` | Action plus Batch, with a manual review of every frame |

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/sticker-alpha-edges-1.png' | relative_url }}" alt="Diagram of the sticker alpha pipeline: BiRefNet first pass, rembg edge flags, a binary alpha decision, a Photoshop manual fix for failures and a numeric alpha audit, with a comparison matrix of which flag fixes colour fringe and which fixes shape" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>One edge, three levers.</strong> The model gives the shape of the mask, `-dc` fixes the colour inside the edge without changing coverage, `-ppm` turns coverage into 0 or 255, and `-a` or `-vm` goes back to the mask shape. The audit at the end decides which pass a frame needs; Photoshop is the fallback, not the pipeline.</figcaption>
</figure>

## Measure the edge instead of squinting at it

A checkerboard preview adapts your eye to a grey rim within seconds. Numbers do not adapt. This Pillow script prints the figures I check for every sticker: the mode, the semi-transparent share, the opaque bounding box and the opaque share.

```python
# alpha_audit.py - print numbers, not opinions
import sys
from PIL import Image

def audit(path):
    im = Image.open(path)
    if im.mode != "RGBA":
        print(f"{path}: mode {im.mode}, not RGBA")
        return
    a = im.getchannel("A")
    w, h = im.size
    n = w * h
    opaque = semi = clear = 0
    for v in a.tobytes():
        if v == 255:
            opaque += 1
        elif v == 0:
            clear += 1
        else:
            semi += 1
    bbox = a.getbbox()
    print(f"{path}: {w}x{h} RGBA | opaque {opaque} ({opaque / n:.1%}) | "
          f"semi {semi} ({semi / n:.2%}) | clear {clear} | bbox {bbox}")

for p in sys.argv[1:]:
    audit(p)
```

How I read the output:

- **Semi-transparent share.** On hard-edged sticker art, a share above about 1 to 2 percent usually means a soft rim survived. On soft art, it tells you how much rim the store's compositor will see.
- **Opaque bounding box.** If the bbox touches x = 0, y = 0, the width or the height, the art is clipped by the canvas or too close to the edge.
- **Opaque share falling between passes.** If the model output was 31 percent opaque and the export is 27 percent, something eroded the alpha or thresholded too early.
- **Mode and size.** A store wants RGBA at an exact canvas size; a file that opens in "P" or "RGB" mode has no transparency at all.

After the numbers, make one contact sheet of the whole set on three backdrops (white, charcoal and checkerboard) and look once. A single bad frame stands out on the sheet faster than it would across 24 file opens. Then check the store's canvas and file limits: LINE's static sticker is 370 x 320, the main tab is 240 x 240 and the tab icon is 96 x 74, and every PNG has to sit under the store's file-size cap. The kit's validator checks those sizes and prints pass or fail per file.

## The pipeline I run for a 24-set

1. **Generate or draw at 2x** the target size on a plain light background, full character inside the frame, with generous margins.
2. **First pass:** `rembg p -m birefnet-general in/ cut/`. The model gives a soft, well-shaped alpha.
3. **Pick the edge policy from the audit**, not from taste: `-dc` when the only issue is a coloured fringe; `-ppm` when the semi-transparent rim is the issue; `-a` or `-vm` only when the shape itself is wrong.
4. **Compose to the store canvas** (370 x 320, with a safe margin), then run `alpha_audit.py` on all 24 files and render the three-backdrop contact sheet.
5. **Fix only the failures.** A Photoshop Action for the frames that need a mask edit, or re-running one image with another model or flag. Never re-run the whole set for one frame.
6. **Export and record.** Flat PNGs plus a validator summary, and a line in the release notes saying which flag each frame used.

Steps 4 to 6 (canvas sizes, the border cut that preserves a white body, halo removal for dark themes, the APNG builder and the validator) ship with the Sticker Pipeline kit, which is what the earlier [24-sticker batch workflow]({{ '/batch-process-24-consistent-character-stickers/' | relative_url }}) and the [background remover comparison]({{ '/ai-background-removers-upscalers-compared/' | relative_url }}) were written alongside. The kit is the part that repeats the same edge policy for every set; the bake-off is yours because only you know your art.

## Actionable Next Steps

1. Pick five of your own worst stickers (white fluff, thin lines, dark outlines) as the bake-off set before changing anything.
2. Install rembg and compare `-m birefnet-general`, `-m birefnet-general-lite` and `-m isnet-anime`; never leave the default `bria-rmbg` on commercial work without its licence.
3. Add `-dc` for colour fringe or `-ppm` for binary alpha to the batch command; reach for `-a` or `-vm` only when the edge shape is actually wrong.
4. Run `alpha_audit.py` on every output and inspect one three-backdrop contact sheet per set.
5. If you use Photoshop, record one Action for Remove Background plus Remove White Matte or Decontaminate Colors, test it on a sample folder, and keep it for the failures.
6. Write the flags and the audit numbers into the release notes so the next set repeats the same edge policy.

Sources, read on 19 December 2026:

- [BiRefNet repository](https://github.com/ZhengPeng7/BiRefNet) - paper, MIT licence note and commercial-use statement, model variants, BiRefNet-V2 speed figures
- [BiRefNet-V2 repository](https://github.com/ZhengPeng7/BiRefNet-V2) and [paper](https://arxiv.org/pdf/2611.11272) - native high resolution and GPU memory figures
- [BiRefNet paper](https://arxiv.org/pdf/2401.03407) - Bilateral Reference for High-Resolution Dichotomous Image Segmentation, CAAI AIR 2024
- [rembg repository](https://github.com/danielgatis/rembg) - CLI subcommands, edge modes, `-dc`, `-a`, `-vm`, `-ppm`, model list and licences, default `bria-rmbg`
- [BRIA RMBG-2.0 model card](https://huggingface.co/briaai/RMBG-2.0) - licence requiring a paid agreement for commercial use
- [Adobe Photoshop help: batch-process files](https://helpx.adobe.com/photoshop/desktop/automate-tasks/process-a-batch-of-files/batch-process-files.html) - Actions, Batch, source and destination folders
- [Sweepcut: remove a background in Photoshop or a whole folder](https://sweepcut.com/guides/remove-background-photoshop-mac/) - Remove Background route, Action and Batch steps checked 27 October 2026
- [How much does Photoshop cost in 2026](https://artblast.co/how-much-does-photoshop-cost/) - single app $22.99/month, Photography plan $19.99/month, US list prices November 2026
- [The 64th: Adobe Photoshop pricing](https://the64th.com/adobe-photoshop/) - plans checked 5 November 2026

Model behaviour, flags and prices change; re-run your bake-off set after a major model or app version. Licence notes quoted from the BiRefNet repository are the author's assessment, not legal advice; check the licence of the exact weights you use before you sell the output.

<p class="callout"><strong>The pipeline these edges feed into:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> is $12 and includes the canvas presets, border cut, de-halo, APNG step and validator used above. The folder layout, prompt notes and model library behind it are the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> at $9, and both together are the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle at $18</a>.</p>
