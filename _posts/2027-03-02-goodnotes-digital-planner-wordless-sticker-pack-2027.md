---
layout: post
title: "GoodNotes Digital Planner Stickers: How to Build and Sell a Wordless PNG Pack for GoodNotes, Notability and OneNote (2027)"
description: "A complete workflow for a wordless digital sticker pack: 740 x 640 PNG masters, 370 x 320 chat exports, GoodNotes Elements collections, 2000 x 2000 opaque mockups, the 24 / 48 / 96 bundle ladder, and the real net on a $4.99 single, a $6.99 bundle and a $9 mega pack."
date: 2027-03-02 10:00:00 +0900
categories: ["Tools", "Workflows"]
permalink: /goodnotes-digital-planner-wordless-sticker-pack-2027/
image: /assets/img/og-goodnotes-sticker-pack.png
hero_image: /assets/img/posts/hero-goodnotes-sticker-pack.png
hero_alt: "Three cards comparing a 740 x 640 wordless PNG sticker master for GoodNotes Elements, the 5 MB import limit on the GoodNotes Free plan, and the $0.094 per sticker price of a 96-sticker $9 mega pack"
hero_caption: "Three numbers shape a planner sticker pack: the master size, the buyer's app limits, and the price per sticker in the bundle."
tags: ["goodnotes", "digital-planner", "stickers", "notability", "png", "wordless", "sticker-pack", "bundle", "workflow", "2027"]
---
Every digital planner sticker pack starts the same way: a folder of transparent PNG files that the buyer has to unzip, import and place by hand. The difference between a pack that gets used and one that sits in the Files app is rarely the art. It is whether the files fit the app the buyer actually opens, whether the set survives a dark-mode page, and whether the bundle price makes the 96th sticker feel like a gift rather than a chore.

This is the workflow behind the wordless packs I build and sell: 24 stickers per character set, 740 x 640 px RGBA masters, 370 x 320 px chat-size exports, a numbered index and a preview sheet. I will walk through how GoodNotes 6 and Notability load stickers in 2027, what the GoodNotes plans do and do not allow, the pixel math for a planner page, the 24 / 48 / 96 bundle ladder, and the real fees on a $4.99 single, a $6.99 bundle and a $9 mega pack. The numbers come from the platform help pages and the live product pages, read on 19 December 2026, plus arithmetic on top.

## Quick answer

| Question | What the 2027 answer looks like |
| --- | --- |
| What file format does a planner sticker pack use? | Transparent PNG, one sticker per file, RGBA. GoodNotes Elements lists .jpg and .png as the supported image formats; PNG is the one with alpha. |
| What size is the master? | 740 x 640 px. It is the size of the wordless sticker masters I ship in the 96-sticker $9 mega pack, and it exports cleanly down to 370 x 320 px, 128 x 128 px and 112 x 112 px. |
| What size does the buyer see on a page? | At A4 at 300 DPI (2480 x 3508 px), a 740 px sticker is 29.8% of the page width, about 2.47 inches or 62.7 mm. The 370 px version is 14.9%, about 31.3 mm. |
| How does it get into GoodNotes? | Unzip, then Elements tool (star) > plus > Add Photos or Import from... > pick the PNGs > Create. The set lives in a collection and is one tap away on any page. |
| What about GoodNotes Free? | Goodnotes Free is capped at 3 notebooks and a 5 MB import file size limit. Each sticker is around 330 KB, so loose PNGs are fine; one giant PDF or .collection file may not be. |
| Is there a GoodNotes marketplace? | Yes. Goodnotes Marketplace takes creator applications, is non-exclusive, pays quarterly by bank transfer, and the commission rate is set in the onboarding contract. |
| How much should a pack cost? | $4.99 for 24 stickers ($0.208 each), $6.99 for a 48-sticker bundle ($0.146 each), $9 for the 96-sticker mega pack ($0.094 each). The $9 tier is 54.9% below four singles and 35.6% below two bundles. |
| What does $9 actually net? | On a Gumroad direct sale: $7.04 after 10% + $0.50, 2.9% + $0.30 card processing. On an Etsy sale at the same $9 (Korea seller): about $7.33 after 6.5%, 6.5% + $0.30 and the $0.20 listing fee. |

**The one-line version:** build one 740 x 640 wordless master per sticker, export the 370 x 320 chat size, put the set in a GoodNotes Elements collection, prove the pack with 2000 x 2000 opaque mockups, and price it as a 24 / 48 / 96 ladder ($4.99 / $6.99 / $9). At $9 the mega pack is $0.094 per sticker and nets about $7.04 on Gumroad before tax.

