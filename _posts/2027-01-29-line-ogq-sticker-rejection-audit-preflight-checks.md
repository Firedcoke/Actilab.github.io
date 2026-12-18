---
layout: post
title: "LINE & OGQ Sticker Rejection Audit: 10 Common Fails and Automated Pre-Flight Checks"
description: "Ten reasons LINE and OGQ reject sticker sets, the store rule behind each, and the Python pre-flight script that catches eight of them before upload: alpha, margin, halo, dHash, APNG chunks."
date: 2027-01-29 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /line-ogq-sticker-rejection-audit-preflight-checks/
image: /assets/img/og-line-ogq-sticker-rejection-audit-preflight-checks.png
hero_image: /assets/img/posts/hero-line-ogq-sticker-rejection-audit-preflight-checks.png
hero_alt: "Three cards: LINE limits of 1 MB per file, 370x320 static stickers and 5 to 20 frame APNG; OGQ set of 26 PNG files at 740x640 with a 15 business day review; a pre-flight script catching 8 of 10 rejection causes"
hero_caption: "Two stores, one audit order: what a script can prove before upload, and the two checks that stay human."
tags: ["line-creators-market", "ogq", "stickers", "review", "apng", "python", "validation", "preflight"]
---
A sticker set rarely gets rejected because the character is ugly. It gets rejected because one file is 371 pixels wide, one corner is not transparent, or the animation runs for 1.5 seconds. The stores check them mechanically. What hurts is the queue: LINE Creators Market usually answers in hours to about two days, Naver OGQ in 15 business days, which is three weeks of calendar time. OGQ does not explain individual verdicts; its help pages say the internal manual is not published and reasons are not given per item. A rejection is a wait.

So the upload button is the most expensive button in the pipeline. Below are the ten rejection classes I see most across both stores, the official rule behind each, and which ones a Python pre-flight script can settle in a second. Eight of the ten have a mechanical test; the other two are for your eyes, helped by the sheets the script prints. Store pay is in the [LINE vs OGQ vs Kakao comparison]({{ '/line-vs-ogq-vs-kakao-sticker-store-2026/' | relative_url }}); the generation side is in [How to Batch-Process 24+ Consistent Character Stickers]({{ '/batch-process-24-consistent-character-stickers/' | relative_url }}).

## Quick verdict

| # | Fail | Store | Caught by | The one-line test |
| --- | --- | --- | --- | --- |
| 1 | Canvas, count or container | LINE + OGQ | script | exact size in pixels, even sides, flat ZIP, real PNG |
| 2 | Background not transparent | LINE + OGQ | script | RGBA, four corners alpha 0, no matte |
| 3 | Margin missing, art too small | LINE + OGQ | script | opaque bounding box at least 10 px from every edge |
| 4 | Dark-mode halo, lost outline | LINE + OGQ | script | white-fringe ratio on the alpha boundary |
| 5 | Text typos, text-only, tiny text | LINE + OGQ | human | 25 percent contact sheet plus proofread |
| 6 | Duplicate or near-identical poses | LINE + OGQ | script | 64-bit dHash distance between every pair |
| 7 | APNG timing and loop violations | LINE only | script | 5 to 20 frames, whole 1 to 4 s, 1 to 4 loops, 4 s total |
| 8 | Wrong animation format | LINE + OGQ | script | APNG chunks for LINE, GIF for OGQ |
| 9 | Main or tab image not from the set | LINE + OGQ | script | 240 x 240 and 96 x 74, nearest dHash among the 24 |
| 10 | Listing text, fonts, AI declaration | LINE + OGQ | human | URLs, emoji, character limits, font licence, AI flag |

## The spec baseline both stores share, and where they split

LINE Creators Market and OGQ look similar from a phone and have different files underneath.

