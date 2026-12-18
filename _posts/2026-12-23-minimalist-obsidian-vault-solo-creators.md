---
layout: post
title: "Minimalist Obsidian Vault Setup for Solo Creators (No Plugin Bloat)"
description: "Five folders, nine plugins and a note template you can read in one screen. The setup I rebuilt after a plugin stack made a 1,842-note vault fragile, with the plugin audit and the daily loop that keep it small."
date: 2026-12-23 09:00:00 +0900
categories: ["Workflows"]
permalink: /minimalist-obsidian-vault-solo-creators/
image: /assets/img/og-minimalist-obsidian-vault.png
hero_image: /assets/img/posts/hero-minimal-vault.png
hero_caption: "Five folders on the left, one note open, nine plugins enabled."
hero_alt: "A sparse Obsidian window with five folders in the sidebar beside a single short note and a plugin counter"
tags: ["obsidian", "minimalism", "plugins", "workflow", "knowledge-management"]
---
In March 2026 an update to one of the 34 community plugins I had installed changed how it rendered task lists. Nothing was lost. The notes were fine, the files were fine. But for a week every list in the vault looked wrong, and every fix I tried needed a second plugin to work around the first, which needed a setting I had forgotten.

That is the failure mode nobody warns you about. It is not data loss, and it is not a crash. It is a vault where a single update can cost you a week, because thirty-four plugins made thirty-four small dependencies that only you understand.

I rebuilt the vault over two weekends. It now has five folders, nine plugins and 1,842 notes. It opens in about four tenths of a second on a 2019 laptop. Nothing in it needs maintenance I would not do anyway, which is the only definition of minimalist that matters.

## A folder should answer one question

The old vault had fourteen folders organised by kind: projects, areas, resources, archive, assets, inbox, temp. That taxonomy is beautiful for about three weeks. Then a draft that becomes a post belongs in two of them, so it goes in one and a copy goes in the other, and the whole thing starts to rot.

The rule now is one question per folder: **where does this file go next month?** Five questions, five folders, no nesting. If a folder needs a subfolder, the file is really two notes with a link between them.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/vault-five-folders.png' | relative_url }}" alt="On the left, a struck-through tree of fourteen old folders; on the right, five folder cards showing what goes in each and what never does" width="1600" height="980" loading="lazy" decoding="async">
  <figcaption><strong>Fourteen folders, five folders.</strong> The left column is the tree I maintained for two years and could not answer a single question with. The right column is the one I open every day, with the rule that keeps each folder honest printed on it.</figcaption>
</figure>

| Folder | Holds | Never holds |
| --- | --- | --- |
| `00-inbox` | anything that arrived today | anything older than a week |
| `10-notes` | one idea per note, permanent | drafts, clippings, research piles |
| `20-projects` | one note per thing that ships | the actual output |
| `30-publish` | files that are going out | notes that are still thinking |
| `90-archive` | closed projects, moved in one step | an inbox you forgot about |

The counts matter less than the trend: `00-inbox` sits at 12 today, and if it passes 40 I stop writing and sort. `90-archive` grows by about 30 notes a month and gets compressed into a single index note every January.

`10-notes` is the vault. Everything else is a staging area.

## The note template fits on one screen

Six front matter fields, and nothing else:

```yaml
---
title: Where a note stops being a draft
created: 2026-12-16
type: note
status: growing
source: "[[2026-12-16 daily]]"
links: "[[writing pipeline]]"
---
```

`type` is one of four values: `note`, `project`, `output`, `reference`. Four is enough. `status` is `seed`, `growing` or `done`, and it drives a single saved search that I check on Sundays. Everything else is prose.

Two rules about the body:

- **One idea per note.** My median note is 210 words. Long notes are a sign that I am writing a document, and documents belong in `30-publish`.
- **Every note ends with a next step.** A line that starts with `Next:` and says what would make this note finished. Half of them say "nothing, this is done", which is also useful information.

The template is a core plugin. So are daily notes, search, backlinks, outline, workspaces and file recovery. That is seven of the nine.

## Nine plugins, and the job each one does

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/plugin-budget.png' | relative_url }}" alt="A line chart falling from 41 to 9 enabled plugins over eighteen months, a list of the nine that survived, and the thirty-two that were removed" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Eighteen months of deleting plugins.</strong> The curve is the number of enabled plugins in my vault, by month. The list on the right is the entire current set, with the one job each one still does; the chips at the bottom are what left.</figcaption>
</figure>

The two community plugins that survived are:

**Dataview** runs the index tables. One query for prompts, one for projects, one for posts in flight. It is the only plugin whose output I would miss if it vanished, and even then the files would still be there.

**Obsidian Git** commits the vault hourly. It is not a feature, it is insurance, and I would use a scheduled `git` call in a shell if the plugin stopped being maintained.

Everything else left. Not because those plugins were bad. Excalidraw is excellent, and so is QuickAdd. They left because each one was a decision I had to keep making: which tool draws this, which capture flow this goes through, which template engine owns the front matter. A solo creator with 1,842 notes does not need options. It needs one path through the work.

The audit is mechanical: once a quarter, sort plugins by last used, and anything untouched for 30 days goes into a drawer. The drawer is a folder of disabled plugins that I re-check twice a year. Nine of the thirty-two came back out, which is how I know the cut was not nostalgia. The rest are still in there, costing nothing.

## Three settings worth more than a plugin

Before any plugin earns a place, these three core settings do more for the vault:

- **Files and links: default location for new notes is `00-inbox`.** Every capture starts in the same place, whether it came from the phone, a hotkey or a link click. Without this, new notes appear wherever the last one was, which is how a vault grows a second inbox.
- **Editor: readable line length on, and it is the only typography setting I change.** One column of text on a wide screen is the difference between writing and scanning.
- **Backlinks in document on.** A note that shows its incoming links at the bottom tells you whether it is connected before you close it. Half of my links are made because the note was visibly orphaned.

That is it. No theme, no icon pack, no status bar plugin. The vault looks plain, and plain is what makes 1,842 notes feel like a folder rather than an application.

## The daily loop

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/daily-loop.png' | relative_url }}" alt="Four stage cards showing capture, triage, keep and ship, with the bullets each stage handles, the wrong move for each, and the time it costs per note" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Four moves, one schedule.</strong> Capture is instant and undecided; everything after it happens at a fixed time. The bottom of each card is the mistake I made for a year, and the cost is what each stage actually takes when it is working.</figcaption>
</figure>

The loop is deliberately boring:

1. **Capture.** Phone, desktop or a voice memo, straight into `00-inbox`. No tag, no title, no folder. A capture that requires a decision is a capture that does not happen.
2. **Triage, with coffee.** The daily note is the sorting tray. Everything in the inbox gets deleted or kept, and kept notes get exactly one link to a project or an existing note. Five minutes, or the inbox wins.
3. **Keep.** One note per idea in `10-notes`, with the six fields and a title that states the claim.
4. **Ship.** Sunday evening, `30-publish` gets the things that are going out. The project note holds the state; the post file is separate.

The part that took me longest to accept: **the daily note is not storage**. It is a tray. I used to write three hundred words a day into it and never read them again, which is a diary with extra steps. Now it holds the triage list and a link to whatever I am working on.

Twelve notes get deleted from the inbox in a normal week. That is the system working, not failing.

## What minimalism actually cost me

Two things, and both were worth it.

**The vault has no dashboard.** I removed the home page with its embedded queries and its collage of links. What replaced it: the search bar, the three saved searches, and the file list. It is uglier and it is faster and I stopped opening the app to look at the dashboard instead of working.

**Some things are now manual.** A post's status gets updated when I remember. The run counts in my prompt library come from a small script I own, not from a plugin I would have to trust with the same job. I traded automation for a vault where a plugin update cannot break anything I rely on, and I would make that trade again tomorrow.

One thing I would not give up: file recovery. It is a core plugin, it is on by default, and it has saved two notes that were deleted by a sync conflict. Turn it on before you delete any other plugin.

## Start from zero in an afternoon

If you are rebuilding, this is the order that worked:

1. Create the five folders. Move nothing yet.
2. Turn off every community plugin except Dataview. Live with it for a week.
3. Write the note template and use it for ten notes.
4. Delete the folders that no longer have a job, after moving their contents to `10-notes` or `90-archive`.
5. Only then add a plugin back, one at a time, with a reason written in the README.

The test at the end is simple: can you explain every folder, every field and every plugin in one sentence each? If not, the vault is describing a system you are not using.

Mine now: five folders, nine plugins, one template, 1,842 notes, and no update in the last nine months that cost me an evening. That is the whole pitch.

<p class="callout"><strong>If you would rather open a working vault than rebuild the folders by hand:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault ($9)</a> ships an Obsidian vault template with seven numbered folders, five templates, a daily note setup and the core plugins already configured. It also includes the two Python scripts that keep one model library shared between ComfyUI and InvokeAI. The <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle ($18)</a> adds the sticker pipeline kit ($12) for $3 less than the two kits separately.</p>
