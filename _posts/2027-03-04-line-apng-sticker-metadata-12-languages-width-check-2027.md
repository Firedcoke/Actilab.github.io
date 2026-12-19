---
layout: post
title: "LINE Animated (APNG) Sticker Metadata in 12 Languages: Title and Description Width Rules, Character Budgets and a Pre-Submission Validator (2027)"
description: "LINE counts full-width characters as 2. Here is how the 40-width title and 160-width description limits work across 12 languages, what the 12-language APNG metadata for two sets actually measures, the APNG image rules (24 stickers, 320 x 270, 5-20 frames, 1 MB), and a Python validator to run before you submit."
date: 2027-03-04 10:00:00 +0900
categories: ["Tools"]
permalink: /line-apng-sticker-metadata-12-languages-width-check-2027/
image: /assets/img/og-line-apng-metadata.png
hero_image: /assets/img/posts/hero-line-apng-metadata.png
hero_alt: "Three cards showing the LINE title width limit of 40, the description width limit of 160, and the APNG rule of 24 stickers at 320 x 270 with 5 to 20 frames"
hero_caption: "Two numbers govern every LINE sticker title and description, and they count full-width characters as 2."
tags: ["line-stickers", "apng", "animated-stickers", "metadata", "localization", "creators-market", "width-check", "python", "2027"]
---
A LINE sticker set is reviewed twice: once as 24 images, and once as text that has to fit a counter most creators never look at. LINE's sticker guidelines cap the title at 40 characters and the description at 160, and they count Asian-language characters and some symbols as 2 characters each. That turns a 17-character Japanese title into 31 of 40, and it turns a 160-width Simplified Chinese description into a field with zero headroom.

This piece is about that second review. It covers the 12 display languages LINE lets you register, how the width counter works, what two animated (APNG) sets actually measure in all 12 languages, the six languages whose first draft described a static set instead of an animated one, the APNG image rules that sit next to the text, and a small Python validator you can run before the submit button. The rules and prices come from LINE's own guideline and help pages and the LINE STORE notice, read on 19 December 2026; the measured widths come from the submitted metadata of the Owl and Mole APNG sets.

## Quick answer

| Field | Limit | How LINE counts it | What that means in practice |
| --- | --- | --- | --- |
| Sticker title | 40 | Full-width and Asian characters count as 2; half-width (ASCII) counts as 1; emoji not supported | 40 English letters, or 20 full-width CJK characters, or a mix |
| Sticker description | 160 | Same weighted count | 160 English letters, or 80 full-width CJK characters |
| Creator name | 50 | Same weighted count | Keep it identical in every language |
| Copyright | 50 | Half-width alphanumeric characters only | 50 characters of ASCII letters and digits |
| Languages | 12 | English is required; any unregistered language falls back to English | English is the fallback for everyone you did not translate for |
| Animated sticker set | 8, 16 or 24 stickers | One set per submission | 24 is the standard size for a paid pack |
| Animated sticker image | 320 x 270 px max | Either width or height at least 270 px; APNG with .png extension; RGB; transparent | Every frame in one APNG has the same size |
| Animation timing | 1-4 seconds playback, 1-4 loops | Playback time x loops cannot exceed 4 seconds; playback only in whole seconds | 10 frames at 100 ms x 3 loops = 3.000 s |
| Frames | 5-20 per sticker | Identical frames may be merged; a file with all frames identical fails upload | Some movement must exist in every sticker |
| File size | 1 MB per sticker; 60 MB per ZIP | Current guideline, not the old 300 KB figure | 24 stickers cap out at 24 MB of images |
| Main image and tab | 240 x 240 APNG and 96 x 74 PNG | The first frame of each APNG is the shop still image | Put your best expression in frame 1 |

**The one-line version:** write every title to 40 width and every description to 160 width where any non-ASCII character costs 2, register all 12 languages with English as the fallback, put the word "animated" into the title or description of every language for an APNG set, and run a width check on the CSV before you paste anything into the dashboard.

## Why the width counter is the first thing to check

The official LINE Creators Market guideline page for stickers lists the field limits in a small table: sticker title up to 40 characters, creator name up to 50, sticker description up to 160, copyright up to 50, with the footnote that Asian language characters and some symbols count as 2 characters each. The animated sticker guideline repeats the same text limits and adds the image rules.