| Asset | LINE static | LINE animated | Naver OGQ static |
| --- | --- | --- | --- |
| Sticker | 8, 16, 24, 32 or 40 at 370 x 320 max, PNG, 1 MB or less each | 8, 16 or 24 at 320 x 270 max with one side at least 270 px, APNG, 1 MB or less | 24 at 740 x 640, PNG, 1 MB or less each |
| Main image | 240 x 240, PNG, 1 MB or less | 240 x 240, APNG in the file table | 240 x 240, PNG, 1 MB or less |
| Tab icon | 96 x 74, PNG, 1 MB or less | 96 x 74, PNG, 1 MB or less | 96 x 74, PNG, 1 MB or less |
| Colour and size | PNG, RGB, 72 dpi or more, even width and height | RGB, 72 dpi or more | PNG, RGB, 72 dpi or more |
| Background | transparent | transparent | transparent on all 26 files |
| Archive | one ZIP, 60 MB or less | one ZIP, 60 MB or less | 26 files, flat upload or ZIP |
| Special | about 10 px margin around trimmed art | 5 to 20 frames, playback 1, 2, 3 or 4 s only, 1 to 4 loops, playback x loops at most 4 s | animated stickers are GIF, not APNG; dark-mode check in the upload flow |

Three details people miss. LINE writes 370 x 320 as a *maximum* and resizes automatically, so keep both dimensions even and ship the full canvas. LINE's animated rule adds a second condition: at least one side must be 270 pixels or more, so a 200 x 200 animation fails. And OGQ's AI usage declaration has been mandatory since 15 October 2026 (unused, AI-assisted or AI-generated, shown to buyers); the wrong choice is its own rejection reason.

## The ten fails, in audit order

### 1. Wrong canvas, count or container

LINE review guideline 1.1 rejects images that do not follow the designated format; OGQ's published rejection list adds one telling phrase: changing only the extension of a file. LINE accepts 8, 16, 24, 32 or 40 static stickers (8, 16 or 24 animated) and a ZIP of 60 MB or less; OGQ expects 24 stickers, one main and one tab. Common shapes: a nested folder in the ZIP (`set/01.png`) so thumbnails come out blank, a main image dropped into the sticker grid, 23 poses, a 369 x 320 crop.

**Test:** open every file with Pillow and compare `im.size` to the spec. For LINE static allow width up to 370 and height up to 320, reject odd values; for OGQ require exactly 740 x 640. Check PNG signature bytes, not the extension. For a ZIP, require 26 flat members (`01.png` to `24.png`, `main.png`, `tab.png`) and run `testzip()`.

### 2. Background not transparent

Both guidelines require transparent backgrounds; OGQ lists transparency for the main, tab and all 24 stickers. Faint off-white pixels read as a dirty box on grey and coloured chat themes.

**Test:** the image must be `RGBA`. Require corner alpha 0 at all four corners and a non-empty alpha bounding box. Also count opaque pixels outside the main bounding box; a house threshold of 0.2 percent catches stray specks without rejecting whiskers.

### 3. Margin missing or the character too small

LINE's Korean guideline puts the number in writing: leave about 10 pixels of margin between the trimmed image and the content, balanced on all sides. Both stores reject poor visibility (LINE 1.3: too-wide images, eight-head full-body characters) and unbalanced sets (1.4: mostly pale colours, strings of numbers). A character floating as a dot in a 370 x 320 canvas is the most common version.

**Test:** `im.getchannel("A").getbbox()` gives the opaque box; fail any margin under 10 px. As a house warning, print WARN when the larger bbox side is under 60 percent of the canvas side and put the sticker on the contact sheet.

### 4. Dark-mode halo or a lost outline

OGQ runs an explicit dark-mode check in the upload flow: dark lines and lettering need a white stroke or they vanish, and a white rim left by the cut-out is called out too. LINE's 1.3 covers visibility, and the same fringe looks like dirt on a dark theme.

**Test:** a boundary pixel is a solid (alpha 250 or more) pixel with a non-solid 4-neighbour. Mark it as fringe when its luminance is 220 or more and a dark pixel (140 or less) sits within 3 px: a white rim hugging an ink line. Fail above 5 percent of the boundary, a house threshold, not a store number; the script also writes a dark-background preview. De-halo before downscaling, never after.

