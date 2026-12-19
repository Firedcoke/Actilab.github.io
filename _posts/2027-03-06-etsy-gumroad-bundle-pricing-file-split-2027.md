---
layout: post
title: "Etsy and Gumroad Digital Bundle Pricing and File-Split Strategy: What a 96-Sticker Mega Pack at $9 Actually Nets (2027)"
description: "A real 96-sticker PNG pack, measured: 31.7 MB of stickers inside a 32.7 MB ZIP, a 20 MB Etsy cap, a 25 MB browser upload ceiling, two category ZIPs of 14.9 MB and 17.7 MB, and the bundle ladder ($4.99 / $6.99 / $9 / $14 / $18) with the exact net on each sale."
date: 2027-03-06 10:00:00 +0900
categories: ["Tools", "Workflows"]
permalink: /etsy-gumroad-bundle-pricing-file-split-2027/
image: /assets/img/og-bundle-pricing-split.png
hero_image: /assets/img/posts/hero-bundle-pricing-split.png
hero_alt: "Three cards showing a 32.7 MB ZIP of 96 PNG stickers, a two-ZIP split of 14.9 MB and 17.7 MB, and a $9 price with a $7.04 net and $0.094 per sticker"
hero_caption: "96 stickers, one 32.7 MB ZIP, two category parts, and a $9 price: the bundle is designed around file limits and fee math."
tags: ["etsy", "gumroad", "digital-products", "bundle-pricing", "file-split", "zip", "stickers", "pricing", "2027"]
---
A digital bundle is sold twice. The buyer sees a price and a promise. The platform sees file sizes, file counts and a fee formula. The files that fail are rarely the artwork; they are the 19.86 MB ZIP on a 20 MB limit, the 32.7 MB upload that hits a browser ceiling at 25 MB, or the price that looked like $9 but netted $7.04 after card processing.

This is the build record of one real bundle: the Wordless Sticker Mega Pack, 96 transparent PNG stickers in four 24-sticker sets, sold at $9 on Gumroad and packed for Etsy at $4.99 a single set and $6.99 a 48-sticker bundle. I will go through the measured file sizes, why zipping PNGs saves almost nothing, how the two-ZIP split works on each platform, the $4.99 / $6.99 / $9 ladder and the $14 / $18 tiers above it, and the exact net dollars on every tier. All fees and platform limits were read from the Etsy help pages and Gumroad's help pages on 19 December 2026.

## Quick answer

| Question | The 2027 answer from this build |
| --- | --- |
| How big is a 96-sticker PNG pack? | 31,712,087 bytes of sticker PNGs (average 330,334 bytes each), 33,129,810 bytes of PNGs including the preview sheet, and 32,718,600 bytes for the whole ZIP. |
| Does ZIP compression help? | Barely. The ZIP is 98.8% of the uncompressed PNG total; deflate saves about 1.2% because PNG is already compressed. |
| Why split the download? | The 96-sticker ZIP hit a 25 MB browser upload ceiling, so it was split by category: Part 1 Work & Night Shift (48 PNG, 14.9 MB) and Part 2 Winter & Outdoors (48 PNG, 17.7 MB). |
| What are the platform limits? | Etsy: up to 5 digital files per listing, 20 MB each, file names 70 characters. Gumroad: 20 GB per file for products over $0.99, 250 MB for free products, and a "Download all" button only when the total is under 500 MB. |
| How should a 96-pack be priced? | $4.99 for 24 stickers ($0.208 each), $6.99 for 48 ($0.146 each), $9 for 96 ($0.094 each). Add $14 (APNG and chat exports) and $18 (commercial license and emote exports) only when those files exist. |
| What does $9 net on Gumroad? | $7.04 on a direct card sale after 10% + $0.50 and 2.9% + $0.30; $6.30 through Discover at a flat 30%. The often-quoted $7.60 forgets the $0.56 of card processing. |
| What does $9 net on Etsy? | About $7.33 from a South Korea seller after 6.5% transaction, 6.5% + $0.30 payment processing and the $0.20 listing fee. At $6.99 the Etsy net is $5.58 and the Gumroad net is $5.29. |
| Is there a tax point? | Gumroad has been merchant of record since 1 January 2025 and handles sales tax and VAT; Etsy collects digital VAT where required. The formulas here are before income tax. |