## What wordless means, and why a planner buyer cares

A wordless sticker has no captions and no speech bubbles. In the mega pack the only symbols are a check mark and two "Z" sleep marks. Everything else is face, pose and prop: a coffee refill, a tent, a chairlift, a handover clipboard.

That choice is not an art statement. It is a distribution decision.

- **No translation layer.** The same 96 files sell to a buyer in Seoul, Tokyo, Berlin or Ohio. There is no "sorry, this pack is only in English" refund request.
- **No font dependency.** Captions baked into a PNG cannot be edited by the buyer. A wordless sticker never looks wrong next to the buyer's own handwriting.
- **No reading at small sizes.** On a planner page a sticker might be 12 mm wide. A face still reads; a sentence does not.
- **No tonal mismatch.** "Good night" in a decorative script on a Tuesday night-shift page reads differently than a sleepy owl. The owl travels.

The trade-off is that the buyer must map the sticker to a meaning themselves. Good pack design solves that with a small, fixed vocabulary: 8 everyday replies (hello, got it, thanks, sorry, OK, good work, good night, cheer up), 8 emotions, and 8 character-specific poses. The index CSV and the preview sheet tell the buyer what each file is for, in file names and numbers rather than in the art.

## How GoodNotes, Notability and OneNote load stickers in 2027

The three apps take the same PNG files but keep them in different places. The import guide you ship inside the ZIP should cover all three, because the buyer may not own GoodNotes even when the listing title says GoodNotes.

### GoodNotes 6: the Elements tool

Goodnotes Support describes Elements as the place where handwriting, highlighting, shapes, images, text boxes and combined content are saved and reused across documents. Elements are organized into collections. For a sticker pack the steps are:

1. Unzip the download in the Files app.
2. Open a notebook and tap the Elements tool (the star icon in the toolbar).
3. Scroll to the end of the collection list and tap the plus icon.
4. Give the collection a name, for example the pack name.
5. Choose "Add Photos" or "Import from..." and pick the PNG files. You can select the whole set at once.
6. Tap Create. The stickers now live under Stickers in that collection.
7. On any page, tap Elements > Stickers > your collection, then tap or drag a sticker onto the page.

Goodnotes' own sticker FAQ says the same thing: a sticker downloaded from the Goodnotes Marketplace lands in Elements directly, and a file from anywhere else is imported with Add Photos (Photos library) or "Import from..." (Files). The supported formats listed are .jpg and .png.

Marketplace packs sometimes arrive as a `.collection` file. That is a GoodNotes-native collection: the buyer opens the file with GoodNotes and taps Create, or imports it through Elements > plus > Import from... A plain PNG folder is the universal format, and a `.collection` file is a convenience for GoodNotes buyers only. Ship the PNGs; add the `.collection` only if you can test it on a current GoodNotes build.

### GoodNotes 5 and GoodNotes 6: the image route

Not every buyer keeps Elements open. The image tool still works: tap the image tool in the toolbar, pick the sticker from Photos or Files, tap twice on the placed image, and choose Add Element if you want to keep it in a collection. GoodNotes keeps image proportions by default when you drag a corner handle, which is what you want for a sticker that must not stretch.

### Notability

Notability has a built-in Stickers panel, but it is for sticker content saved inside Notability. A purchased PNG folder is not saved into that panel automatically. The reliable routes are:

- Add Media > Photos (or the image option) and pick one PNG, then resize and move it; or
- keep a "sticker book" note that holds the full set and copy and paste from it; or
- drag a PNG from Files in Split View onto the page.

Notability's own object menu lets the buyer crop, duplicate, copy, lock or delete a placed image, and flip or send it backwards so handwriting sits on top.

### OneNote and the rest

OneNote, Noteful and Noteshelf accept the PNGs as inserted pictures. OneNote has no Elements library, so the buyer usually keeps a "sticker bank" page and copies from it. Name the files and folders so a buyer can find "the sleepy one" without opening all 96.

### What the GoodNotes plans allow

The plan limits matter to a sticker seller because the listing has to say what a Free buyer needs to know. Goodnotes' pricing page and support comparison list these 2026-2027 plans:

| Plan | US price | What matters for stickers |
| --- | --- | --- |
| Goodnotes Free | $0 | Up to 3 notebooks, 3 text documents, 3 whiteboards; 3 folders and 100 MB storage; 5 MB import file size limit; watermarked exports; 20-minute audio limit per notebook; no cross-platform sync, templates or digital stationery |
| Goodnotes Essential | $11.99/year | Unlimited files, no import file size limit, watermark-free export, templates and digital stationery, cross-platform sync across Apple, Android, Windows and Web |
| Goodnotes Pro | $35.99/year | Everything in Essential plus private link sharing, real-time collaboration, Google Drive integration, cross-device library sync and advanced AI |
| AI Pass | +$9.99/month | Optional AI add-on for eligible paid plans; not available on Free |
| Special Edition | One-time purchase on Apple devices | Unlimited Apple note-taking without a subscription; limited AI; not eligible for Goodnotes Cloud |

Two practical readings for a sticker seller:

1. **The 5 MB import limit on Free is per imported file, not per collection of loose PNGs.** A 330 KB PNG is nowhere near it. A 48-page PDF sticker book, or a single oversized `.collection`, can cross it. That is one more reason to ship individual PNGs as the primary route and keep any PDF guide small.
2. **A buyer on Free can use the pack in up to 3 notebooks.** If the listing says "works in GoodNotes", the honest footnote is "Goodnotes Free supports up to 3 notebooks and a 5 MB import file size limit; individual stickers are under 1 MB each."

### The Goodnotes Marketplace option

Goodnotes runs an in-app Marketplace for planners, stickers, paper templates, cover templates, academic notes, greeting cards and study sets. The creator application page says:

- you apply with a product, are reviewed within about 10 business days, and onboarding usually takes 2-3 weeks;
- the arrangement is **non-exclusive**: you can sell the same digital stationery on other platforms;
- you earn a commission from each sale, and the exact rate is outlined in the contract during onboarding;
- creator payments are issued at the end of each quarter by direct bank transfer (no PayPal);
- fonts, handwriting tools and brushes are not supported as Marketplace products.

For a small studio the Marketplace is a second shelf, not a replacement for Etsy or Gumroad. Apply with the best 24-sticker set, keep the same PNGs on sale elsewhere, and do not count on a public commission number: it is in the contract, not on the web.

## The file spec: from master to chat size

The master I use is 740 x 640 px RGBA. The ratio is 37:32 (1.156:1), a little wider than tall, which leaves room for a pose that leans to one side. Here is the full export ladder and the pixel arithmetic.

| Export | Pixels | Pixel area | Share of master area | At 300 DPI | What it is for |
| --- | --- | --- | --- | --- | --- |
| Master | 740 x 640 | 473,600 px | 100% | 2.47 x 2.13 in (62.7 x 54.2 mm) | GoodNotes Elements, planner pages, Notability, slide decks |
| Chat size | 370 x 320 | 118,400 px | 25% | 1.23 x 1.07 in (31.3 x 27.1 mm) | Messaging apps, small page spots, comment stickers |
| Emote 128 | 128 x 128 | 16,384 px | 3.46% | 0.43 x 0.43 in (10.8 mm) | Discord and stream emotes, 128 px tier |
| Emote 112 | 112 x 112 | 12,544 px | 2.65% | 0.37 x 0.37 in (9.5 mm) | Twitch emotes, 112 px tier |

The chat size is exactly half the master in each dimension, so it is one quarter of the pixels and one quarter of the file weight before compression. That is also the size most messaging apps display, which is why the 370 x 320 set is the natural bonus in a $14 tier rather than a separate product.

Three rules for the pixels themselves:

1. **RGBA, transparent background, zero alpha at the corners.** Every sticker should have alpha 0 at all four corners so that a quick automated check can confirm the background is gone. The 96 masters in the mega pack pass that check, and all 96 image hashes are different (no accidental duplicates).
2. **A clean white outline.** On a dark-mode page (#121212 or GoodNotes' dark paper) a dark-outlined sticker disappears. A 3-4 px white outline at 740 px keeps the silhouette readable on light notebook paper and on dark pages at the same time. Check one contact sheet on a #121212 background before you ship.
3. **Flat colors and big faces.** Details thinner than about 4 px at 740 px vanish at 370 px. Preview the chat size, not just the master.

A ZIP of 96 masters is heavy. In the live mega pack the 96 sticker PNGs total 31,712,087 bytes, an average of 330,334 bytes each (about 322.6 KiB), and the full ZIP is 32,718,600 bytes with 100 entries including the preview sheet, index, README and license. That has consequences for Etsy, which caps each digital file at 20 MB: a 48-sticker ZIP lands at 19,862,024 bytes, about 18.94 MiB, with only about 138 KB of headroom under 20 MB. I cover the split strategy in the pricing section and in the companion article on Etsy and Gumroad file splits.

## Page math: what a 740 px sticker actually covers

A planner page is not a fixed number of pixels. It depends on the page size and the export DPI. Here is the arithmetic for the sizes people actually use.

```text
pixels = inches x DPI
mm to inches = mm / 25.4
sticker share of page width = sticker px / page width px
```

| Page | Size | Pixels at 300 DPI | 740 px wide sticker | 370 px | 128 px | 112 px |
| --- | --- | --- | --- | --- | --- | --- |
| A4 | 210 x 297 mm | 2480 x 3508 | 29.8% (62.7 mm) | 14.9% (31.3 mm) | 5.2% (10.8 mm) | 4.5% (9.5 mm) |
| US Letter | 8.5 x 11 in | 2550 x 3300 | 29.0% (62.7 mm) | 14.5% (31.3 mm) | 5.0% (10.8 mm) | 4.4% (9.5 mm) |
| Goodnotes Standard | 455.04 x 588.45 pt = 160.5 x 207.6 mm | 1896 x 2452 | 39.0% (62.7 mm) | 19.5% (31.3 mm) | 6.8% (10.8 mm) | 5.9% (9.5 mm) |
| iPad Pro 11-inch screen | 1668 x 2388 px | n/a (screen) | 44.4% of screen width | 22.2% | 7.7% | 6.7% |
| iPad Pro 12.9-inch screen | 2048 x 2732 px | n/a (screen) | 36.1% of screen width | 18.1% | 6.3% | 5.5% |

Read the first row as the design brief: on an A4 page exported at 300 DPI, a 740 px sticker covers just under 30% of the width and is 62.7 mm wide. That is the size of a palm-sized sticker on paper. It is big enough to be the hero of a weekly spread and easy to shrink to a 15-20% corner mark. The 370 px export covers 14.9% (31.3 mm), which is the right size for a habit tracker or a schedule column.

The Goodnotes Standard page is smaller than A4 (160.5 x 207.6 mm, measured from iOS PDF exports), so the same 740 px sticker covers 39.0% of it. If you build a sticker pack for a Goodnotes Standard planner, test one sticker on the actual template before you claim a size in the listing.

If you are placing stickers by hand, the GoodNotes Elements tool inserts an image at its native pixel size mapped to points, which on a page can look larger than expected. Plan for the buyer to pinch or drag a corner to shrink it; write "resize from a corner to keep proportions" in the guide. GoodNotes keeps proportions by default.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/goodnotes-sticker-pack-1.png' | relative_url }}" alt="Chart showing how much of an A4, US Letter, Goodnotes Standard and iPad screen a 740 x 640, 370 x 320, 128 x 128 and 112 x 112 sticker covers, plus the six-step GoodNotes sticker workflow, the 8 + 8 + 8 set anatomy and the five-tier $4.99 / $6.99 / $9 / $14 / $18 price ladder" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>From a 740 px master to a planner page.</strong> On an A4 page at 300 DPI a 740 px sticker covers 29.8% of the width (62.7 mm), the 370 px chat export covers 14.9% and the 128 px emote covers 5.2%. The workflow runs draw 24, export three sizes, build the Elements collection, make ten opaque mockups, write the listing, and price the 24 / 48 / 96 ladder.</figcaption>
</figure>

## Building a 24-sticker set

The 24-sticker set is the unit of production. Four sets make 96. Every set follows the same 8 + 8 + 8 structure:

| Block | Count | Examples from the Work & Night Shift sets |
| --- | --- | --- |
| Everyday replies | 8 | hello, got it, thanks, sorry, OK, good work, good night, cheer up |
| Emotions | 8 | LOL, yay, sleepy, tired, focus, cheering, calm, determined |
| Character-specific | 8 | coffee refill, handover, day off, payday (owl); checked, inspecting, fixed, new part, safety first, my tools (mole) |

The structure does two jobs. It guarantees the buyer gets a usable reply vocabulary, and it makes the preview sheet look like a system instead of 24 random drawings.

### Naming and the index

Use a fixed pattern: `Character_NN_Label.png`, for example `Bueong_01_Hello.png`, `Dudi_14_Fixed.png`. The index CSV lists every file with its set, category folder, number, label and pixel size. Two reasons this matters more than it sounds:

- **Search inside the ZIP.** A buyer who wants "the thank-you owl" can type "thanks" in the Files app or the unzip utility and land on the file.
- **QA and re-exports.** When you regenerate at 370 x 320, the same 96 names make it trivial to pair old and new files and confirm the set is complete.

### The preview sheet

One PNG that shows the whole pack, numbered and named, is the single most useful file in the ZIP. It is the buyer's sticker book at a glance, and it doubles as proof that the pack is finished. In the mega pack the preview sheet is the largest entry at 1,417,723 bytes; keep it under about 1.5 MB so the ZIP stays light. Put the preview in both parts of a split ZIP so a buyer who downloads only Part 1 still sees the whole pack.

### The QA gate

Before packaging, run a script that checks every one of the 96 files:

```text
1. size == 740 x 640
2. mode == RGBA
3. alpha at the four corners == 0
4. sha256 unique across the set (no duplicate art)
5. file name matches Character_NN_Label.png
6. index CSV row count == 96
7. every CSV row maps to an existing file
```

The mega pack passes 96/96 on size, RGBA, transparent corners and unique hashes. If you split the pack later, run the same hash check across the split parts; the two ZIPs of the split carry the same 96 PNGs with the same SHA-256 values as the original ZIP.

## The bundle ladder: 24, 48, 96 and the tiers above

A single 24-sticker set is a product. Three more of the same is a catalog, not a bundle. The job of the bundle is to make the buyer do arithmetic: four singles cost $19.96, two 48-sticker bundles cost $13.98, and the 96-sticker mega pack is $9.

| Product | Price | Stickers | Price per sticker | Compared with singles | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| Single set | $4.99 | 24 | $0.208 | 0.0% | Entry listing; one character |
| 48-sticker bundle | $6.99 | 48 | $0.146 | 30.0% less | Two sets; the bestseller shape on Etsy |
| Mega pack 96 | $9.00 | 96 | $0.094 | 54.9% less | Four sets; 4 characters; two ZIPs |
| Creator Pro (planned) | $14.00 | 96 PNG + 48 APNG + 96 chat PNG | $0.146 per PNG | n/a | Adds animated APNG and 370 x 320 chat exports |
| Studio Commercial (planned) | $18.00 | Creator Pro + emote exports + commercial license | $0.188 per PNG | n/a | Client work, monetized video and stream, print up to 1,000 items |

The anchor arithmetic:

```text
four singles          4 x $4.99  = $19.96
two 48-bundles        2 x $6.99  = $13.98
mega pack             $9.00
mega vs four singles  1 - 9 / 19.96 = 0.549  (54.9% less)
mega vs two bundles   1 - 9 / 13.98 = 0.356  (35.6% less)
```

The $14 and $18 tiers are priced by what is added, not by a percentage. The $9 to $14 step adds the 48 animated APNG stickers (24 owl + 24 mole, 320 x 270, 10 frames, 100 ms, 3 loops = 3.000 s) plus the 96 chat-size PNGs: a $5 step for 48 animations and 96 extra files. The $14 to $18 step adds the commercial license and the 112 px and 128 px emote exports: a $4 step for buyers who sell client work or run monetized streams. The APNG work already exists from the chat sticker sets, so the marginal production cost of the $14 tier is close to zero.

### What each price actually nets

Gumroad's fee help page (read 19 December 2026) lists 10% + $0.50 per direct-sale transaction, and says card processing (2.9% + $0.30) is not included. On a direct card sale the formula is price x 0.871 - $0.80. Gumroad Discover sales are a flat 30% including processing. Once a calendar month reaches $20,000 in paid sales, new direct sales drop to 5% + $0.50, which a new sticker shop will not see.

Etsy's fee policy lists a $0.20 listing fee (renewing every four months), a 6.5% transaction fee, and payment processing that varies by country. For a South Korea seller Etsy's payment processing page lists 6.5% + $0.30 USD. On a $9 Etsy sale the formula is price x 0.87 - $0.50 (6.5% transaction + 6.5% processing + $0.30 + $0.20 listing).

| Price | Gumroad direct net | Gumroad net share | Etsy (Korea) net | Etsy net share | Gumroad Discover net (30%) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| $4.99 | $3.55 | 71.1% | $3.84 | 77.0% | $3.49 |
| $6.99 | $5.29 | 75.7% | $5.58 | 79.8% | $4.89 |
| $9.00 | $7.04 | 78.2% | $7.33 | 81.4% | $6.30 |
| $14.00 | $11.39 | 81.4% | not set | n/a | $9.80 |
| $18.00 | $14.88 | 82.7% | not set | n/a | $12.60 |

Two traps in that table:

1. **The "$7.60 on $9" number is wrong.** It comes from subtracting only Gumroad's 10% + $0.50 ($1.40). Card processing is another 2.9% + $0.30 = $0.56, which brings the net to $7.04. If you build a business plan on $7.60, every sale is 56 cents short.
2. **At $4.99 Etsy nets more than Gumroad.** Etsy's fee is mostly a percentage plus a small fixed part, so the low tier keeps a larger share. The gap closes by $9 and flips in Gumroad's favor per sale once you look at the cross-border tax handled by the merchant of record. Price the entry tier for the marketplace where it will be found.

### Why not $7.60 as a price?

Because of the fixed fee. On Gumroad the 10% + $0.50 + 2.9% + $0.30 structure means the fixed $0.80 is a bigger share of a small price:

| Gumroad direct price | Total fees | Net dollars | Net share |
| ---: | ---: | ---: | ---: |
| $4.99 | $1.44 | $3.55 | 71.1% |
| $6.99 | $1.70 | $5.29 | 75.7% |
| $9.00 | $1.96 | $7.04 | 78.2% |
| $12.00 | $2.35 | $9.65 | 80.4% |
| $14.00 | $2.61 | $11.39 | 81.4% |
| $18.00 | $3.12 | $14.88 | 82.7% |

The $9 price is the first tier where the net share is close to 80%. That is why the mega pack sits at $9, not $6 or $7; the $9 price also lines up with the account's other Gumroad products: the $12 <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a>, the $9 <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> and the $18 <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a>. The whole store reads as one price family.

## Mockups and listing copy that fit the platforms

The art is half the listing. The other half is images and words that satisfy the platform and answer the buyer's questions.

### Etsy images and fields

From Etsy's help pages (read 19 December 2026):

- A listing title can be up to 140 characters; Etsy suggests under 15 words.
- Up to 13 tags, each up to 20 characters.
- Up to 5 digital files per listing, each up to 20 MB, with supported types including .zip, .png and .pdf (Etsy's list does not include .svg, .ttf or .otf).
- Digital file names are limited to 70 characters (letters, numbers, periods, underscores, hyphens) and cannot be edited after upload.
- Listing images: 2000 px on the shortest side is the recommended minimum, and images over 1 MB can fail to upload. Transparent PNGs show as black on Etsy, so use opaque JPG or PNG mockups.
- Digital listings have no variations (no size or color options).
- AI-generated items must be disclosed in the description, and the seller must have a creative contribution.

A working 10-image set for a 48-sticker bundle (each 2000 x 2000 px, opaque, under 1 MB):

| # | Image | What it proves |
| ---: | --- | --- |
| 1 | Hero: the two characters on a planner page | What the pack is |
| 2 | What is inside the ZIP | File counts, sizes, guide, preview |
| 3 | GoodNotes 6 mockup on a weekly spread | It works in GoodNotes |
| 4 | Notability lined page mockup | It works in Notability |
| 5 | All 48 stickers numbered and named | The actual content |
| 6 | Dark-mode page with 12 stickers | The white outline |
| 7 | Close-ups of 6 stickers | Detail and line quality |
| 8 | How to import (4 steps) | Reduces refund requests |
| 9 | File details and app list | Buyer confidence |
| 10 | License and AI disclosure | Honest sourcing |

### Gumroad fields

Gumroad's cover guidance asks for at least 1280 x 720 px; thumbnails should be at least 600 x 600 px. The live mega pack uses two 1600 x 900 covers, a 600 x 600 thumbnail, ten tags (digital stickers, wordless stickers, goodnotes stickers, planner stickers, png stickers, cute stickers, sticker bundle, digital download, character art, creator resources) and a 125-character short description:

> 96 wordless transparent PNG stickers: 4 original characters x 24, 740 x 640, for planners, slides, chats and creative projects.

### GoodNotes Marketplace application

Apply with one polished product rather than the whole catalog. Goodnotes' creator page says the application review takes about 10 business days, onboarding 2-3 weeks, the arrangement is non-exclusive, and payouts are quarterly by bank transfer. Products that do well, according to the same page, have clear organization, practical functionality and strong thumbnails and gallery images.

## How the buyer imports the pack (the guide you ship)

The PDF import guide inside the ZIP is a support document. Keep it short and put a screenshot of the Elements plus button on it.

```text
GOODNOTES 6 (iPad)
1. Unzip the download in the Files app. Keep the PNG folder.
2. Open a notebook > tap the Elements tool (star) > plus.
3. Name the collection, then tap Import from... (or Add Photos).
4. Select all the PNGs > Create.
5. Tap Elements > Stickers > your collection > tap a sticker to place it.
6. Resize from a corner handle so the sticker keeps its proportions.

GOODNOTES 5
Same Elements route: Elements > plus > Import from... > Create.

NOTABILITY
Add Media > Photos (or the image option) > pick a PNG > resize.
Or keep a sticker-book note and copy and paste from it.

ONENOTE
Insert > Pictures > pick a PNG. Keep a sticker-bank page to copy from.

IF A STICKER HAS A WHITE BOX
You placed a preview or screenshot. Use the transparent PNG from the folder.
```

## Seven mistakes that cost planner sticker sellers money or reviews

1. **Shipping only a PDF sticker book.** A PDF page of stickers is not individual objects unless the buyer lassos each one. Ship loose PNGs first; the book is a bonus.
2. **Forgetting that Etsy turns transparent PNGs black.** Mockups must be opaque. Test every image on a dark background before upload; an over-1 MB PNG may also fail to upload.
3. **Ignoring the 5 MB Free import limit.** Individual stickers are fine, but a heavy `.collection` or PDF is not. Say so in the listing.
4. **Words baked into the stickers.** It breaks the "wordless" promise and the cross-language selling point. If you want captions, make them a separate labeled set.
5. **A 19.86 MB ZIP on Etsy with no plan for a 20 MB cap.** A 48-sticker bundle already sits at 18.94 MiB. Add one more file and the upload fails. Check the byte count before upload; name files under 70 characters.
6. **Duplicated art in a 96-pack.** The second set should be a new character, not a recolor of the first. A hash check across the 96 files catches copy-paste mistakes.
7. **A price ladder with no anchor.** If 24 stickers cost $4.99 and 96 cost $18, the buyer has no reason to bundle. Make the mega pack the obvious deal: $0.094 per sticker against $0.208 for a single.

## License, AI disclosure and refunds

- **License split.** The $9 and $14 tiers carry a personal-use license (personal planners, notes, presentations, videos, streams and social posts; no resale, sharing or redistribution). The $18 Studio Commercial tier adds a commercial license for client work, monetized video and stream content, and print runs up to 1,000 items.
- **AI disclosure.** Etsy requires AI-generated items to be disclosed in the description. Gumroad's live listing also carries the disclosure. The honest sentence is the one that matches production: AI image generation tools were used to create the base artwork; every sticker was then reviewed and processed (background removal, dark-mode white outline, resizing and layout) before the pack was assembled. If a human later retouches, say "hand-finished by me" and mean it.
- **Refund policy.** Digital downloads cannot be returned once the link is used. The live Gumroad listing says digital downloads are not refundable once the link has been used, and that if a file will not download, replying to the receipt email gets it fixed. Put the same line in the FAQ so the expectation is set before checkout.

## Actionable next steps

1. Pick one character and define 24 poses: 8 everyday replies, 8 emotions, 8 character-specific actions. Write the labels before you draw.
2. Draw or generate the 24 masters at 740 x 640 px, RGBA, transparent background, with a clean white outline. Check one contact sheet on #121212.
3. Export the 370 x 320 chat set (25% of the pixels) and, if you plan an $18 tier, the 128 x 128 and 112 x 112 emote sets.
4. Run the QA gate: size, RGBA, corner alpha 0, unique SHA-256 across all files, name pattern, CSV row count.
5. Build the 48-sticker bundle ZIP under the Etsy 20 MB cap and keep the 96-sticker mega pack as one ZIP or two category ZIPs. Put README, LICENSE, index CSV and preview in every ZIP.
6. Produce 10 opaque 2000 x 2000 mockups (hero, what is inside, GoodNotes, Notability, all stickers, dark mode, close-ups, how to import, file details, license/AI).
7. Write the Etsy title under 140 characters, 13 tags under 20 characters each, and a description that ends with the AI disclosure and the import steps.
8. Price the ladder: $4.99 / $6.99 / $9, and add $14 and $18 tiers only when the content behind them exists. Check the real net: $7.04 on a $9 Gumroad direct sale, about $7.33 on a $9 Etsy sale from Korea.
9. File the weekly habit: one new character set a month keeps a 96-pack and a 48-bundle fresh without rebuilding the catalog.

Where the figures in this article come from (accessed 19 December 2026):

- [Goodnotes Support: Create, Use, and Share Elements](https://support.goodnotes.com/hc/en-us/articles/7353727577359-Create-Use-and-Share-Elements) - Elements collections, plus icon, Add Photos or Import from..., insert as Stickers
- [Goodnotes Shop: Digital Stickers](https://www.goodnotes.com/shop/stickers) - how to add stickers in Goodnotes; supported formats .jpg and .png; Marketplace stickers land in Elements
- [Goodnotes Plans, Pricing and Free Trial](https://www.goodnotes.com/pricing) - Free, Essential $11.99/year, Pro $35.99/year, AI Pass +$9.99/month, Special Edition one-time on Apple
- [Goodnotes Support: Compare Goodnotes Plans and Features](https://support.goodnotes.com/hc/en-us/articles/13808767840015-Compare-Goodnotes-Plans-and-Features) - Free limits: 3 notebooks, 5 MB import file size limit, watermarked exports
- [Goodnotes Marketplace: Apply to Be a Creator](https://www.goodnotes.com/marketplace/apply-to-be-a-creator) - non-exclusive, commission in contract, quarterly bank payouts, review in about 10 business days
- [Goodnotes Creator FAQ](https://goodnotes-team.notion.site/goodnotes-team/Become-a-Goodnotes-creator-FAQ-581a28a1e73d46c7bcc422633f49869a) - product types including stickers, planners, paper and cover templates
- [SnapToSize: Digital planner sizes for Etsy, GoodNotes and iPad](https://snaptosize.com/etsy-digital-planner-sizes) - Goodnotes Standard 455.04 x 588.45 pt (160.5 x 207.6 mm), A4 and Letter pixel sizes, iPad Pro 11-inch 1668 x 2388 and 12.9-inch 2048 x 2732
- [Etsy Help: How to Create a Listing](https://help.etsy.com/hc/en-us/articles/115015628707-How-to-Create-a-Listing) - 140-character title, up to 13 tags, up to 5 digital files
- [Etsy Help: How to Manage Your Digital Listings](https://help.etsy.com/hc/en-us/articles/115015628347-How-to-Manage-Your-Digital-Listings) - 5 files, 20 MB each, supported file types, 70-character file names, no variations
- [Etsy Help: What are the Fees and Taxes for Selling on Etsy?](https://help.etsy.com/hc/en-us/articles/115014483627-What-are-the-Fees-and-Taxes-for-Selling-on-Etsy) - $0.20 listing fee, 6.5% transaction fee, Offsite Ads
- [Etsy Help: What are Payment Processing Fees for Selling on Etsy?](https://help.etsy.com/hc/en-us/articles/115015628847-What-are-Payment-Processing-Fees-for-Selling-on-Etsy) - South Korea 6.5% + $0.30 USD
- [Gumroad Help: Gumroad's fees](https://gumroad.com/help/article/66-gumroads-fees) - 10% + $0.50 direct, card processing 2.9% + $0.30 not included, 30% Discover, $20,000 monthly threshold
- [Gumroad Help: File size limits](https://gumroad.com/help/article/289-file-size-limits-on-gumroad) - 20 GB per file for products over $0.99, 250 MB for free products, Download all only under 500 MB
- [Gumroad: Wordless Sticker Mega Pack - 96 PNG Stickers (4 Sets)](https://wingzz.gumroad.com/l/wordless-sticker-mega-pack) - live $9 listing read 19 December 2026: 96 PNG 740 x 640, two ZIPs, four sets, tags and FAQ
- Local build records for the mega pack: 96 PNG total 31,712,087 bytes (average 330,334 bytes), ZIP 32,718,600 bytes and 100 entries, 48-sticker Etsy ZIP 19,862,024 bytes; 96/96 size, RGBA, corner-alpha and SHA-256 checks passed

Prices, plan limits and fee rates were read on 19 December 2026 and can change; the arithmetic uses published rates and is not tax or legal advice. For the fee comparison across checkout platforms, see [Gumroad vs Payhip vs Paddle in 2027]({{ '/gumroad-vs-payhip-vs-paddle-digital-kits-2027/' | relative_url }}) and [what a $9, $12 and $18 download nets on Gumroad]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }}). For the sticker production side, see [how to batch-process 24+ consistent character stickers]({{ '/batch-process-24-consistent-character-stickers/' | relative_url }}), [the sticker pipeline that ships 24 drawings to two store specs]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }}) and [clean alpha edges for stickers]({{ '/clean-alpha-edges-stickers-birefnet-rembg-photoshop/' | relative_url }}).

<p class="callout"><strong>The four Gumroad downloads that pair with this workflow:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> ($12) covers the batch export, the validator and the store specs; the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> ($9) keeps prompts, model notes and checklists in one vault; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> ($18) bundles both kits; and the <a href="https://wingzz.gumroad.com/l/wordless-sticker-mega-pack">Wordless Sticker Mega Pack</a> ($9) is the live 96-PNG, 4-character pack built with the steps above. All four check out on Gumroad.</p>