Three consequences follow, and they explain most of the metadata mistakes I see.

1. **The limit is width, not letters.** A Japanese title I submitted uses 17 characters and measures 31. A Korean title uses 20 characters and measures 34. A Spanish title uses 30 characters and measures 31 because two accented letters cost 2 each in the conservative count. Reading raw `len()` in Python will tell you the wrong number for every language except English.
2. **A CJK title has room for about 20 characters.** 40 / 2 = 20. A description has room for 80. If your Japanese title is 18 characters it is already at 36; there are only 4 width left, which is two more CJK characters.
3. **Punctuation is not free.** A full-width comma or full-width space costs 2. A half-width colon and space cost 2 together. The difference between a title that fits and one that the dashboard rejects is often one punctuation mark.

### The exact rule I validate against

LINE's public pages say "full-width characters count as 2" and "some symbols count as 2". For a pre-submission check the safe rule is:

```text
width(s) = sum(1 if ord(c) < 128 else 2 for c in s)
```

That treats ASCII (letters, digits, ASCII punctuation and the ASCII space) as 1 and every other character as 2: kanji, kana, hangul, hanzi, Thai, full-width punctuation and accented Latin letters such as e-acute or u-umlaut. It is slightly stricter than a browser counter for accented Latin text, which is the direction you want to err in: if the conservative count is under the limit, the real one is too.

Emoji are not supported at all. LINE's guideline footnote says so explicitly, and a validator should reject the common emoji blocks rather than count them.

## The 12 display languages and how LINE shows them

LINE's Creators App help centre lists the languages available for displaying item information (titles, descriptions and creator names): 12 in total. The list is:

- English (required)
- Japanese
- Korean
- Simplified Chinese
- Traditional Chinese
- Thai
- Indonesian
- German
- French
- Italian
- Portuguese (Brazil)
- Spanish

The help page explains the display rule: an item's sales page automatically matches the user's language setting, and if you did not submit a translation for that language, the page is shown in English. A secondary guide summarizing the same help page lists the identical 12 languages and repeats the fallback rule.

That has two design consequences:

- **English is not one of twelve; it is the floor under the other eleven.** Anyone in a country whose language you skipped sees the English title and description. Write the English copy as if it has to sell the set alone, because for unregistered languages it does.
- **Register every language you can actually write.** A Japanese user is more likely to tap a Japanese title than an English one, and a German buyer searching "Nachtschicht Sticker" has no way to find an English-only listing. The 12-language block is the cheapest distribution expansion a sticker set has: no new art, no new review of the images.

In the dashboard the languages are added one at a time from the item's information screen with an Add button. Each language carries its own title and description and its own 40 / 160 width limits. English cannot be removed.

## What two APNG sets measure in all 12 languages

These are the measured widths for the two animated sets: Bueong the Night-Shift Owl (set 1) and Dudi the Mechanic Mole (set 1). The first six languages were submitted with the original set; Simplified Chinese, German, French, Italian, Portuguese (Brazil) and Spanish were added later. Width uses the conservative rule above; raw characters are the plain `len()` count.

### Bueong, Night-Shift Owl (APNG)

| Language | Title raw chars | Title width / 40 | Title headroom | Description raw chars | Description width / 160 | Description headroom |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| English | 40 | 40 | 0 | 154 | 154 | 6 |
| Japanese | 17 | 31 | 9 | 79 | 154 | 6 |
| Korean | 20 | 34 | 6 | 87 | 158 | 2 |
| Traditional Chinese | 19 | 28 | 12 | 81 | 158 | 2 |
| Thai | 23 | 36 | 4 | 86 | 152 | 8 |
| Indonesian | 36 | 36 | 4 | 155 | 155 | 5 |
| Simplified Chinese | 19 | 28 | 12 | 82 | 160 | 0 |
| German | 35 | 36 | 4 | 156 | 160 | 0 |
| French | 31 | 32 | 8 | 150 | 154 | 6 |
| Italian | 30 | 30 | 10 | 153 | 154 | 6 |
| Portuguese (Brazil) | 31 | 31 | 9 | 156 | 158 | 2 |
| Spanish | 30 | 31 | 9 | 152 | 156 | 4 |