**The one-line version:** measure the ZIP before you set the price. A 96-sticker PNG pack is 32.7 MB, so Etsy's 20 MB per-file cap and the 25 MB browser ceiling we hit both force a split by category, and the $9 price nets $7.04 on Gumroad direct ($6.30 via Discover) or about $7.33 on Etsy from Korea.

## The 96-sticker pack, measured

The pack is four 24-sticker sets of original characters: Bueong the Night-Shift Owl, Dudi the Mechanic Mole, Yuki the Snow Leopard and Poco the Camper Red Panda. Every sticker is a 740 x 640 px RGBA PNG with a transparent background and a white outline. Here are the numbers from the actual build:

| Measure | Value |
| --- | ---: |
| Sticker PNG files | 96 |
| Sticker dimensions | 740 x 640 px, RGBA |
| Total size of the 96 sticker PNGs | 31,712,087 bytes (30.24 MiB) |
| Average sticker PNG | 330,334 bytes (322.6 KiB) |
| Smallest sticker PNG | 227,531 bytes |
| Largest sticker PNG | 469,896 bytes |
| Preview sheet (preview_all_96.png) | 1,417,723 bytes |
| All PNGs including preview | 33,129,810 bytes |
| Whole ZIP (mega pack) | 32,718,600 bytes, 100 entries |
| ZIP as share of uncompressed PNG | 98.8% (deflate saves 1.2%) |
| Etsy 48-sticker ZIP (740 x 640 plus 370 x 320 sets) | 19,862,024 bytes (18.94 MiB), 100 entries |
| 48 sticker PNGs at 740 x 640 | 14,410,516 bytes (average 300,219) |
| 48 sticker PNGs at 370 x 320 | 4,246,451 bytes (average 88,468) |
| Import guide PDF in the Etsy ZIP | 770,240 bytes |

Two details matter for anyone copying this build.

**First, the 370 x 320 chat set is cheap.** Halving each dimension cuts the pixel area to 25%, and the measured average PNG drops from 300,219 to 88,468 bytes, about 29% of the 740 x 640 file. The whole 48-file chat set is 4.25 MB. That is why the chat-size set is a good bonus for a $14 tier: it adds a quarter of the pixels for about 4 MB.

**Second, the preview sheet is the biggest single file.** At 1,417,723 bytes it is 4.3% of the whole ZIP and larger than any sticker. A 2.5 MB preview sheet is easy to generate by accident. Keep it under about 1.5 MB, and put it in every part of a split download so a buyer who opens only Part 1 still sees the full 96-sticker sheet.

### Why zipping PNGs saves almost nothing

The ZIP's compressed size is 32,718,600 bytes against 33,129,810 bytes of PNG data: the compression ratio is 98.8%. PNG already uses DEFLATE internally, so wrapping the files in a ZIP finds very little left to squeeze. That is not a flaw in the archive; it is a property of PNG.

What follows:

- **Do not plan a split around "it will shrink when zipped".** Plan around the uncompressed PNG total: 330 KB per sticker at 740 x 640, 88 KB at 370 x 320.
- **If you need a smaller file, change the pixels, not the archive.** Reduce the palette, flatten gradients, remove unnecessary metadata, or export the 370 x 320 set. Re-compressing a ZIP of PNGs will not get you from 32.7 MB to 20 MB.
- **Budget for the ZIP header and extras.** The 100-entry ZIP contains the 96 stickers, the preview sheet, an index CSV, a README and a LICENSE; the difference between the PNG total and the ZIP (about 400 KB) is those files plus archive overhead.

## The limits that decide the split

### Etsy

Etsy's help pages (read 19 December 2026) set the digital file rules:

| Rule | Value |
| --- | --- |
| Files per instant download listing | Up to 5 |
| Size per file | Up to 20 MB |
| Supported file types | .bmp, .doc, .gif, .jpeg, .jpg, .mobi, .mov, .mp3, .mpeg, .pdf, .png, .psp, .rtf, .stl, .txt, .zip, .ePub, .iBook (no .svg, .ttf or .otf) |
| File names | Up to 70 characters: letters, numbers, periods, underscores, hyphens; cannot be edited after upload; buyers see the name |
| Variations | Not available on digital listings |
| Listing title | Up to 140 characters |
| Tags | Up to 13, each up to 20 characters |
| Listing images | 2000 px on the shortest side recommended; images over 1 MB may fail to upload; transparent PNG shows as black, so use opaque mockups |
| AI-generated items | Creative contribution required; AI use must be disclosed in the description |

