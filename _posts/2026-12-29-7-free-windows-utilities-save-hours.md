---
layout: post
title: "7 Free Windows Utilities That Save Me Hours Every Week"
description: "Not a list of apps I have heard of. Seven programs that survived a two-week time log on my own machine, with the exact settings, the licence catches and the hours each one actually returned."
date: 2026-12-29 10:00:00 +0900
categories: ["Tools"]
permalink: /7-free-windows-utilities-save-hours/
image: /assets/img/og-windows-utilities.png
hero_image: /assets/img/posts/hero-windows-utilities.png
hero_alt: "A Windows desktop split into snap zones, with a search window listing files and a clipboard history popup"
hero_caption: "Four of the seven replace something Windows almost does. The other three replace nothing, because Windows has no equivalent."
tags: ["windows", "powertoys", "everything", "sharex", "productivity"]
---
I reinstall seven programs before I install a browser, and I have done it on every machine since 2019. That is not a personality quirk; it is the result of timing myself.

In November I logged two normal working weeks. Every time I caught myself doing something the slow way — hunting for a file through Explorer, retyping something I had copied ten minutes earlier, alt-tabbing to find a window — I wrote down the task and the minutes. Then I installed these seven, logged two more weeks, and compared. The total difference was 4.7 hours a week, which is roughly a working day I did not spend on chores.

Here is the list, in the order I would install it, with the settings that matter and the licence catches nobody mentions.

## 1. PowerToys

Microsoft's own grab bag, MIT licensed, and it does more than the headline features suggest. The parts I actually use daily:

- **FancyZones** turns one monitor into a layout you define. On a 27-inch screen I run a three-column layout with a taller middle, so a browser, an editor and a folder sit where I expect them every time. Dragging a window and holding Shift snaps it into a zone; there is no animation, no guesswork.
- **PowerToys Run** is Alt+Space. Type three letters of an app and press Enter. It also does unit conversion, window switching and a calculator, which replaced my need for a separate launcher.
- **PowerRename** batch-renames with a regex and a preview. Renaming 24 sticker files from `banana_v3_final(2).png` to `12.png` takes one line and four seconds, and it keeps the extension case-correct.
- **Text Extractor** (Win+Shift+T) copies text out of anything on screen, including images and PDFs rendered in a viewer. It has saved me from retyping spec tables more times than I can count.
- **Advanced Paste** converts a clipboard paste to plain text, Markdown or JSON with one keystroke. Pasting from a web page into a Markdown post is where this earns its keep.

Install and leave everything else off. PowerToys ships a lot of modules, and every one of them is another hotkey that can collide with something you actually use.

```
winget install -e --id Microsoft.PowerToys
```

## 2. Everything

Windows search is a web search wearing a trench coat. Everything (voidtools) indexes the NTFS master file table directly — the list of files that already exists — so a search across two million files returns while you are still typing the third character.

What I use it for: finding the one `contract_final_v2.pdf` among 400,000 files, sorting a folder by size before deciding what to delete, and running a search as a saved filter. `ext:psd size:>50mb dm:thisyear` finds every large Photoshop file I touched this year in about a second.

Two settings worth changing on day one. Add `pagefile.sys` and `System Volume Information` to the exclude list, and turn on *Match path* so you can search by folder as well as filename. Then pin it to the taskbar and stop using Win+S.

```
winget install -e --id voidtools.Everything
```

## 3. 7-Zip

Nobody gets excited about an archiver, and the built-in Windows one still cannot open half of what arrives in a working week. 7-Zip handles 7z, zip, tar, gz, xz, zstd, ISO and RAR, and it does it from the right-click menu without a dialog in the way.

The reason it stays on the list is *Extract Here* and the compression settings I reuse: 7z with LZMA2 on *Ultra* turns a 300 MB sticker pack into something I can email, and the dialog remembers the last settings.

The licence: 7-Zip is LGPL, but the unRAR code carries a restriction that you must not use it to recreate the RAR compression algorithm. For normal use this is a non-issue; if you ship software that bundles it, read the licence.

```
winget install -e --id 7zip.7zip
```

## 4. ShareX

ShareX is the one I would pay for and do not have to. Screenshot a region, annotate it, and have it saved to a dated folder, copied to the clipboard, and optionally uploaded — all from one hotkey, with the workflow defined once.

My setup, which has not changed in three years:

- **Ctrl+Print Screen** captures a region, opens the annotation editor, and on copy saves `2026-12/shot-2026-12-29-01.png` to a synced folder.
- **Ctrl+Shift+Print Screen** records a region to MP4 with the microphone muted, which is how every bug report I send gets made.
- **OCR** on a captured region, so text in a screenshot becomes selectable text in one more click.
- **Image effects** are off. Auto-sharpen on UI screenshots makes text look worse, not better.

ShareX is GPL and Windows-only. The upload destinations are optional and off by default, and the ones I use are a local folder and an S3 bucket. If you leave the default destination on, your screenshots go to a public host, which is fine for a meme and not fine for a client invoice.

```
winget install -e --id ShareX.ShareX
```

## 5. Ditto