### Dudi, Mechanic Mole (APNG)

| Language | Title raw chars | Title width / 40 | Title headroom | Description raw chars | Description width / 160 | Description headroom |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| English | 40 | 40 | 0 | 156 | 156 | 4 |
| Japanese | 21 | 40 | 0 | 81 | 158 | 2 |
| Korean | 23 | 39 | 1 | 89 | 160 | 0 |
| Traditional Chinese | 21 | 36 | 4 | 78 | 152 | 8 |
| Thai | 24 | 39 | 1 | 87 | 158 | 2 |
| Indonesian | 35 | 35 | 5 | 153 | 153 | 7 |
| Simplified Chinese | 15 | 26 | 14 | 74 | 144 | 16 |
| German | 37 | 37 | 3 | 152 | 154 | 6 |
| French | 34 | 36 | 4 | 144 | 153 | 7 |
| Italian | 32 | 32 | 8 | 158 | 158 | 2 |
| Portuguese (Brazil) | 35 | 36 | 4 | 155 | 159 | 1 |
| Spanish | 32 | 33 | 7 | 156 | 158 | 2 |

The pattern is worth reading carefully.

- **English titles are at exactly 40 in both sets.** Zero headroom. Any edit to the English title, even adding a single letter, overflows unless something is removed.
- **Japanese Dudi and Korean Dudi descriptions are at the ceiling.** A Japanese title at 40 is 21 characters; the Korean description at 160 is an 89-character paragraph where every hangul syllable costs 2 and every ASCII letter, digit, space or middle dot costs 1.
- **The six later languages are not all roomy.** German is at 160 in the Bueong description (0 headroom), Portuguese (Brazil) at 159 in Dudi's description (1 headroom), and Thai and Korean sit at 1-2 headroom in Dudi. The languages with the most slack are Simplified Chinese (14-16 headroom in Dudi) and Traditional Chinese (12 in Bueong).
- **Accented Latin adds up.** German, French, Italian, Portuguese and Spanish titles are 30-37 raw letters but measure 30-37 width because the accents add 1 each (an accented letter is 2 instead of 1). A 31-letter Portuguese title can easily measure 33-34.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/line-apng-metadata-1.png' | relative_url }}" alt="Bar chart of LINE title width by language for the Bueong animated set against the 40 width limit, a table of description width against the 160 limit, the width counting rule, the LINE APNG image specs and the July 2026 static sticker price revision" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>Twelve languages against a 40-width ceiling.</strong> English titles sit at exactly 40 (0 headroom); Japanese 31, Korean 34, Traditional Chinese 28, Thai 36, Indonesian 36, Simplified Chinese 28, German 36, French 32, Italian 30, Portuguese (Brazil) 31, Spanish 31. The description field runs to 160, and Simplified Chinese and German already measure 160.</figcaption>
</figure>

## The "animated" problem: static copy reused for an APNG set

The original six-language metadata for these sets was written when the sets were planned as static stickers. When the animated APNG versions were prepared, the six original languages were fine (the sets were announced as animated), but the six later translations (Simplified Chinese, German, French, Italian, Portuguese (Brazil) and Spanish) had been translated from the static copy. They described "24 replies" or "24 stickers" without saying anywhere that the set moves.

That is a review risk with a simple cause: the text was written for one product and the images belonged to another. The guideline for animated stickers says the set is an animated sticker set, and a reviewer checking whether the title and description match the images has a fair question when the word "animated" is missing in half the languages.

The rule I now enforce: **every language of an APNG set carries an animated marker in the title or the description, or both.** The word differs by language, and it costs width:

| Language | Animated marker (English label) | Width cost | Typical placement |
| --- | --- | ---: | --- |
| English | "Animated" | 8 | Title or description |
| Japanese | 3-character animated word | 6 | Title or description |
| Korean | 4-syllable animated word | 8 | Title or description |
| Traditional Chinese | 2-character animated word | 4 | Prefix to the title |
| Simplified Chinese | 2-character animated word | 4 | Prefix to the title |
| Thai | animated loanword (long) | 12+ | Swap, do not append |
| Indonesian | "animasi" or "bergerak" | 7-8 | Description |
| German | "Animierter" / "animiert" | 8-9 | Title rewrite |
| French | "anime" / "animees" | 5-6 | Title or description |
| Italian | "animato" / "animata" | 6-7 | Title rewrite |
| Portuguese (Brazil) | "animada" / "animado" | 6-7 | Title rewrite |
| Spanish | "animado" / "animada" | 6-7 | Title rewrite |