For a 96-sticker pack the practical reading is: 5 files x 20 MB = 100 MB of headroom in theory, but a single 32.7 MB ZIP is impossible; the biggest single file is 20 MB, about 60 stickers at 330 KB each. A 48-sticker Etsy ZIP lands at 19,862,024 bytes, which is 137,976 bytes (0.69%) under 20 MB; that is thin. If a 48-pack is sold on Etsy, keep the ZIP under 19.5 MB by checking the byte count, and remember the Etsy 48-zip we built carries both the 740 x 640 and the 370 x 320 sets plus the PDF guide: 14.41 MB + 4.25 MB + 0.77 MB + extras = 19.86 MB.

### Gumroad

Gumroad's file-size help page lists a different structure:

- Products priced above $0.99: up to 20 GB per file, with no limit on the number of files per product.
- Free products: 250 MB total.
- A "Download all" button is shown only when the total content of a product is under 500 MB; above that, buyers get individual files unless you uploaded a ZIP.

On paper 32.7 MB is nothing against 20 GB. The ceiling we actually hit on 19 December 2026 was a browser upload limit of 25 MB: the 32.7 MB ZIP would not go through the uploader, so the pack was split by category into two ZIPs of 14.9 MB and 17.7 MB (32.5 MB total on the product page, which lists "Includes: 2 files - ZIP - 32.5 MB"). That is an observed browser-session limit, not a published Gumroad rule; the lesson is to test the uploader with the real file rather than trusting the 20 GB headline.

## The split strategy that works on both platforms

Split by category, not by an arbitrary byte count. The 96 stickers already sit in two category folders, so the natural cut is:

```text
Part 1  Work & Night Shift     14.9 MB   48 PNG
        01_Work_and_Night_Shift/Bueong_NightShift_Owl      (24 PNG)
        01_Work_and_Night_Shift/Dudi_Mechanic_Mole         (24 PNG)
        + prefix folders + README + LICENSE + sticker_index.csv + preview_all_96.png

Part 2  Winter & Outdoors      17.7 MB   48 PNG
        02_Winter_and_Outdoors/Yuki_SnowLeopard            (24 PNG)
        02_Winter_and_Outdoors/Poco_Camper_RedPanda        (24 PNG)
        + prefix folders + README + LICENSE + sticker_index.csv + preview_all_96.png
```

Why this cut and not 2 x 48 in sticker-number order:

1. **The buyer who wants work stickers can skip the winter sets.** A nurse or a mechanic downloads 14.9 MB, not 32.7 MB. The download time and the iPad Files-app unzip time both drop.
2. **Each part stays under the 20 MB Etsy-style cap and the 25 MB browser ceiling.** Part 2 at 17.7 MB has 2.3 MB of headroom; Part 1 has 5.1 MB.
3. **The folder layout stays identical to the full pack.** Both parts carry the same root folder name, the same README, the same LICENSE, the same numbered index and the same preview sheet. The index lists all 96 files; a buyer who opens only Part 1 still knows what is in Part 2, and the listing says "two ZIP files".
4. **Verification is simple.** Both ZIPs contain the same 96 PNG files as the original ZIP with the same SHA-256 values (96/96 match), all 740 x 640 RGBA. A buyer who downloads both ends up with the identical pack.

Other valid split patterns and when they win:

| Split | Parts | Size each | Best for |
| --- | ---: | ---: | --- |
| By category (the build) | 2 | 14.9 MB + 17.7 MB | 96 stickers; buyers want one theme; browser cap 25 MB |
| By set | 4 | about 7-9 MB | 96 stickers on Etsy (5 files max, 20 MB each); buyers pick one character |
| 48 + 48 in number order | 2 | about 16 MB each | When the categories are balanced in file size |
| Everything in one ZIP | 1 | 32.7 MB | Gumroad via API or desktop upload if the browser allows; never Etsy |
| One PNG folder, no ZIP | n/a | 96 files | Never: buyers cannot upload 96 files to Etsy/Gumroad cleanly and the file list is unreadable |

Two more splitting rules:

- **Never split a set mid-character.** A buyer who gets stickers 1-12 of 24 has a broken set. The smallest unit is one complete 24-sticker character.
- **Keep the README/License/index/preview in every part.** They are small (the whole non-PNG overhead in the Etsy ZIP is about 120 KB) and they answer the "what did I miss?" question before it becomes a message.

### Etsy packing for the same 48 stickers

The Etsy 48-sticker bundle ZIP was built to sit just under the 20 MB cap: 100 entries, 19,862,024 bytes. It contains:

```text
Work_and_Night_Shift_48/
    PNG_740x640/          48 PNG  (14,410,516 bytes, average 300,219)
    PNG_370x320/          48 PNG  ( 4,246,451 bytes, average  88,468)
    GoodNotes_Notability_Import_Guide.pdf  (770,240 bytes)
    preview_sheet.png
    README.txt
    LICENSE.txt
```

The 370 x 320 set is what pushes the 48-pack near the limit: without it the ZIP would be about 15.3 MB. The import guide is a PDF under 1 MB; keep it that way. Etsy file names must stay within 70 characters and should be the names buyers will see, because Etsy offers no way to rename after upload.

For the 96-sticker version on Etsy the equivalent would be 4 files of 24 stickers each (each about 7.5-8.5 MB) or 2 files of 48 (about 16 MB each), both well under the five-file and 20 MB ceilings. Note that Etsy allows no variations on a digital listing, so each tier is a separate listing rather than an option dropdown.

### Gumroad packing

On Gumroad the 96 pack went live as two ZIP files, "Includes: 2 files - ZIP - 32.5 MB", with two 1600 x 900 covers, a 600 x 600 thumbnail, ten tags (digital stickers, wordless stickers, goodnotes stickers, planner stickers, png stickers, cute stickers, sticker bundle, digital download, character art, creator resources) and a 125-character short description. Gumroad's cover guidance asks for at least 1280 x 720 px, and the thumbnail at least 600 x 600 px.

One Gumroad advantage: "Download all" is shown while the total content is under 500 MB, so a two-file 32.5 MB product still gets a one-click download-all button. No need to fight for a single ZIP.

## The bundle ladder: $4.99, $6.99, $9, $14, $18

The pricing ladder has two jobs: make the first purchase small, and make the 96-pack the obvious value. Here is the full ladder with the per-sticker price and the comparison against singles.

| Tier | Price | Contents | Price per sticker | Vs four singles ($19.96) | Vs two bundles ($13.98) |
| --- | ---: | --- | ---: | ---: | ---: |
| Single set | $4.99 | 24 PNG (one character) | $0.208 | n/a | n/a |
| 48-sticker bundle | $6.99 | 48 PNG (two characters) | $0.146 | 30.0% less per sticker | n/a |
| Mega pack 96 | $9.00 | 96 PNG (four characters, 2 ZIPs) | $0.094 | 54.9% less | 35.6% less |
| Creator Pro (planned) | $14.00 | Mega pack + 48 APNG + 96 chat-size PNG | $0.146 per PNG file | n/a | n/a |
| Studio Commercial (planned) | $18.00 | Creator Pro + 112/128 px emote exports + commercial license | $0.188 per PNG file | n/a | n/a |

The anchor arithmetic is worth writing down because it is the whole pitch:

```text
four singles        4 x $4.99 = $19.96
two 48-bundles      2 x $6.99 = $13.98
mega pack 96        $9.00
mega vs singles     1 - 9 / 19.96 = 54.9% less
mega vs two bundles 1 - 9 / 13.98 = 35.6% less
per sticker         9 / 96 = $0.094
```

The $14 step is priced by what is added: 48 animated APNG stickers (Bueong 24 + Dudi 24, 320 x 270, 10 frames, 100 ms, 3 loops = 3.000 s) and a 96-file 370 x 320 chat-size PNG set. Those APNG files already exist from the LINE chat sticker sets, so the marginal production work is repackaging. The $18 step adds the commercial license and the 112 px and 128 px emote exports for buyers selling client work or running monetized streams.

Three rules for the ladder:

1. **Only sell a tier whose files exist.** The $14 and $18 tiers are planned, not live. A pre-order tier with no files creates refund requests and chargebacks.
2. **Keep the tier gaps in the $4-$5 range.** $9 to $14 is a $5 step for 48 animations and 96 extra PNGs; $14 to $18 is a $4 step for a commercial license and the emote sizes. If the step is $9, the buyer stops and compares against a competitor.
3. **Do not undercut the ladder with a cheap 96-pack.** If the 96-pack is $9 and the 24-pack is $4.99, the per-sticker gap is 55%. If you ever discount the 96-pack to $5, the singles stop selling and the $14 tier loses its anchor.