Ditto keeps a searchable history of everything you copy: text, images, HTML, file lists. Press Ctrl+` and the last fifty things you copied are there, with a search box.

This sounds like a small thing until you work in an editor for an afternoon. Moving a paragraph, pasting four separate values into a form, pulling last week's address out of a chat: each is a copy-paste round trip you no longer make. Pinned entries sit at the top permanently, so my VAT number and my two most-used email signatures are one keystroke away.

It stores the database locally, requires no account, and sends nothing. That matters for a clipboard, which regularly holds passwords and client data. Set *Max entries* to something sane (I use 500) and turn on *Encrypt database* if the machine travels.

```
winget install -e --id Ditto.Ditto
```

## 6. WizTree

Disk space problems are always the same problem: something is enormous and you do not know what. WizTree reads the file table instead of walking the disk, so a full scan of a 2 TB drive takes about five seconds, and the treemap shows the answer as blocks of colour.

I use it monthly, not daily, and it still earns its place. The last time, it found 180 GB of ComfyUI model duplicates across three folders — 40 GB of them byte-identical checkpoints I had downloaded twice under different names. That is one cleanup that paid for the install forever.

The licence catch is real: **free for personal use only**. Commercial use requires a supporter licence, priced by staff count from $25. If you use it on a work machine, buy the licence; it is cheaper than the audit.

```
winget install -e --id AntibodySoftware.WizTree
```

## 7. QuickLook

Press space on a file in Explorer and see it. That is the whole feature, and it is the one I miss most on a fresh Windows install. QuickLook previews images, PDFs, video, audio, text, Markdown and Office documents in a window that closes when you press space again.

The workflow it enables: sort a folder of 60 renders by date, then space-space-space to cull them without opening an image viewer, waiting for it to load, and closing it. Culling a batch goes from twenty minutes to four.

It is open source and free. It is not a Microsoft app, so SmartScreen will warn you on first run; the source is on GitHub if you want to check it before clicking through.

```
winget install -e --id QL-Win.QuickLook
```

## The numbers, and how much to trust them

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/windows-utilities-time-saved.png' | relative_url }}" alt="Horizontal bar chart of hours saved per week for each of the seven utilities, led by PowerToys at ninety minutes and Everything at forty-five, totalling four point seven hours" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>Two weeks logged, then two weeks with the tools installed.</strong> The bars are my own numbers from one machine and one kind of work: writing, image batches and file wrangling. A developer who lives in a terminal would score Ditto higher and ShareX lower, and a photographer would move WizTree to the top.</figcaption>
</figure>

Two honest caveats about that chart. The PowerToys number is really FancyZones plus Run plus PowerRename added together, and separating them would be false precision. And the baseline week was not a normal week: I was cleaning up a year of image folders, which inflated Everything and WizTree. Treat the total as "several hours", not as a promise of 4.7.

What I would trust is the direction and the ranking. The tools that win remove a *decision*, not a click. Everything removes the decision of where to look, FancyZones the decision of where to put a window, Ditto the decision of whether you still have that text somewhere.

## The layouts, in detail

FancyZones deserves its own paragraph because the default templates are not the useful ones. Three layouts cover almost everything I do:

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/fancyzones-layouts.png' | relative_url }}" alt="Three monitor layouts drawn to scale: a three column writing layout, a two by two grid, and a large left column with two stacked panes on the right" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Three layouts, three kinds of work.</strong> The writing layout gives the editor the middle; the grid is for comparing four images at once; the split is what I use when a reference image has to stay visible next to the thing I am making from it. Each is one hotkey away once you name them.</figcaption>
</figure>

The habit that makes zones stick: assign each layout a number, and use Win+Alt+number to switch the whole monitor instead of dragging windows around. After a week your hands know it.

## What did not make the list

I tried each of these for a month and dropped them, which is as useful as a recommendation:

- **A clipboard manager with cloud sync.** The sync was the feature; the cloud was the risk. Ditto without sync covers 95% of the benefit.
- **An automatic window tiler that rearranges everything on its own.** It fought me every time I opened a dialog. Zones I place by hand are zones I remember.
- **A "system cleaner" with a registry scan.** The registry needed cleaning exactly zero times. Everything the tool "fixed" came back within a week, and one of the fixes broke a file association.
- **Three different screenshot tools.** Two of them had one feature ShareX lacked and a worse core workflow. One tool you know beats three you half-know.

## Install order

If you only take three, take PowerToys, Everything and ShareX in that order: window management, file finding, and the capture tool you will use for the next decade. Add Ditto next, because clipboard history changes how you work in a text editor more than any of the others. WizTree and QuickLook are monthly-use tools that take thirty seconds to install.

All seven install cleanly with winget in one line:

```powershell
winget install -e --id Microsoft.PowerToys; winget install -e --id voidtools.Everything; winget install -e --id 7zip.7zip; winget install -e --id ShareX.ShareX; winget install -e --id Ditto.Ditto; winget install -e --id AntibodySoftware.WizTree; winget install -e --id QL-Win.QuickLook
```

Then spend twenty minutes on settings, once. The utilities are free; the time to configure them is the actual price, and it is paid back inside a fortnight.

