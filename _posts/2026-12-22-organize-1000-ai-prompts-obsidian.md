---
layout: post
title: "How I Organize 1,000+ AI Prompts and Workflows Inside Obsidian"
description: "A prompt library is only useful if it can answer four questions about every note. Here is the three-tier structure, the eight front matter fields and the index table that keep 1,042 prompts searchable in a plain folder of Markdown."
date: 2026-12-22 09:00:00 +0900
categories: ["Workflows"]
permalink: /organize-1000-ai-prompts-obsidian/
image: /assets/img/og-organize-ai-prompts-obsidian.png
hero_image: /assets/img/posts/hero-prompts-obsidian.png
hero_caption: "A prompt note on the left, the six notes I actually reached for this week on the right."
hero_alt: "A Markdown prompt note with front matter beside a grid of prompt cards from a search result"
tags: ["obsidian", "prompts", "knowledge-management", "markdown", "workflow"]
---
On 2026-12-16 I typed `#prompt` into Obsidian's search bar and got 1,042 notes back. Twelve of them were written in the first week, back when the folder was small enough that I remembered everything in it. The other thousand arrived one good result at a time, saved in a hurry, with no record of what they produced.

That number usually means a useless library: too many to read, too few to trust, no way to tell the two apart. Mine was like that for a year. What fixed it was not a better app or a clever plugin. It was deciding what a prompt note has to answer before it is allowed to exist.

## A prompt library has four questions to answer

Every time I open the library, I am asking one of these:

1. Have I tried this before?
2. Did it work, and at what settings?
3. What did it produce, so I can compare?
4. What do I change next time it fails?

If a note cannot answer those, it is not a prompt. It is a quote I copied from the internet, and the internet still has it.

Look at how prompts usually get saved: a text file, a chat history, a screenshot in a folder called `inspo`. None of those can answer question 2 or 4, because the answer is not in the prompt. It is in the run.

So the structure has to hold the run as well as the words. That is the design constraint, and everything below follows from it.

## Three tiers, three folders

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/prompt-tiers.png' | relative_url }}" alt="Three columns describing snippet, prompt and workflow tiers with their note templates, counts, and reuse patterns" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Three tiers, three kinds of reuse.</strong> A snippet is pasted, a prompt is run, a workflow is executed. They live in separate folders because a note that could be two of those things is a note that gets used as neither. The counts are what my vault held on 2026-12-16.</figcaption>
</figure>

**Snippets (240 notes)** are one screen of code or a setting I paste into something else: a background-removal function, an `ffmpeg` line, a shell one-liner that renames a batch. They have no front matter, no rating, no history. If I need to know whether one works, I run it. A snippet that needs a rating is not a snippet.

**Prompts (700 notes)** are the interesting tier. A prompt note holds the text, the reference image it needs, the settings it was actually good at, and what happened when it failed. One prompt, one file. This is where the eight fields below live.

**Workflows (102 notes)** are an ordered chain: several prompts, a runner script, an entry point, an output path and a way to fail loudly. The 24-sticker pipeline is a workflow note that points at five scripts and two prompt notes. It gets opened about once a quarter, and it has to survive a model update without being rewritten.

The rule that keeps the boundary honest: **nothing graduates a tier until you have pasted it a second time.** I have a folder of 40 snippets I keep meaning to promote. Most of them will never be pasted again, and that is the point of leaving them alone.

## The eight fields that make a prompt findable

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/prompt-note-anatomy.png' | relative_url }}" alt="An annotated prompt note showing YAML front matter fields id, task, model, rating, runs, last_run and ref, a fenced prompt block, and three fixed sections" width="1600" height="980" loading="lazy" decoding="async">
  <figcaption><strong>The whole template.</strong> Eight lines of front matter for finding it, one fenced block for running it, and three sections for the next time it goes wrong. The numbering follows the annotations on the right.</figcaption>
</figure>

Here is a real note, minus the parts specific to one character:

```yaml
---
id: prompt--sticker-set-lock
task: character-lock
model: sdxl, flux-dev
rating: 5
runs: 38
last_run: 2026-12-14
ref: "[[ref--banana-line.png]]"
---
```

Why each one earns its line:

- **`id` is the filename.** Not a copy of it, the same string. Obsidian resolves `[[prompt--sticker-set-lock]]` by filename, so a link never rots as long as the file exists. The `id` line exists so that a Dataview table can print it, and so that a script reading the folder can match the two without parsing filenames.
- **`task` is the search key, not a category.** Mine are all hyphenated two-word verbs: `character-lock`, `cut-out`, `publish`, `image-brief`, `research`. Ten of them cover a thousand notes. A tag system would have produced sixty by now, and I would be maintaining it instead of using it.
- **`model` is what I actually ran it on.** Not what should work. When a prompt only holds up on SDXL and falls apart on Flux, that line says so, and that sentence has saved me from three useless afternoons.
- **`rating` is written after a run, never before.** 5 means I would ship the output unedited. 3 means it needs a second pass. 2 or below means the note should explain why it is still here.
- **`runs` and `last_run` are written by the script that runs it.** This is the only part of the system that needs code, and it is twelve lines: read the note, increment the number, write the date. I tried maintaining these by hand for two months. Hand-maintained metadata drifts, and drifted metadata is worse than absent metadata, because you trust it.
- **`ref` is a wikilink to the image the prompt needs.** A prompt that depends on a reference image but does not say which one is a prompt that fails six weeks later for no visible reason.