The same Gumroad account sells three software/template kits at $12, $9 and $18: the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> ($12), the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> ($9) and the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> ($18). The sticker pack at $9, $14 and $18 sits inside that same 9-12-18 price family; a buyer who sees both stores does not wonder why the art pack is priced like a different business.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/bundle-pricing-split-1.png' | relative_url }}" alt="Chart of the bundle price ladder from a $4.99 single set through $6.99, $9, $14 and $18 with Gumroad and Etsy net lines, a diagram of the 96 PNG pack split into a 14.9 MB Part 1 and a 17.7 MB Part 2, and the Etsy 20 MB and Gumroad file limits" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>One 96-sticker pack, two ways to split it, five prices to sell it.</strong> The 96 PNGs total 31.7 MB inside a 32.7 MB ZIP; Part 1 (Work & Night Shift) is 14.9 MB and Part 2 (Winter & Outdoors) is 17.7 MB. At $9 the direct Gumroad net is $7.04 and the Etsy Korea net is $7.33; Discover takes 30%.</figcaption>
</figure>

## What each price actually nets

Gumroad's fees help page (read 19 December 2026) states: 10% + $0.50 per direct-sale transaction, and this does **not** include credit card processing at 2.9% + $0.30 (or PayPal's fees). Discover marketplace sales are a flat 30% including processing. Once monthly paid sales reach $20,000, new direct sales that month are 5% + $0.50; a new shop will not see that line.

```text
Gumroad direct card sale:  price x 0.871 - $0.80
  (10% + 2.9% = 12.9% of price, plus $0.50 + $0.30 = $0.80 fixed)
Gumroad Discover sale:     price x 0.70
```

Etsy's fee policy lists a $0.20 listing fee (auto-renewed every four months), a 6.5% transaction fee, and payment processing that varies by seller country. Etsy's payment processing help page lists **6.5% + $0.30 USD** for a South Korea seller. So the Etsy (Korea) formula for one sale is:

```text
Etsy Korea sale:  price x 0.87 - $0.50
  (6.5% transaction + 6.5% processing = 13% of price, plus $0.30 + $0.20 listing)
```

| List price | Gumroad direct net | Net share | Gumroad Discover net (30%) | Etsy Korea net | Etsy net share |
| ---: | ---: | ---: | ---: | ---: | ---: |
| $4.99 | $3.55 | 71.1% | $3.49 | $3.84 | 77.0% |
| $6.99 | $5.29 | 75.7% | $4.89 | $5.58 | 79.8% |
| $9.00 | $7.04 | 78.2% | $6.30 | $7.33 | 81.4% |
| $14.00 | $11.39 | 81.4% | $9.80 | $11.68 | 83.4% |
| $18.00 | $14.88 | 82.7% | $12.60 | $15.16 | 84.2% |

### The $7.60 mistake

The most common wrong number I see for a $9 Gumroad sale is $7.60. It comes from subtracting only Gumroad's own fee: 10% of $9 = $0.90, plus $0.50 = $1.40, so $9.00 - $1.40 = $7.60. But Gumroad's help page explicitly says card processing (2.9% + $0.30) is not included. On $9 that is $0.261 + $0.30 = $0.56. The real net is **$7.04**. On 1,000 sales, the $7.60 assumption overstates the take by $560.

The same arithmetic on the tiers:

| Price | Gumroad fees (direct card) | Net | Fixed part of the fee | Fixed share of price |
| ---: | ---: | ---: | ---: | ---: |
| $4.99 | $1.44 | $3.55 | $0.80 | 16.0% |
| $6.99 | $1.70 | $5.29 | $0.80 | 11.4% |
| $9.00 | $1.96 | $7.04 | $0.80 | 8.9% |
| $12.00 | $2.35 | $9.65 | $0.80 | 6.7% |
| $14.00 | $2.61 | $11.39 | $0.80 | 5.7% |
| $18.00 | $3.12 | $14.88 | $0.80 | 4.4% |

