---
layout: post
title: "Turning Rough Notes into Publish-Ready Blog Posts: My Markdown Workflow"
description: "A 2 a.m. note becomes a 1,550-word post through five passes that are not allowed to overlap. The passes, the front matter script, the figure pipeline and the ten checks that run before the publish command."
date: 2026-12-26 09:00:00 +0900
categories: ["Workflows"]
permalink: /rough-notes-to-blog-posts-markdown-workflow/
image: /assets/img/og-rough-notes-to-posts.png
hero_image: /assets/img/posts/hero-notes-to-posts.png
hero_caption: "The note on the left was 2,340 words. The post on the right is 1,550."
hero_alt: "A rough Markdown note with struck-through lines beside a finished blog post layout"
tags: ["writing", "markdown", "jekyll", "workflow", "editing"]
---
The note this article came from was written at 02:41 on a Thursday, in a file called `obsidian backup idea`, and it is 2,340 words long. About 900 of those words are a version of me arguing with myself about whether the idea was worth writing up. The finished post is 1,550 words and does not contain the argument, because the argument was never the point.

Almost everything I publish goes through the same five passes, in the same order, in a plain Markdown file. Not because the order is optimal, but because doing them at once is how a draft sits at 80% for three weeks.

## The note is not a draft

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/rough-vs-final.png' | relative_url }}" alt="Four pairs of lines: rough note text struck through on the left, the published sentence on the right, each labelled with the edit that produced it" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>Four lines from the same note.</strong> Nothing on the right was added that was not already in the left column. The label in the margin is the only rule being applied: delete the doubt, name the mechanism, turn it into a number, state the consequence.</figcaption>
</figure>

The first thing I had to learn was to stop treating the note as a bad draft. A note is written for one reader who already has all the context: me, six hours earlier. A post is written for someone who has none of it, is reading on a phone, and has decided in the first hundred words whether to stay.

That is why the note has fragments like "rclone free tier 15gb? check" and "test restore!" with an exclamation mark, and why none of that survives. It is also why I never write the post directly. Writing directly produces the polished version of my own context, which is the most boring kind of article: correct, complete, and addressed to nobody.

So the note stays as it was written. It gets a date, it gets a file in `00-inbox`, and the next morning it gets read once, cold, with a single question: is there a claim in here that survives without me in the room?

## Five passes, and what each one is allowed to touch

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/draft-passes.png' | relative_url }}" alt="Five cards for cut, order, specify, voice and aloud, each with the word count after that pass, its single job, two rules it follows and its time cost" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Five passes, one job each.</strong> The word counts are this article's own drafts, kept in the file as a comment because the numbers are the only part of the process I cannot argue with. The times are what each pass takes when I do not stop to research something mid-pass.</figcaption>
</figure>

**Pass 1, cut (20 minutes).** Delete the doubts, the throat-clearing and the paragraphs that explain why the topic is interesting. No rewriting, no reordering, no research. The only decision is whether a paragraph earns its place. This pass took the draft from 2,340 to 1,910 words, and it is the pass that decides whether the piece is worth continuing.

**Pass 2, order (25 minutes).** Move sections, do not edit them. One claim per section, and the strongest claim goes first if it can carry the reader without setup. If a section needs two headings, it is two sections or it is one section that is not finished.

**Pass 3, specify (40 minutes).** Every vague claim gets a number or a name or a story. "A lot faster" becomes "0.4 seconds". "It failed sometimes" becomes the two-image failure in the restore drill. This is the pass that requires going back to the terminal output, which is why it is the longest.

**Pass 4, voice (25 minutes).** Now the sentences. Cut the passive, delete the summary sentence at the end of every section, and kill anything that sounds like a brochure. The rule I use: if I would not say the sentence out loud to someone who asked me a question, it gets rewritten.

**Pass 5, aloud (20 minutes).** Read it standing up, from the top, out loud. Every stumble is one fix. This catches rhythm problems that survive four silent passes, and it catches the repetition you cannot see because both copies are four paragraphs apart.

The passes are separate because they fight each other. Trying to fix a sentence while you are deciding whether to delete the section is how you end up with 3,000 words and no argument. One job per pass, in a fixed order, and the draft moves every time.

## The file, and the part that is generated

Everything lives in a single Markdown file with front matter:

```yaml
---
layout: post
title: "Automated Daily Backup & Sync for Obsidian Without Paying Monthly Fees"
description: "Hourly git commits, a nightly verified mirror to an external SSD and a weekly encrypted push."
date: 2026-12-25 09:00:00 +0900
categories: ["Workflows"]
permalink: /automated-daily-backup-obsidian-free/
image: /assets/img/og-obsidian-backup-free.png
hero_image: /assets/img/posts/hero-backup.png
hero_caption: "One vault, three destinations, no subscription in the loop."
hero_alt: "A vault folder branching into a git repository, an external SSD and a cloud bucket"
tags: ["obsidian", "backup", "git"]
---
```