### Worked edits that fit the 40 and 160 ceilings

These are measured with the same width function. The native-language strings are not printed here (this post is ASCII-only); the width figures are the measured results.

**Bueong title (English, 40/40):**

```text
Before:  Night-Shift Owl Bueong 1: Sleepy Replies              40
Edit A:  Animated Owl Bueong 1: Sleepy Replies                 37   (swap "Night-Shift " for "Animated ")
Edit B:  Night-Shift Owl Bueong 1 - Animated                   35
```

**Bueong description (English, 154/160):**

```text
Swap "wordless" (8) for "animated" (8):  154 -> 154   (fits, 6 headroom)
Append " Animated" (9):                  154 -> 163   (over by 3)
```

The swap is the cleanest English edit: "24 animated replies" has exactly the same width as "24 wordless replies", so the description stays at 154 and the metadata still promises wordless art. For an animated set the art is wordless but the stickers move; the description can say both if a comma and a few letters fit.

**Bueong title edits in the other languages:**

| Language | Before width | Edit | Result | Headroom |
| --- | ---: | --- | ---: | ---: |
| Japanese | 31 | Append a space plus the 3-character animated word (7 width) | 38 | 2 |
| Korean | 34 | Replace the 4-syllable "shift work" phrase and its space (9 width) with the 4-syllable animated word and its space at the front | 34 | 6 |
| Traditional Chinese | 28 | Prefix the 2-character animated word (4 width) | 32 | 8 |
| Simplified Chinese | 28 | Prefix the 2-character animated word (4 width) | 32 | 8 |
| German | 36 | Rewrite: drop the long shift word and lead with the animated adjective (measured with the accented letters counted as 2) | 34 | 6 |
| French | 32 | Append the feminine plural animated word: overflows to 41; drop "de nuit" and keep the shorter French title (measured with accents) | 33 | 7 |
| Italian | 30 | Rewrite with the animated adjective and a shorter time-of-day phrase (measured) | 28 | 12 |
| Portuguese (Brazil) | 31 | Rewrite with the feminine animated adjective and a shorter phrase (measured) | 30 | 10 |
| Spanish | 31 | Rewrite with the masculine animated adjective and a shorter phrase (measured) | 29 | 11 |

**Dudi title edits:**

| Language | Before width | Edit | Result | Headroom |
| --- | ---: | --- | ---: | ---: |
| English | 40 | Replace "Field Replies" with "Animated" | 35 | 5 |
| Japanese | 40 | Rewrite with the animated word first and drop the trailing "stamp" word: 35 | 35 | 5 |
| Korean | 39 | Move the animated word to the front and shorten the field phrase: 37 | 37 | 3 |
| Traditional Chinese | 36 | Prefix the 2-character animated word (4 width): 40 | 40 | 0 |
| Simplified Chinese | 26 | Prefix the 2-character animated word: 30 | 30 | 10 |
| German | 37 | Rewrite with the animated adjective plus Dudi: 28 (or keep the mole word: 37) | 28-37 | 3-12 |
| French | 36 | Swap the trade word for the feminine animated adjective: 34 | 34 | 6 |
| Italian | 32 | Rewrite with the animated adjective: 30 (or shorter: 28) | 28-30 | 10-12 |
| Portuguese (Brazil) | 36 | Swap the trade ending and add the feminine animated adjective: 31 | 31 | 9 |
| Spanish | 33 | Swap the trade phrase for the masculine animated adjective: 27 | 27 | 13 |

The exact strings will differ by translator; the point is the method. You do not append a word to a full field. You find a phrase of equal or greater width, replace it with the animated marker, and re-measure.

## The APNG image rules that sit next to the text

Text is half the submission. The animated sticker guideline (read 19 December 2026) lists the image requirements:

| Item | Rule |
| --- | --- |
| Sticker count | 8, 16 or 24 animated stickers per set |
| Sticker image size | Up to 320 x 270 px; either the width or the height must be at least 270 px; all frames in one APNG share the same size |
| Sticker file format | APNG with a .png extension, RGB colour space, transparent background |
| Main image | 1 image, 240 x 240 px, APNG |
| Chat thumbnail icon | 1 image, 96 x 74 px, PNG (static); the small play symbol is added by LINE automatically, do not draw it |
| Frames per sticker | 5 to 20 |
| Playback time | Up to 4 seconds per sticker, chosen in whole seconds (1, 2, 3 or 4; 1.5 s is not allowed) |
| Loops | 1 to 4 per sticker; playback time x loops must be 4 seconds or less |
| File size | 1 MB or less per sticker; 60 MB or less for a ZIP upload |
| Frame 1 | Shown as the still image in chats that do not animate and in the shop |
| Margins | Delete non-animated margins before assembling the APNG |
| Validation traps | Repeated identical frames may merge into one; a file whose frames are all identical fails upload |

### Timing arithmetic you can do before rendering

The timing rule is a multiplication, not a sum: playback time times loops must be 4 seconds or less. The guideline gives worked examples:

```text
1 second (20 frames) x 4 loops = 4 seconds   OK
4 seconds (20 frames) x 1 loop = 4 seconds   OK
1 second (50 frames) x 1 loop = 1 second     FAIL: over 20 frames
3 seconds (20 frames) x 2 loops = 6 seconds  FAIL: over 4 seconds
```

A 10-frame loop at 100 ms per frame is 1.000 second. Three loops is 3.000 seconds, which is why the 24 animated stickers in a set can all run at 10 frames, 100 ms, 3 loops and stay inside the limit. A 20-frame loop at 100 ms is 2.000 seconds; two loops is exactly 4.000 seconds. A 20-frame loop at 50 ms is 1.000 second; four loops is 4.000 seconds.

The file-size rule is the one people misremember. Older guides still repeat "300 KB per sticker". MochiStamp's animated sticker guide (updated November 2026) and the current guideline both put the limit at 1 MB per sticker; the 300 KB figure belongs to animated emoji at 180 x 180 px, a different product. The current guideline also notes that an entire set submitted as a ZIP must be 60 MB or smaller, and that APNGs with heavy gradients, large moving backgrounds or wide flame and sparkle effects are the ones likely to blow past 1 MB. Flat colours, a restricted palette and recycled frames are what keep an APNG small.

A practical budget for a 24-sticker animated set:

```text
24 stickers x 1 MB max per sticker = 24 MB max of sticker images
24 MB < 60 MB ZIP cap, so a full-size set still clears the ZIP ceiling with room to spare
A typical 320 x 270, 10-frame flat-colour APNG sits well under 300 KB
```

## LINE sticker pricing and what a sale pays in 2027

Metadata is worth doing because the sticker shelf is a real store. Two numbers from LINE's own notice matter for any listing copy that mentions price:

1. **The static minimum price rose on 1 July 2026.** LINE STORE's notice dated 1 June 2026 says creator stickers (static only) moved from "From JPY 120" to "From JPY 190" (LINE Sticker Shop: from 50 coins to from 70 coins). The notice states that animated stickers, pop-up stickers, effect stickers, big stickers, custom stickers and message stickers are not covered by that price revision. The old JPY 120 minimum is out of date for static sets; the current starting point is JPY 190 (70 coins).
2. **The creator share is calculated from the sale price minus the platform fee, then halved.** A pricing breakdown published by TOOL LAB (25 September 2026, updated 23 November 2026) explains the current arithmetic: creator payout = (gross sales - platform fee) x 50%. LINE STORE charges a 30% platform fee, so the effective share of the list price is 35%.

| Where the sticker was bought | Gross from a JPY 190 (70 coin) sale | Platform fee | Creator payout |
| --- | ---: | ---: | ---: |
| LINE STORE (web) | JPY 190 | 30% | JPY 66.5 (35.0%) |
| LINE app on iPhone | 70 coins x JPY 2.13 = JPY 149.1 | 26% | JPY 55.2 |
| LINE app on Android | 70 coins x JPY 2.13 = JPY 149.1 | 30% | JPY 52.2 |