The body is fixed too: the prompt in a single fenced block with no comments inside it, then `## Why it works`, `## Failures`, `## Variants`. Comments inside the block mean a copy-paste carries them to the tool, and half of my tools handle that badly. The three sections are the only place prose is allowed.

`## Failures` is the section that earns the template. Mine for the character-lock prompt says Flux drops the reference below weight 0.45, that 0.6 costs detail, and that 0.5 is the floor I settled on after four runs. That came from a week of failures, and it is the one thing in the note I could not get back from the internet.

## One index note instead of a thousand bookmarks

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/prompt-registry-table.png' | relative_url }}" alt="A Dataview query block above a table of prompt notes with task, model, runs and rating columns, beside a panel of saved searches and a count of notes by task" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>The index is a query, not a document.</strong> Dataview reads the front matter and rebuilds this table on open, so it cannot fall out of date with the notes. The four saved searches on the right are the only ones I use; anything more is a search engine I have to maintain.</figcaption>
</figure>

There is one file called `prompts.index.md`. It contains no prompts, only a query:

````
```dataview
TABLE task AS Task, model AS Model, runs AS Runs, rating AS Rating
FROM #prompt
WHERE runs > 10
SORT rating DESC, runs DESC
```
````

The `runs > 10` filter is deliberate: it hides the notes I tried once, which is most of them, and leaves about 130 I have leaned on. Sorted by rating and then by use, the table approximates "what should I reach for first".

Four saved searches cover the rest of my week:

- `task: character-lock` for anything involving keeping a character consistent
- `rating: 5 model: flux` when I am about to spend an hour on Flux
- `runs > 20` to see what the library is actually for
- plain text search for `de-halo` when I forget which note has the alpha trick

This is not a plugin-heavy setup. Dataview is one of two community plugins I run, and the other is a git backup. If Dataview disappeared tomorrow, `grep -r "task: character-lock"` over the folder returns the same answer in a tenth of a second, which is a good property for a library to have.

## The naming rule, and the folder mistake

One filename pattern: `type--what-it-does`, with prompts as `prompt--`, snippets as `snippet--`, workflows as `workflow--`.

The double hyphen is not decoration. It sorts each type together, survives every clipboard and URL, and never appears inside an English word. `prompt-sticker-lock` and `prompt--sticker-lock` differ by one character, and one of them is a sorting rule.

The folder structure is what I got wrong first: `prompts/character/`, `prompts/background/`, `prompts/publishing/`, `prompts/old/2025/`. Within a month I had notes in two places and a canonical-version problem. Now the folder is flat, 1,042 files in one directory, and the front matter does the sorting. A flat folder with good metadata beats a deep tree with none, because you can search one and you cannot search a tree you have forgotten the shape of.

## The delete rule is the feature

The library only works because it is allowed to shrink.

Anything rated 2 or below with zero runs after sixty days gets deleted. Anything rated 3 that has not been opened in a year gets deleted. In eighteen months that removed about 300 notes, and I have regretted exactly one, which was a snippet I rewrote in four minutes.

A library with no delete rule becomes a museum of things that almost worked. The number goes up, the usefulness goes down, and you go back to copying prompts from a chat window. Deleting is how 1,042 stays small enough to be true.

## Where the outputs live

The vault holds the prompt, not the gallery. Images go to `~/work/output/` on the same disk, and each prompt note links to one contact sheet rather than 24 files: `~/work/output/banana/2026-12-14/sheet.png`.

The sheet is what I actually compare against, and keeping images out of the vault is what keeps it at 214 MB. That means the git backup stays under a minute and search stays instant. Embedding screenshots directly into notes is how a vault grows from 40 MB to 900 MB in a year, and I only made that mistake once.

## What I would not do again

- **Tag prompts by model.** It looked tidy. It was a second classification that disagreed with `model` in the front matter within a month.
- **Save the raw output of every run.** 24 images times 40 runs is 960 files I opened twice. Keep the sheet, keep the seed, delete the rest.
- **Write a "master prompt library" note.** It was a table of contents I had to update by hand. The query does the same job and cannot be wrong.
- **Trust a rating written from memory.** A week later, everything is a 4.

## Start with twenty

If you are starting today: one folder, twenty prompt notes with the eight fields, and run the query. Twenty is enough to tell you whether the fields fit how you work. Add the runner when hand-counting gets annoying, which for me was note sixty.

The thousandth note is not the goal. The goal is that when a character comes out wrong at 1 a.m., you can type four characters, find the note where you already solved it, and know which settings failed. A thousand prompts in a folder can do that. A thousand prompts in a chat history cannot.

<p class="callout"><strong>The vault in this article, ready to open:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault ($9)</a> is an Obsidian vault template with the eight prompt fields, the index note, the project board, the delete rule and four worked prompt notes, plus the scripts that share one model library between ComfyUI and InvokeAI. If you also build sticker sets, the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline ($12)</a> carries the build, validation and packaging scripts. Both kits are in the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle at $18</a>, $3 less than buying them separately.</p>