The fixed $0.80 is why the $4.99 tier keeps only 71.1% while $9 keeps 78.2% and $18 keeps 82.7%. A $4.99 price is a customer-acquisition price, not a profit price.

### Etsy vs Gumroad at the same price

At $9, Etsy keeps $7.33 and Gumroad keeps $7.04: Etsy is 29 cents ahead. At $4.99, Etsy is $3.84 against Gumroad's $3.55. Two reasons explain why sellers still run Gumroad:

- **Discover and direct links are different audiences.** Etsy is a search marketplace with its own ad system (Offsite Ads: 15% for shops under $10,000 in the prior 365 days, 12% at or above, capped at $100 per order). Gumroad is a direct storefront where you bring the buyer; Discover is optional.
- **Etsy has a listing fee and renewals.** $0.20 per listing every four months, per listing. Three listings is $0.60 a year, small, but it is paid whether or not the item sells.

If you want the same $7.04 net on Etsy as on Gumroad at $9, the Etsy list price needed is $8.67:

```text
0.87 x price - 0.50 = 7.04
price = 7.54 / 0.87 = $8.67
```

At $8.67 Etsy shows $7.04 net; at $9 Etsy shows $7.33. Whether the extra 29 cents is worth a different price display is a pricing question, not a math question. The live mega pack is $9 on Gumroad and the Etsy bundles are $4.99 and $6.99.

### The tax layer

Since 1 January 2025 Gumroad has acted as the merchant of record: sales tax and VAT are worked out, collected and sent to the tax authority by Gumroad itself, so the number on your product page is the number the buyer pays and an EU or UK buyer sees tax already inside it. Etsy handles VAT on digital items where local law requires it. Either way, the formulas above stop before income tax and currency conversion; Gumroad's own fee help page is the source for the processing-fee line, and the full fee comparison across checkout platforms is in [Gumroad vs Payhip vs Paddle in 2027]({{ '/gumroad-vs-payhip-vs-paddle-digital-kits-2027/' | relative_url }}).

## Delivery, verification and the mistakes that cause refunds

A split bundle fails in small, predictable ways. This is the checklist I run before uploading.

| Check | What to verify | Why |
| --- | --- | --- |
| ZIP integrity | Every entry opens; entry count matches (100 in the 96 ZIP) | A truncated upload cannot be opened on iPad |
| Sticker count across parts | Part 1 has 48 PNG, Part 2 has 48 PNG, total 96 | A buyer who downloads one part should not think files are missing |
| Same SHA-256 in both parts | 96 of 96 PNG hashes match the original | Split files are the same art, not a re-export |
| Pixel specs | 740 x 640, RGBA, corner alpha 0, unique hash per sticker | The listing promises transparent PNG |
| File names | Under 70 characters, letters/numbers/period/underscore/hyphen only (Etsy) | Etsy rejects or truncates long names and cannot rename |
| File type | .zip, .png, .pdf only; no .svg, .ttf or .otf on Etsy | Etsy's supported list does not include those |
| Etsy ZIP byte count | Under 20,000,000 bytes; the 48-pack is 19,862,024 | 137,976 bytes of headroom is all you get |
| Mockup images | 2000 x 2000 px, opaque, under 1 MB each | Etsy shows transparent PNG as black and may reject over 1 MB |
| AI disclosure | In the Etsy description and the Gumroad listing | Etsy requires it; Gumroad's listing carries it |
| Refund wording | "Digital downloads are not refundable once the link has been used; a broken download is fixed" | Sets the expectation before checkout |

Two mistakes cost the most in practice:

1. **Adding one more file to the 48-sticker Etsy ZIP.** It is already at 19.86 MB; a single extra PNG over 138 KB pushes it past the 20 MB cap and the upload fails. If you add a file, rebuild the ZIP and re-weigh it; do not assume the platform rounds.
2. **Uploading the 32.7 MB ZIP to the browser uploader.** The 25 MB ceiling we hit on 19 December 2026 turned a one-click upload into a two-part split. Test the uploader early with the final file, not with a small placeholder.

If a dispute happens anyway, the cost ladder is steep: on an $18 sale a refund keeps a $0.82 card-processing cost, while a lost chargeback adds a $15 dispute fee, a $15 countered fee and the $0.82 processing on top of the refunded $18, for $48.82. The math behind those figures sits in the chargeback and refund article published on this blog earlier this year.