### 5. Text typos, text-only stickers, illegible lettering

LINE 1.6 rejects images that only feature text, 1.7 rejects spelling mistakes, and 2.2 and 2.6 cover typos and text that is too short in listings. OGQ's readability reason covers too much, too small or blurry lettering; its quality reason covers anything that does not help conversation. "Got it" alone on a transparent canvas is rejected; the same words with the character are fine.

**Why it stays human:** a script cannot tell that "Grate" meant "Great" or that the caption contradicts the pose. The pre-flight writes a contact sheet at 25 percent beside the 96 x 74 tab, and a dark-background copy. If a phrase is not legible at 25 percent, shorten it; then read every caption aloud once.

### 6. Duplicate or near-identical stickers

LINE rejects sets that lack variety (1.4) and duplicates of stickers on sale or under review (1.10). OGQ rejects duplicates or near-duplicates inside the set, and lists identical or similar content among its copyright reasons. LINE's animated guide warns that an APNG tool may merge repeated identical images into one frame, and a file whose frames are all the same data returns an upload error.

**Test:** a 64-bit difference hash (dHash) per sticker: composite on grey, convert to 9 x 8 grayscale, record whether each right pixel is brighter than its left neighbour. Compare all 276 pairs. Distance 0 to 2 of 64 fails; 3 to 5 warns. For APNG, require as many distinct frame hashes as frames; the bundled validator does that part.

### 7. APNG timing and loop violations (LINE animated only)

LINE's animated guideline: playback time is 1, 2, 3 or 4 seconds, whole numbers only (1.5 seconds is explicitly not allowed); each APNG holds 5 to 20 frames; loops are 1 to 4; playback time multiplied by loops cannot exceed 4 seconds (3 seconds at 2 loops is 6 and fails; 1 second at 4 loops passes). Each file is 1 MB or less, the ZIP 60 MB or less, colour space RGB. The first frame is the still image in chats where animation does not play and in the store preview, so it must already show the main feeling.

**Test:** parse the chunks. `acTL` gives frame count and loop count; each `fcTL` gives a delay numerator and denominator:

```python
import struct

def apng_info(data):
    """Return (frames, [duration_ms...], plays) for an APNG, or None for a still PNG."""
    if data[:8] != b"\x89PNG\r\n\x1a\n":
        return None
    pos, frames, plays, durations = 8, 0, None, []
    while pos + 8 <= len(data):
        n, kind = struct.unpack(">I4s", data[pos:pos + 8])
        if kind == b"acTL":
            frames, plays = struct.unpack(">II", data[pos + 8:pos + 16])
        elif kind == b"fcTL":
            num, den = struct.unpack(">HH", data[pos + 28:pos + 32])
            durations.append(1000.0 * num / (den or 100))
        pos += 12 + n
    return None if frames == 0 else (frames, durations, plays)
```

Total = sum(durations) / 1000; require 5 to 20 frames, total within 0.01 of a whole number in 1 to 4, plays 1 to 4, and total x plays at most 4. On a test set, 10 frames at 400 ms with one loop passed as "10 frames 4 s x1"; 300 ms with two loops returned "3 s x 2 loops exceeds 4 s"; identical frames collapsed by Pillow were caught as "2 frames (allowed 5 to 20)", the LINE warning about tools merging frames.

### 8. Wrong animation format

LINE animated stickers are APNG files with a `.png` extension (the `acTL` chunk makes it animate); a still PNG fails as an animated sticker and an APNG in a static set is a format error. Naver OGQ uses GIF for animated stickers. Neither store accepts GIF on LINE or APNG on OGQ. Common cause: exporting a GIF and renaming it to `.png`.

**Test:** the chunk reader answers LINE: an animated set must have `acTL`, a static set must not. For OGQ animated sets, check the GIF89a signature. LINE adds the tab's small play triangle itself, so never draw one.

### 9. Main or tab image that is not from the set

LINE 1.9 rejects a main or tab image completely different from the stickers on sale; OGQ checks all 26 files, including transparency on main and tab.

