---
layout: post
title: "How to Batch-Process 24+ Consistent Character Stickers with AI (Workflow & Specs)"
description: "Making one cute sticker is easy. Shipping 24 that read as the same character, survive platform specs and have clean edges is a pipeline problem. Here is the exact generation, cut-out, validation and packaging process."
date: 2026-12-17 10:00:00 +0900
categories: ["Workflows", "Tools"]
image: /assets/img/og-character-stickers.png
hero_image: /assets/img/posts/hero-character-stickers.png
hero_alt: "A grid of 24 banana character stickers in different poses on a transparent checkerboard"
hero_caption: "One character, twenty-four moods — the finished set, straight out of the pipeline."
tags: ["stickers", "batch-processing", "background-removal", "apng", "python"]
---
A sticker set is 24 drawings of one character in 24 moods. Do it by hand and it takes a month. Do it with AI and you get 24 different characters wearing the same prompt, three of them with an extra finger, and every second image surrounded by a faint white halo that looks like dirt on the chat screen.

I have shipped several of these sets through platform review, including animated ones, and the lesson that took longest to learn was this: **the model is not the hard part.** The hard part is the pipeline around it — locking the character, cutting the background without eating the character's belly, and validating that 24 files are exactly the size the platform asked for. Fix the pipeline once and a new set takes about twenty minutes.

Here is that pipeline, in the order it runs.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/sticker-pipeline-overview.png' | relative_url }}" alt="Five-stage diagram: base reference, 24 pose generation, border flood-fill plus de-halo, spec validation, and a flat 26-file ZIP, with a loop back from validation to generation" width="1600" height="740" loading="lazy" decoding="async">
  <figcaption><strong>The whole job, end to end.</strong> Five stages, one loop: when the validator fails a pose you regenerate that pose, not the set. Everything before step 3 is a model problem; everything after it is a script problem.</figcaption>
</figure>

## 1. Read the spec before you generate anything

Platform specs are non-negotiable and they differ per store, per sticker type. Checking them after generation is how you end up resizing 24 finished images, which introduces soft edges and failed re-reviews.

A working table, as of late 2026 — always confirm against the platform's own current page before a submission, because these numbers move:

| Asset | Typical requirement | Notes |
| --- | --- | --- |
| Static sticker | 370 × 320 px, PNG, transparent | One file per sticker, usually 24 per set |
| Animated sticker | 320 × 270 px, APNG | Frame count capped; 100 ms per frame is the common timing |
| Main image | 240 × 240 px | Shown in the store listing |
| Tab image | 96 × 74 px | The small icon next to the sticker tab |
| Other stores | 740 × 640 px, PNG, 24 per set | e.g. OGQ; the same artwork, a different canvas |
| File size | Often ≤ 1 MB per file, sometimes ≤ 500 KB | Animated frames are the ones that get heavy |

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/sticker-specs-comparison.png' | relative_url }}" alt="Three spec cards drawn to the same scale: LINE static 370 by 320, LINE animated 320 by 270, and OGQ 740 by 640, each with format, frame and file details" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Three canvases, drawn to the same scale.</strong> The character is the same in all three frames; what changes is how much canvas sits around it. Draw the art once at the largest size and derive the smaller canvases from it — never generate per store.</figcaption>
</figure>

Two things this table hides. First, a 370×320 canvas and the 740×640 OGQ canvas share the same ratio, but the animated 320×270 frame is slightly wider — so the character needs margins that survive both. Second, "transparent" means the alpha channel is genuinely transparent at the corners, not "mostly white background".

Decide the spec for **every** store you plan to submit to before generating, then generate once at a generous size and derive the rest. Generating separately per store is how consistency dies.

## 2. Lock the character with a reference sheet

The single biggest lever on consistency is not the sampler, it is having one canonical image the model can be shown repeatedly. Before the batch:

1. Generate 8–10 candidates of the character in a neutral pose on a plain white background.
2. Pick one. That file is now `reference.png` and you do not deviate from it.
3. Write a short prompt block for the character — body shape, line weight, eye style, palette — and freeze it. Something like: *"chibi white round body, thick uneven ink outline, heavy dark eye bags, stubby limbs, flat cel shading, plain white background, no text, no speech bubble"*.
4. If your tool supports a reference image or an IP-Adapter-style conditioning, feed `reference.png` at a moderate weight (0.5–0.7) rather than relying on the words alone.

Words carry identity poorly. A reference image carries identity well. The prompt block's job is mainly to stop the model from adding things — text, props, gradients, a second character in the corner.

## 3. Write the 24 poses as data, not as prompts

This is the step most people skip, and it is the one that makes the rest scriptable. Put the set in a plain text or CSV file, one pose per line, with a short id, a description and a one-line emotion note:

```
01 wave      leaning left, one arm raised, tiny wobble
02 zoom      face pushed toward camera, wide eyes
03 grumble    shaking with annoyance, arms crossed
04 roll      curled up, rolling sideways
...
23 spin      mid-rotation, motion lines around the body
24 squeeze   eyes shut, hugging own body tight
```

Now the batch is 24 rows, not 24 conversations with a model. Poses should cover the emotional range the set is sold on — not 24 variations of "smiling". A set that only has happy faces gets rejected by buyers, and a set with repeated silhouettes looks lazy in the store thumbnail grid.

On seeds: use one base seed and derive (`base_seed + index`) rather than random seeds. If pose 13 fails you re-run exactly pose 13 and get the same thing back, which is the difference between a fix and a reshuffle.

## 4. Generate on white, not on green

Chroma key is the instinct, and it is usually wrong here. Green fringes on a white-bellied character are harder to remove than white fringes, and platform reviewers see the fringe. Generate on a **plain white background** with no floor line, no shadow, no gradient, and handle the cut-out in code.

Generate one image per pose, not one batch of 24. Batched generation makes the model reuse composition across outputs, so you get 24 nearly identical silhouettes — the opposite of what a sticker set needs. Fixed settings across the run, one pose per job:

- Same checkpoint, same LoRA, same sampler, same steps, same CFG.
- Slightly larger canvas than the final aspect, then crop per-character (more on this below).
- If your tool has a variation or batch seed mode, do not use it inside a set.

Then look at the set as a contact sheet before touching any pixel. Regenerate outliers now; it is much cheaper than at step 7.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/sticker-sheet-example.png' | relative_url }}" alt="A 6 by 4 contact sheet of 24 transparent banana stickers numbered 01 to 24 on a checkerboard" width="2200" height="1620" loading="lazy" decoding="async">
  <figcaption><strong>The contact sheet this pipeline produces.</strong> Twenty-four poses, one character, transparent corners, and a number on every file so a failed pose can be named instead of described. Review the sheet at this size before any pixel work: an outlier silhouette or a repeated one is obvious here, and regenerating it costs one job instead of a rebuilt set.</figcaption>
</figure>

## 5. Cut the background with a border flood fill

A global threshold — "everything above 240 goes transparent" — destroys any character with a white body. A magic wand per image is 24 chances to miss a corner. What works is a flood fill that starts **from the borders only** and spreads inward wherever the pixel is close to white:

```python
from collections import deque

def cut_background(img, tol=20):
    w, h = img.size
    px = img.load()
    seen = bytearray(w * h)
    q = deque()
    for x in range(w):                 # top and bottom rows
        q.extend([(x, 0), (x, h - 1)])
    for y in range(h):                 # left and right columns
        q.extend([(0, y), (w - 1, y)])
    while q:
        x, y = q.popleft()
        if not (0 <= x < w and 0 <= y < h) or seen[y * w + x]:
            continue
        r, g, b, a = px[x, y]
        if a == 0 or min(r, g, b) < 255 - tol:
            continue
        seen[y * w + x] = 1
        px[x, y] = (r, g, b, 0)
        q.extend([(x + 1, y), (x - 1, y), (x, y + 1), (x, y - 1)])
    return img
```

The tolerance matters. Too tight and the anti-aliased ring around the outline stays opaque; too loose and the fill leaks through a gap in a pale outline and eats the belly. I sit at roughly 18–22 out of 255 and adjust per character, not per image.

The key property: because the fill starts at the border, an interior white region that is fully enclosed by an opaque outline is **never reached**. That is what protects a white body — and it is also the assumption you have to verify, because a gap in the outline breaks it. See step 7.

## 6. De-halo the edge or it will look dirty forever

After the fill, the boundary pixels still carry blended white from the original render. On a white chat background nobody notices; on a dark theme the sticker gets a glowing outline. Fix it in two passes:

1. **Shrink** the alpha mask by one pixel: every opaque pixel adjacent to transparent becomes 60–70% alpha instead of 100%.
2. **Re-multiply** the colour of edge pixels toward their darker neighbouring value, so the residual white is pulled out instead of feathered outward.

One useful detail: do it at the full working resolution and only then downscale to 370×320 or 740×640. De-haloing an already-downscaled image cannot recover the edge, because the white is baked into the resampled pixels.

Do not apply a blur to soften the edge. A blurred alpha edge is a soft glow, not a clean cut.

## 7. Validate before you upload — and validate the right thing

Every set I ship runs through a checker that prints a table. Four checks catch almost everything:

**Exact dimensions.** Not "about 370 wide". Compare to the spec dictionary, fail loudly.

**Alpha presence and extent.** Corners fully transparent, bounding box of opaque pixels inside the canvas, at least 10–12 px margin on every side. Margin is what stops an arm being clipped when the platform scales the sticker for a phone keyboard.

**Interior integrity.** This is the check that earns its keep. Sample the regions that should be the character's body and measure how much of them is still opaque:

```
pose 01  opaque-interior 1.000  OK
pose 13  opaque-interior 0.056  FAIL
```

A ratio near 1.0 means the body was not eaten. A value like 0.056 means the fill leaked through a gap and hollowed out the character. In one animated set, a spinning pose had motion lines that crossed the outline; the fill followed the line into the body and gutted it. The contact sheet looked fine at thumbnail size — only the number caught it. The fix was regenerating that one pose with a prompt that forbade elements crossing the silhouette, not editing the alpha.

**Frame hash uniqueness** (animated sets). If two frames are byte-identical the animation stalls and reviewers notice. Hash each frame and require the count of distinct hashes to equal the frame count.

Run the checker after every regeneration, not once at the end. It takes a second and it replaces a review cycle measured in days.

## 8. Crop per character, not per set

A single crop rule across 24 poses will either cut off a raised arm or waste half the canvas. The rule belongs to the character, not the set:

- A character whose identity is in the face — a squished cat, a deadpan egg — crop from the top of the head with roughly the top 45% of the frame given to the face.
- A character whose shape is the joke — a potato, a blob — use the full body and keep the whole silhouette inside the margin.

Store that as a constant per character (`HEAD_FRAC`) in the build script. When you make the next set for the same character it is already right.

## 9. Package as a flat ZIP, and mean flat

Uploaders dislike folders. One ZIP, no directory structure, predictable names:

```
01.png … 24.png
main.png
tab.png
```

Twenty-six files at the root. When the uploader unpacked a nested archive the thumbnails came out blank, and a folder-prefixed path is the usual cause even when the file names are correct.

For animated sets, build the APNG as its own artefact and check these properties before packaging — they are the ones reviewers care about and the ones that silently fail:

- 10 frames at 100 ms is a safe rhythm; total loop duration must stay under the platform's cap (commonly 4 seconds including repeats).
- Loop count of 3, frame disposal set to 2 (restore to background), so a transparent frame does not carry previous pixels.
- First frame useful as a still: the pose should read clearly at 0 ms, because that is what the sticker tab and some clients show.
- Per-file size inside the limit. My 24 animated frames landed between 233 KB and 437 KB with this setup; a 10-frame APNG with flat colours should not approach 1 MB. If it does, you have noise in the image that should not be there.

## 10. Two upload gotchas that cost me a week

**Drag-and-drop-only fields.** Some stores do not open a file picker for the sticker grid at all: the 24 slots accept drag and drop only. If your browser cannot do that reliably, hand the ZIP to the person who can — one failed drag is faster to fix than a broken upload session.

**Main image and tab image are not stickers.** Dropping all 26 files into the 24-slot grid gets two of them rejected for not matching the sticker dimensions — because `main.png` is 240×240 and `tab.png` is 96×74, not the sticker size. Upload the 24 stickers into the grid, then attach the store image and tab icon through their own buttons.

A third, smaller one: full-width characters in English metadata. A long dash pasted from a word processor failed the store's validation on the description field. Plain ASCII hyphens went through immediately.

## The checklist

- [ ] Spec table confirmed against every store's current page
- [ ] One reference image chosen and frozen, prompt block fixed
- [ ] 24 poses written as a data file covering the full emotional range
- [ ] Every pose generated on plain white, one per job, fixed settings
- [ ] Contact sheet reviewed, outliers regenerated before editing
- [ ] Border flood fill (tolerance ~20), then de-halo, then downscale
- [ ] Validator clean: sizes, alpha, ≥12 px margin, interior ratio, frame hashes
- [ ] Per-character crop rule saved in the build script
- [ ] Flat 26-file ZIP, `01`–`24` plus `main` and `tab`
- [ ] 24 stickers in the grid, main and tab attached separately
- [ ] Metadata in plain ASCII, description inside the character limit

Twenty-four stickers, one character, no halos, no rejected files. The first set takes a day to build the pipeline. The fourth takes twenty minutes — and that gap is the entire reason to treat this as an engineering problem instead of an art problem.

If you are choosing the tool that generates these batches, the generation side of this pipeline runs in ComfyUI driven by a Python loop; the reasoning behind that choice, and when InvokeAI is the better fit, is in [the ComfyUI vs InvokeAI comparison]({{ '/comfyui-vs-invokeai-2026/' | relative_url }}).

<p class="callout"><strong>The scripts from this pipeline, packaged:</strong> the border flood fill, the de-halo pass, the one-scale resize for LINE and OGQ, the 12-motion APNG builder, the validator that prints PASS or FAIL per file, and the flat-ZIP packager are in the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline ($12)</a>. It also includes the presets file, the 12-principle prompt pack and the 24-pose templates. For the shared model library and the Obsidian vault that keeps the prompts and the failures, the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> packages both kits for $18 instead of $21.</p>