## A 100-sale unit economics sheet

A digital bundle has no per-unit cost: the 96 PNGs are made once and copied to every buyer. That makes the fee structure and the traffic mix the whole profit model. Here is the same ladder projected to 100 sales, plus the Etsy Offsite Ads case.

| Price | 100 sales gross | Gumroad direct net (100 sales) | Gumroad Discover net (100 sales) | Etsy Korea net (100 sales) | Etsy with 15% Offsite Ads (one sale) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| $4.99 | $499.00 | $355.00 | $349.30 | $384.00 | $3.09 |
| $6.99 | $699.00 | $529.00 | $489.30 | $558.00 | $4.53 |
| $9.00 | $900.00 | $704.00 | $630.00 | $733.00 | $5.98 |
| $14.00 | $1,400.00 | $1,139.00 | $980.00 | $1,168.00 | $9.58 |
| $18.00 | $1,800.00 | $1,488.00 | $1,260.00 | $1,516.00 | $12.46 |

The Offsite Ads column is the Etsy formula with an extra 15% of the sale price (Etsy's rate for shops under $10,000 in the prior 365 days; 12% at or above, capped at $100 per order). On a $9 Etsy sale an Offsite Ads attribution leaves $5.98, which is $1.35 less than $7.33 and $1.06 less than a $9 Gumroad direct sale. That does not make Offsite Ads bad; it means a paid click has to be priced as a cost of acquisition, not as a free channel.

A realistic first-hundred mix looks like this: 60 sales from direct links and your own channels at $7.04, 25 from Gumroad Discover at $6.30, and 15 from Etsy at $7.33.

```text
60 x $7.04 = $422.40
25 x $6.30 = $157.50
15 x $7.33 = $109.95
total        = $689.85  (average $6.90 per sale, 76.7% of the $900 gross)
```

The fees on 100 direct $9 sales are $196.00. If you had built the plan on the wrong $7.60 net, you would have expected $760 and been $56 off. That is roughly the cost of one small batch of listing images or a month of a stock subscription, which is exactly the kind of line the mistake hides.

### A pricing formula for the spreadsheet

Put the ladder in six columns and let the sheet compute the rest. These are the exact formulas used in the table above.

```text
gross            = price
gumroad_direct   = price * 0.871 - 0.80
gumroad_discover = price * 0.70
etsy_korea       = price * 0.87 - 0.50
per_sticker      = price / sticker_count
net_share        = net / price
```

Check three rows by hand before trusting the sheet: $9 Gumroad direct should be $7.04, $9 Discover should be $6.30, $9 Etsy Korea should be $7.33. If a column gives $7.60 for the first one, the card processing term (2.9% + $0.30) is missing.

### When a bundle should not be split further

The split by category produces two tidy halves. It would be a mistake to keep splitting into 4, 8 or 16 ZIPs. Each extra file is another download step, another place for a buyer to miss a part, and another entry to verify. Split only when a platform limit or the 25 MB browser ceiling forces it, or when a single part is so large that a mobile buyer cannot reasonably unzip it. For this build the limits land at two parts on Gumroad and one or two files on Etsy; nothing more is needed.

## Actionable next steps

1. Build the 96-pack first, then measure it: count the PNG files, sum their bytes, and weigh the ZIP. The live pack is 96 PNG at 31,712,087 bytes and a 32,718,600-byte ZIP; your numbers will differ with your palette and outlines.
2. Split by category into two ZIPs, put README, LICENSE, the full index CSV and the preview sheet in both, and run a SHA-256 bridge check (96/96) between the parts and the original.
3. Price the ladder: $4.99 for 24, $6.99 for 48, $9 for 96. Compute per-sticker prices ($0.208, $0.146, $0.094) and confirm the mega pack is more than 50% cheaper per sticker than singles.
4. On Etsy, keep each upload under 20 MB (the 48-pack is 19,862,024 bytes) and under 5 files; on Gumroad, upload the two 14.9 MB and 17.7 MB ZIPs and let the product page show "Includes: 2 files - ZIP - 32.5 MB".
5. Use the real net in your plan: $7.04 on a $9 Gumroad direct sale, $6.30 through Discover, $7.33 on a $9 Etsy sale from Korea. Not $7.60.
6. Add the $14 tier only when the 48 APNG files and the 370 x 320 chat set are inside the ZIP; add the $18 tier only when the commercial license and the 112/128 px emote exports are ready.
7. Write the description in this order: what is inside (file count, pixels, two ZIPs), who it is for, how to import, license, AI disclosure, refunds. Put the files and the pixels before the adjectives.

Where the figures in this article come from (accessed 19 December 2026):

- [Etsy Help: How to Manage Your Digital Listings](https://help.etsy.com/hc/en-us/articles/115015628347-How-to-Manage-Your-Digital-Listings) - up to 5 files, 20 MB each, supported file types, 70-character file names, no variations
- [Etsy Help: How to Create a Listing](https://help.etsy.com/hc/en-us/articles/115015628707-How-to-Create-a-Listing) - 140-character title, 13 tags, digital files section
- [Etsy Help: What are the Fees and Taxes for Selling on Etsy?](https://help.etsy.com/hc/en-us/articles/115014483627-What-are-the-Fees-and-Taxes-for-Selling-on-Etsy) - $0.20 listing fee, 6.5% transaction fee
- [Etsy Help: What are Payment Processing Fees for Selling on Etsy?](https://help.etsy.com/hc/en-us/articles/115015628847-What-are-Payment-Processing-Fees-for-Selling-on-Etsy) - South Korea 6.5% + $0.30 USD
- [Etsy Help: Requirements and Best Practices for Images in Your Etsy Shop](https://help.etsy.com/hc/en-us/articles/115015663347-Requirements-and-Best-Practices-for-Images-in-Your-Etsy-Shop) - 2000 px recommendation, 1 MB upload caution, opaque images
- [Gumroad Help: Gumroad's fees](https://gumroad.com/help/article/66-gumroads-fees) - 10% + $0.50 direct, card processing 2.9% + $0.30 not included, 30% Discover, $20,000 monthly threshold
- [Gumroad Help: File size limits](https://gumroad.com/help/article/289-file-size-limits-on-gumroad) - 20 GB per file above $0.99, 250 MB for free products, Download all under 500 MB
- [Gumroad: Wordless Sticker Mega Pack - 96 PNG Stickers (4 Sets)](https://wingzz.gumroad.com/l/wordless-sticker-mega-pack) - live $9 listing read 19 December 2026: 96 PNG 740 x 640, two ZIP files, four sets, tags and FAQ
- [Gumroad Help: Adding cover and thumbnail images](https://gumroad.com/help/article/60-adding-a-cover-image) - cover at least 1280 x 720 px, thumbnail at least 600 x 600 px
- Local build records for the mega pack and the Etsy bundle (19 December 2026): 96 sticker PNGs 31,712,087 bytes (average 330,334; min 227,531; max 469,896), preview 1,417,723 bytes, all PNGs 33,129,810 bytes, ZIP 32,718,600 bytes and 100 entries; split parts 14.9 MB and 17.7 MB (48 PNG each), 96/96 SHA-256 match; Etsy 48-sticker ZIP 19,862,024 bytes and 100 entries (740 x 640 set 14,410,516 bytes, 370 x 320 set 4,246,451 bytes, guide PDF 770,240 bytes)
- Etsy seller pre-check for South Korea (19 December 2026): listing fee auto-renews every four months; digital listing images over 1 MB may fail; transparent PNG displays black

Fees and limits were read on 19 December 2026 and change over time; the arithmetic is on published rates and is not tax or legal advice. For the fee comparison across checkout platforms see [Gumroad vs Payhip vs Paddle in 2027]({{ '/gumroad-vs-payhip-vs-paddle-digital-kits-2027/' | relative_url }}) and [what a $9, $12 and $18 download nets on Gumroad]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }}). For the art side of the bundle see [24 drawings in, two store specs out]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }}) and [the LINE and OGQ rejection audit]({{ '/line-ogq-sticker-rejection-audit-preflight-checks/' | relative_url }}).

<p class="callout"><strong>The four Gumroad downloads that pair with this build:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> ($12) contains the export and validator scripts that produce the 96 PNGs; the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> ($9) holds the pricing sheets, templates and product notes; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> ($18) bundles both kits; and the <a href="https://wingzz.gumroad.com/l/wordless-sticker-mega-pack">Wordless Sticker Mega Pack</a> ($9) is the live 96-sticker, two-ZIP product this article measures. All four check out on Gumroad.</p>