**Test:** main exactly 240 x 240 and tab 96 x 74, both RGBA, transparent corners, under 1 MB. Compare the main image's dHash with the 24 stickers and flag it if no sticker is within 10 of 64; a main picked from the set lands in single digits.

### 10. Listing text, fonts and the AI declaration

LINE limits titles to 40 characters, creator name to 50, description to 160, copyright to 50 alphanumeric characters; URLs are banned (2.4), device-dependent characters such as hearts and emoji are banned (2.5), advertising phrases such as "find us in stores on 17 November" are banned (2.3), and text must not conflict with the images (2.7). OGQ's copyright reason includes fonts whose licence does not allow commercial use, and its "other" reason is an AI declaration that does not match how the sticker was made. Since 15 October 2026 the choice of unused, AI-assisted or AI-generated is mandatory; OGQ can reject the set or ask for source files if the label does not fit. LINE also has an AI setting that puts a badge on the listing and may ask for the prompts.

**Why it stays human:** character counts, `http` or `www.`, emoji code points and title/tag agreement are scriptable. Whether "AI-assisted" is true under the store's definition, and whether your font licence covers resale, is a five-row note checklist: font and licence, proofread by, AI label, text agrees with the images, prompt record kept for one year.

## The pre-flight script

The script is one file, Pillow plus NumPy, no account and no network. It takes a folder or the ZIP and a `--store` value of `line-static`, `line-apng` or `ogq`, prints PASS, FAIL or WARN per file, and exits 1 on any failure. The alpha, margin and fringe core:

```python
import numpy as np

def analyse(im):
    arr = np.asarray(im.convert("RGBA"))
    a = arr[:, :, 3]
    opaque = a > 0
    bbox = im.getchannel("A").getbbox()
    if bbox is None:
        return {"empty": True}
    w, h = im.size
    margins = (bbox[0], bbox[1], w - bbox[2], h - bbox[3])
    corners = [int(a[0, 0]), int(a[0, w - 1]), int(a[h - 1, 0]), int(a[h - 1, w - 1])]
    pad = np.pad(opaque, 1, constant_values=False)
    boundary = opaque & ~(pad[:-2, 1:-1] & pad[2:, 1:-1] & pad[1:-1, :-2] & pad[1:-1, 2:])
    lum = 0.299 * arr[:, :, 0] + 0.587 * arr[:, :, 1] + 0.114 * arr[:, :, 2]
    dark = np.pad(opaque & (lum <= 140), 3, constant_values=False)
    near = np.zeros_like(opaque)
    for dy in range(-3, 4):
        for dx in range(-3, 4):
            near |= dark[3 + dy:3 + dy + h, 3 + dx:3 + dx + w]
    fringe = boundary & (lum >= 220) & near
    n = int(boundary.sum()) or 1
    return {"empty": False, "margins": margins, "corners": corners, "fringe": float(fringe.sum()) / n}
```

On the synthetic test set, the clean LINE static set (26 files: 24 stickers at 370 x 320 plus the 240 x 240 main and 96 x 74 tab) passed with 0 FAIL and "24 stickers, no pair within 2 bits of 64". A copy with three injected defects produced three FAILs: a 3 px white rim on pose 04 ("white fringe on 100% of the edge (limit 5%)"), an odd 369 x 320 pose 13 ("over 370x320 or odd"), and pose 07 copied from pose 01 ("differ by 0 of 64 bits"). The same script passed the OGQ set at 740 x 640 and failed the bad APNG set. Runs: 19 December 2026, Pillow 13, NumPy 2.5.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/line-ogq-sticker-rejection-audit-preflight-checks-1.png' | relative_url }}" alt="Scoreboard of ten sticker rejection causes: canvas, transparency, margin, dark-mode halo, text, duplicates, APNG timing, animation format, main and tab match, listing text and AI declaration. Eight rows are marked script and two human. A bottom strip lists 26 files per OGQ set, a 10 px LINE margin, 1 MB per file, 4 seconds maximum APNG playback, 5 to 20 frames, 1 to 4 loops and 15 business days for OGQ review" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Ten fails, one gate.</strong> Eight rows are decided by the pre-flight script before upload; the two human rows are the two a script can only prepare a sheet for. Store rules read from LINE Creators Market and OGQ help pages on 19 December 2026.</figcaption>
</figure>