The JPY 1,000 payout threshold means 16 sales at JPY 66.5 reach it (15 sales are JPY 997.5). The same article records that the author's animated stickers were shown as "from JPY 250" in the dashboard as of 17 October 2026 because the animated category was not part of the July 2026 revision. That is a single creator's dashboard, not a published price table, so check your own submission screen for animated price options; do not apply the static JPY 120 figure to anything you publish in 2027.

The choice of price is independent of the metadata, but the description usually carries a line about the 24 stickers in the set. Keep the numbers consistent: "24 animated stickers" in the text, 24 images in the ZIP, and a price tier that exists on the submission screen. The same account also sells the still-art counterpart, the <a href="https://wingzz.gumroad.com/l/wordless-sticker-mega-pack">Wordless Sticker Mega Pack</a> ($9 for 96 wordless PNG stickers in four sets), which is the pack the 12-language titles describe when the set is static rather than animated.

## A pre-submission validator in Python

This is the script I run on the metadata CSV before pasting anything into the dashboard. It reads a CSV with `set_code, lang_code, title, description, creator, copyright, is_animated` and prints a PASS/FAIL line per field plus the headroom.

```python
import csv
import sys
import unicodedata

LANG_CODES = ["EN", "JA", "KO", "ZH-TW", "TH", "ID", "ZH-CN", "DE", "FR", "IT", "PT-BR", "ES"]
ANIMATED_WORDS = {
    "EN": ["animated", "animation"],
    "JA": ["\u30a2\u30cb\u30e1", "\u52d5\u304f"],
    "KO": ["\uc6c0\uc9c1\uc774\ub294"],
    "ZH-TW": ["\u52d5\u614b", "\u52d5\u756b"],
    "ZH-CN": ["\u52a8\u6001", "\u52a8\u753b"],
    "TH": ["\u0e41\u0e2d\u0e19\u0e34\u0e40\u0e21\u0e0a\u0e31\u0e19"],
    "ID": ["animasi", "bergerak"],
    "DE": ["animiert"],
    "FR": ["anim"],
    "IT": ["animat"],
    "PT-BR": ["animad", "anima"],
    "ES": ["animad", "anima"],
}
BANNED_PLATFORMS = ["whatsapp", "telegram", "wechat", "viber", "kakao", "kakaotalk"]


def width(s):
    """LINE count: ASCII = 1, every other character = 2 (conservative)."""
    return sum(1 if ord(c) < 128 else 2 for c in s)


def has_emoji(s):
    for c in s:
        o = ord(c)
        if (0x1F000 <= o <= 0x1FAFF) or (0x2600 <= o <= 0x27BF) \
                or o in (0xFE0F, 0x200D) or (0x2190 <= o <= 0x21FF):
            return True
    return False


def check_row(row, errors):
    sc, lc = row["set_code"], row["lang_code"]
    tag = f"{sc}/{lc}"
    title, desc = row["title"], row["description"]
    creator, copy = row.get("creator", ""), row.get("copyright", "")

    tw, dw = width(title), width(desc)
    cw, rw = width(creator), width(copy)
    if tw > 40:
        errors.append(f"{tag}: title width {tw} > 40")
    if dw > 160:
        errors.append(f"{tag}: description width {dw} > 160")
    if creator and cw > 50:
        errors.append(f"{tag}: creator width {cw} > 50")
    if copy and (rw > 50 or not copy.isascii() or not copy.isalnum()):
        errors.append(f"{tag}: copyright must be <= 50 ASCII letters/digits")
    if has_emoji(title) or has_emoji(desc):
        errors.append(f"{tag}: emoji is not supported")
    low = (title + " " + desc).lower()
    for name in BANNED_PLATFORMS:
        if name in low:
            errors.append(f"{tag}: other platform name '{name}'")
    if row.get("is_animated", "").lower() == "true":
        blob = (title + " " + desc).lower()
        if not any(w.lower() in blob for w in ANIMATED_WORDS[lc]):
            errors.append(f"{tag}: animated set but no animated marker")
    print(f"{tag:10s} T {tw:3d}/40 (headroom {40 - tw:2d})  "
          f"D {dw:3d}/160 (headroom {160 - dw:2d})  "
          f"chars T {len(title):3d} D {len(desc):3d}")


def main(path):
    rows = list(csv.DictReader(open(path, encoding="utf-8-sig")))
    errors = []
    by_set = {}
    for row in rows:
        by_set.setdefault(row["set_code"], set()).add(row["lang_code"])
        check_row(row, errors)
    for sc, langs in by_set.items():
        missing = set(LANG_CODES) - langs
        if missing:
            errors.append(f"{sc}: missing languages {sorted(missing)}")
        if "EN" not in langs:
            errors.append(f"{sc}: English is required")
    seen = {}
    for row in rows:
        key = (row["lang_code"], row["title"].strip())
        if key in seen:
            errors.append(f"duplicate title {row['lang_code']}: {seen[key]} and {row['set_code']}")
        seen[key] = row["set_code"]
    print(f"\nrows={len(rows)} errors={len(errors)}")
    for e in errors:
        print(" -", e)
    return 1 if errors else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1]))
```