Eleven lines that I used to type by hand and typo once a post. Now a small script writes the skeleton and I fill in the three fields that need a human: title, description, caption.

```python
#!/usr/bin/env python3
import datetime, pathlib, re, sys

slug = sys.argv[1]
title = sys.argv[2]
today = datetime.datetime.now()
path = pathlib.Path(f"_posts/{today:%Y-%m-%d}-{slug}.md")

fm = f"""---
layout: post
title: "{title}"
description: ""
date: {today:%Y-%m-%d %H:%M:%S} +0900
categories: [""]
permalink: /{slug}/
image: /assets/img/og-{slug}.png
hero_image: /assets/img/posts/hero-{slug}.png
hero_caption: ""
hero_alt: ""
tags: []
---
"""
path.write_text(fm)
print(path)
```

Two details in that script are not decoration. The `date` field is written with the timezone offset, because a post without one moves by nine hours depending on where the build runs. And the permalink is derived from the slug once, at creation, because changing it later breaks every internal link, which is a mistake I have made and will make again.

## Figures are made before the last pass

The images are not decoration either, and they are not something I add at the end. A figure that cannot be made is usually a section that is not clear yet.

The pipeline is: a hero at 1600 by 700, then two or three diagrams at 1600 by 950 or so, drawn in Python with Pillow at twice the final size and downsampled. Drawing them as code means a number change in the post is a one-line change in the figure, and the figure is regenerated rather than redrawn.

The rule I follow: **every figure has to teach something the paragraph does not.** A screenshot of the app is not a figure, it is a pause. The table of what survives an export is a figure; the picture of the app I exported from is not.

Captions do the work people skip. Mine always open with a bold sentence that states what you are looking at, and then say the one thing that is not visible in the image. If a caption can be replaced by "see above", the figure is not earning its space.

One practical note from this site's build: keep captions plain. Two characters I had pasted from a spreadsheet, an en dash and a multiplication sign, broke the build twice in ways the error message did not explain. Captions are now written in plain ASCII, and the numbers use "x" and hyphens.

## The gate before the publish command

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/publish-gate.png' | relative_url }}" alt="Ten checked items in two columns, each with the reason it exists, followed by the two checks that catch the most mistakes" width="1600" height="950" loading="lazy" decoding="async">
  <figcaption><strong>Ten checks, twelve minutes.</strong> The writing takes two hours; this list is what stops a post that is 95% right from going out. The bottom line is the honest part: two of the ten catch almost everything, and they are both about being specific.</figcaption>
</figure>

The list is boring and it is the reason nothing embarrassing stays up:

1. The title makes a claim, not a topic.
2. The description is under 160 characters, because it is the search result.
3. Every number has a run behind it.
4. The first hundred words contain the result.
5. One idea per section.
6. Images have alt text, and captions say something the picture does not.
7. Every internal link resolves; run the build and click the two the post adds.
8. Front matter has all eleven fields and the permalink is spelled the way it will live.
9. Tags are reused, not invented.
10. Read aloud, start to finish.

Item 3 is the one that changes drafts. If I cannot point at the terminal output or the screenshot where a number came from, the number becomes an admission: "I did not measure this". That is a worse sentence and a better post.

Item 9 sounds trivial until you have 40 tags for 41 posts. Now the tag list is fixed at about twenty, and a new tag needs a reason.

## The day after

Publishing is a commit and a push; the site builds itself and the post is live in about a minute. The work that matters happens the next morning, when I read the post on a phone, in a feed reader, with fresh eyes.

There is always something. A sentence that made sense at 1 a.m. and does not at 9. A figure whose caption is off by one. A claim I would now put differently. Those get fixed quietly, in place, in a second commit, and the post's date does not change because nothing about the argument changed.

What I do not do is keep a "published" copy and a "draft" copy. There is one file, it is in the repository, and its history is the record of every correction. That is the same reason the notes live in Markdown in the first place.

## The whole thing in a paragraph

Write the note badly at 2 a.m. Read it cold the next morning and decide whether the claim survives. Cut a third of it without rewriting a sentence. Put the sections in order. Replace every vague thing with a number, a name or a failure. Fix the sentences only after the structure is safe. Read it out loud. Make the figures and write captions that say something the picture cannot. Run the ten checks, publish, and read it on a phone the next day.

Five passes, 2 hours 10 minutes, 2,340 words down to 1,550. The process is not fast. It is repeatable, and repeatable is what a one-person studio actually needs.