## What the script still cannot do

**Prove the character is yours.** Copyright, trademark, portrait rights and fan art are judgment calls; LINE's section 5 and OGQ's copyright reason are where sets die permanently. Keep prompts, references and every font licence.

**See the animation and the chat context.** Whether frame one reads as the sticker's feeling is a look at 96 x 74; whether a pose is useful in daily conversation (LINE 1.2) or the set mixes themes (OGQ's concept reason) is a look at the 24 together.

**Replace the resubmission rules.** On OGQ a set in review cannot be edited: cancel, re-register, and the queue restarts. On LINE a rejected set goes back to editing: you fix it and request review again (in the LINE Sticker Maker app the resubmission becomes a new package and asks for a new name; on the website the same set can be edited and re-requested). Both make the pre-flight worth more than the hour it saves.

## Actionable Next Steps

1. Put the three spec dictionaries (LINE static, LINE animated, OGQ) in one file; every check reads from them. Run it on the last set you uploaded; if it fails on something the store accepted, loosen only a house warning.
2. Fix the white fringe at the source: de-halo at working resolution before downscaling, then add the white stroke to dark lines and lettering for the dark theme.
3. Do the human checks with the sheets: the 25 percent contact sheet for text, the dark preview for outlines, and one read of the title and description for URLs, emoji and typos.
4. Declare AI usage honestly and keep the prompts and tool versions; it is the difference between a review delay and a settlement problem.

Before you submit:

- [LINE vs Naver OGQ vs Kakao in 2026: What Each Sticker Store Actually Pays]({{ '/line-vs-ogq-vs-kakao-sticker-store-2026/' | relative_url }})
- [How to Batch-Process 24+ Consistent Character Stickers with AI (Workflow & Specs)]({{ '/batch-process-24-consistent-character-stickers/' | relative_url }})
- [24 drawings in, two store specs out: the sticker pipeline we actually use]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }})
- [ComfyUI vs InvokeAI vs Forge in 2027: VRAM, Speed & Batch Pipeline Comparison]({{ '/comfyui-vs-invokeai-vs-forge-2027/' | relative_url }})

Store rules were read from the stores' own pages on 19 December 2026: LINE's static sticker guideline (8 to 40 stickers, 370 x 320 max, even dimensions, 72 dpi, RGB, 60 MB ZIP, transparent, about 10 px margin), animated guideline and detail page (320 x 270 max with one side at least 270 px, APNG, 5 to 20 frames, playback 1 to 4 whole seconds, 1 to 4 loops, 4 seconds total, 1 MB, first frame as still, no drawn play mark), review guidelines 1.1 to 1.10, 2.1 to 2.7 and 5.1 to 5.5, the text limits, and the help page on resubmission. OGQ facts come from its creator studio guide and help pages (October to December 2026), summarised by CTEE (29 September 2026), Sticonlab (13 September 2026) and emoti (11 November 2026): 24 stickers at 740 x 640, main 240 x 240, tab 96 x 74, 26 PNG, 72 dpi, RGB, 1 MB each, transparency on all files, GIF for animation, seven published rejection reasons, the dark-mode check, the mandatory AI declaration from 15 October 2026, 15 business days, and no per-item reason. The pre-flight is a house tool: thresholds for fringe (5 percent), duplicates (2 of 64), main match (10 of 64) and the 60 percent warning are ours, tested on synthetic sets on 19 December 2026.

<p class="callout"><strong>The validator and the vault behind this audit:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> ships validate.py with these checks, the border flood fill, the de-halo pass and the APNG builder; the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> keeps the prompt, font licence and AI-declaration record the stores may ask for; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> packages both (saves $3).</p>