Run against the 24 rows (two sets x 12 languages) of the recorded metadata, the script prints one line per row and `rows=24 errors=0`. The headroom column is the useful part: it tells you where an edit will fit before you make it.

### What the validator catches that a spell-checker does not

| Check | Why it fails in review or at the dashboard |
| --- | --- |
| Title width over 40 | The dashboard rejects the field or truncates it |
| Description width over 160 | Same; the last sentence with the list of replies disappears |
| Emoji in title or description | Guideline says emoji are not supported |
| Another messenger name | The guideline does not allow promoting other platforms |
| Missing English row | English is the required language and the fallback |
| Missing language row in the 12 | The set silently falls back to English for that market |
| Duplicate title in the same language | LINE requires the title to be unique per set in that language |
| Animated set with no animated marker | Text and images stop matching |
| Copyright with non-ASCII or spaces | Copyright is half-width alphanumeric only |
| Accented letters counted as 1 | Real width is larger than the naive count; this is the trap the conservative function avoids |

## Localisation rules that make a 12-language listing read like one product

Width is the mechanical part. The editorial part is keeping the product recognizable across 12 languages.

1. **Keep the character name identical.** "Bueong" and "Dudi" stay "Bueong" and "Dudi" in every language, even when the descriptive noun changes (owl, mole, hibou, gufo, coruja, buho). Buyers searching the name find the same set in every storefront.
2. **Translate the role, not the pun.** A night-shift owl is "night-shift owl" in every language. A translator who invents a new joke breaks the match between the title and the pictures.
3. **Keep the reply list short and parallel.** The English description lists 8-12 words for the sticker meanings. In Japanese and Chinese the same list costs 2 per character, so list the 8-10 most useful replies and stop before 80 characters.
4. **Use half-width punctuation inside mixed text.** An ASCII colon and space costs 2 width; a full-width comma also costs 2, but an ASCII comma costs 1. Where the language allows it, the half-width mark buys a little headroom.
5. **No emoji, no other platform names, no "follow me" calls.** These are the classic rejection reasons in text.
6. **Use the space in the description for the promise.** The strongest 12-language description template is: character + set size + "wordless" + animated marker + list of 8-10 replies. The 160-width budget fits all five parts in every one of the 12 languages if you do not repeat yourself.
7. **Re-measure after every edit.** A one-character change in a Japanese title can be 2 width; in German an adjective can add 9.

## Actionable next steps

1. Copy the 12-language list and the width function into a spreadsheet column or the script above; never count characters by eye for non-ASCII text.
2. Draft English first to 40 / 160, then leave 9 width of headroom in the title if the set is animated (or plan a swap, not an append).
3. Write each language's title under 40 and description under 160, then run the validator on the CSV: expect 24 rows and 0 errors for two sets.
4. For an APNG set, confirm the animated marker is present in all 12 titles or descriptions; the six late-added languages are where it was missing.
5. Check the image side in the same pass: 24 APNG stickers at up to 320 x 270 px, 5-20 frames, whole-second playback, playback x loops 4 seconds or less, 1 MB per sticker, 60 MB ZIP, 240 x 240 main APNG, 96 x 74 tab PNG.
6. Do not repeat the old JPY 120 minimum in 2027 copy. The static creator sticker minimum is JPY 190 (70 coins) from 1 July 2026, and animated stickers were not part of that revision.
7. Paste the validated text into the dashboard language by language, then re-read the dashboard preview in at least Japanese and English before submitting.

Where the figures in this article come from (accessed 19 December 2026):

- [LINE Creators Market: Sticker Guidelines](https://creator.line.me/en/guideline/sticker/) - title 40, creator 50, description 160, copyright 50; Asian characters and some symbols count as 2; emoji not supported
- [LINE Creators Market: Animated Sticker Guidelines](https://creator.line.me/en/guideline/animationsticker/) - 8/16/24 stickers, 320 x 270 max (one side at least 270), 1 MB per sticker, 60 MB ZIP, RGB, transparent, 5-20 frames, 1-4 second playback, 1-4 loops with 4 seconds total, 240 x 240 main APNG, 96 x 74 tab PNG, first frame still
- [LINE Creators Market: Animated Sticker Creation Guidelines](https://creator.line.me/en/guideline/animationsticker/detail/) - frame-order rules, whole-second playback, frame and loop limits, 1 MB current limit, images likely to exceed size limits
- [LINE Creators App Help Center: Available languages for displaying item information](https://help2.line.me/creators/web/pc?contentId=20005152&lang=en) - 12 languages, English required, automatic language match, English fallback
- [PetaPeta: Writing LINE Sticker Titles and Descriptions](https://petapetastamp.com/en/articles/sticker-title-description/) - character limit summary and up to 12 languages
- [PetaPeta: Selling LINE Stickers Overseas](https://petapetastamp.com/en/articles/sell-line-stickers-overseas/) - the 12 languages list and display rule summary
- [MochiStamp: LINE Sticker Title and Description Checker](https://mochistamp.com/en/tools/title-checker) - full-width counts as 2, half-width as 1; no emoji; copyright half-width alphanumeric
- [MochiStamp: How to Make Animated Stickers](https://mochistamp.com/en/animated-stickers) - updated 11 November 2026: current 1 MB limit vs the old 300 KB guides; 300 KB belongs to animated emoji at 180 x 180
- [vidsticker: LINE Creators Market guide](https://vidsticker.com/guides/line-creators-market/) - 1 November 2026 summary of the animated sticker limits
- [LINE STORE: Notice regarding price revision to some LINE stickers and emoji](https://store.line.me/notice/100026136/en) - 1 June 2026: creator stickers (static only) from JPY 120 to JPY 190, from 50 coins to 70 coins; animated stickers not covered
- [TOOL LAB: LINE sticker pricing and payout](https://tool-lab.jp/know-how/line-stamp-price-setting/) - 25 September 2026, updated 23 November 2026: payout = (gross - platform fee) x 50%, LINE STORE 30% fee, coin rate JPY 2.13, iPhone 26%, Android 30%, animated stickers shown from JPY 250 on 17 October 2026
- Local build records for the two sets: 24 metadata rows (2 sets x 12 languages), measured title and description widths with the conservative width function; six original languages submitted first, six languages added later

Widths and prices were read on 19 December 2026 and the rates can change; check your own dashboard before submitting. For the artwork side of an APNG set, see [APNG vs static sticker packs in 2027]({{ '/apng-vs-static-sticker-packs-2027-line-ogq-revenue-pricing/' | relative_url }}) and [LINE vs Naver OGQ vs Kakao in 2026]({{ '/line-vs-ogq-vs-kakao-sticker-store-2026/' | relative_url }}). For the review checklist that catches rejection reasons before submission, see [LINE and OGQ sticker rejection audit]({{ '/line-ogq-sticker-rejection-audit-preflight-checks/' | relative_url }}). For the production pipeline that exports 24 drawings to two store specs, see [24 drawings in, two store specs out]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }}). The three paid kits on the same Gumroad account follow the same price family: the $12 <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a>, the $9 <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a>, and the $18 <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a>.

<p class="callout"><strong>The four Gumroad downloads that pair with this workflow:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> ($12) holds the LINE and OGQ resize and validator pipeline that produces these sets; the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> ($9) is where the 12-language metadata, prompts and checklists live; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle</a> ($18) bundles both kits; and the <a href="https://wingzz.gumroad.com/l/wordless-sticker-mega-pack">Wordless Sticker Mega Pack</a> ($9) is the live 96-PNG, 4-character pack. All four check out on Gumroad.</p>
