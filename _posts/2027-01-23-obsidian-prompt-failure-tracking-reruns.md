---
layout: post
title: "Obsidian Prompt & Failure Tracking Workflow to Cut Local AI Re-runs"
description: "Six fields per failure note, prompt versions never overwritten and a stop rule that ends seed-rolling: two three-week logs cut re-runs from 32.0 to 17.1 per 100 runs."
date: 2027-01-23 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /obsidian-prompt-failure-tracking-reruns/
image: /assets/img/og-obsidian-prompt-failure-tracking-reruns.png
hero_image: /assets/img/posts/hero-obsidian-prompt-failure-tracking-reruns.png
hero_alt: "Three cards: before, 412 re-runs and 32.0 per 100 generations; after, 189 re-runs and 17.1 per 100; saved, 11.2 operator hours in three weeks"
hero_caption: "The log does not make the model better. It stops you paying for the same failed idea twice."
tags: ["obsidian", "prompts", "local-ai", "rerun", "failure-log", "versioning", "workflow"]
---
The most expensive thing in local AI is not the card. It is the fifth re-roll of the same prompt. You change one word, queue four more candidates, decide they still are not right, change the word back, and forty minutes later you are holding the same failed idea you started with, because the note about why it failed was in your head and your head had moved on.

I logged that loop for six weeks on a 16 GB card: three weeks without a failure log, then three weeks with one. The second period had 1,104 generations against the first period's 1,286 and 189 re-runs against 412. Re-runs per 100 generations fell from 32.0 to 17.1, and 11.2 hours of operator time came back over three weeks. Nothing about the card, the checkpoint or the skill changed; what changed was that a failed idea was written down where the next version could find it.

## Quick verdict

| | Before: 7-27 Nov 2026 | After: 28 Nov-18 Dec 2026 | Change |
| --- | --- | --- | --- |
| Generations | 1,286 | 1,104 | 14.2% fewer |
| Re-runs | 412 | 189 | 54.1% fewer |
| Re-runs per 100 generations | 32.0 | 17.1 | 46.6% lower rate |
| Re-runs per 24-pose set | 137 | 63 | 54.1% fewer |
| Operator time | 20.6 h | 9.5 h | 11.2 h saved |
| GPU time on re-runs | 9.6 h | 4.4 h | 5.2 h saved |
| Electricity on re-runs | $0.46 | $0.21 | $0.25 saved |
| The honest "bad roll" share | 10% of re-runs | 25% of re-runs | a healthier log |

The last row is the one I did not expect. Once the log was good, the unexplained failures stopped hiding inside named categories and became the largest single share of a much smaller pie.

## What counts as a re-run

One re-run is one generation batch queued after I rejected every candidate of the previous batch for the same pose. Re-seeding a rejected pose counts. Editing a prompt and queueing four more also counts. A candidate that passes my review and moves to cutting and validation is a keeper, and a generation batch for a new pose is not a re-run.

Both periods contain the same work: three 24-pose sticker sets, a batch of thumbnails, and local LLM prompt sessions for captions and image briefs. Generations are counted from the ComfyUI history and the LLM runner's log; the failures were read back from the notes. The two periods are three weeks each, 7 to 27 November and 28 November to 18 December 2026.

## Why the fix you remember does not survive

Three habits keep a failure lost, and none of them is laziness.

**The prompt is edited in place.** You overwrite the text that failed, and from that moment every older note about that prompt describes text that no longer exists. A retake log written without a prompt version identifier becomes ambiguous the moment anyone edits the prompt.

**The log records the fix, not the failure.** "Lowered reference weight" is a record of what you did, not of what went wrong. When three different fixes appear for one failure, the failure side is the only thing that shows they were the same defect.

**The attempt number is not written down.** A pose that failed once is the normal cost of generation. A pose on its fifth attempt is a structural problem, and without an attempt counter it looks exactly like five unrelated bad days.

Published workflow guides say the same thing from three directions: a studio retake log built on six fields with a fixed failure category list, a prompt-versioning guide that stores each version with its whole input set and a one-line changelog, and an experiment-log format that keeps model, prompt, seed and cost together so a run can be rebuilt. The Obsidian version below is the smallest one that survives contact with a solo desk.

## The failure note: six fields and a fix

One failure is one Markdown note in the vault's `Runs` folder:

```
---
prompt: "[[prompt--sticker-lock]]"
version: v3
category: drift
attempt: 2
seed: 41822
outcome: reject
date: 2026-12-18
---
Left ear loses the notch and the scarf goes grey in the second batch of four.

Fix: reference weight 0.45 -> 0.55, fork v4; do not re-roll this seed.
```

Six fields do the work. `prompt` is a wikilink to the note that holds the prompt, so the link survives a rename. `version` is the version that actually produced the output, captured at generation time, not reconstructed afterwards. `category` is one value from a fixed list. `attempt` is which try at this pose this was. `seed` is the seed that was used. `outcome` and `date` make the weekly query cheap. The body is the failure as it appears in the output, and the `Fix:` line is kept separate on purpose.

The category list is short and closed, because free text will not group:

| Category | What it means when I open the image or the answer |
| --- | --- |
| drift | character leaves the reference: colour, ear shape, proportions, outfit |
| hand | wrong finger count, wrong grip, prop hidden or fused |
| halo | white fringe or dark edge left by the cut-out |
| text | a caption, label or banner is garbled or illegible |
| oom | the run died or behaved badly on memory, model or size |
| seed | none of the above; it was a bad roll |

"Seed" is not a failure to categorise. It is the honest bucket for "the prompt worked and this roll did not", and keeping it separate is what stops me from editing a good prompt to fix a bad roll.

## Version the prompt, not just the sentence

A version is not the prompt text alone. For an image prompt it is the whole input set: positive and negative prompt, checkpoint and version, reference image and its weight, resolution, steps, guidance, sampler, and any LoRA with its weight. For an LLM prompt it is the system prompt, the template, the model file, temperature and context.

When a block changes, the old version stays and a new note is forked beside it:

```
prompt--sticker-lock@v3.md
prompt--sticker-lock@v4.md
```

`v4` carries a `supersedes: v3` line and a one-line changelog at the top: "v4: reference weight 0.45 -> 0.55; ear notch back in batch 2." The rule for editing is one block per version. Subject, style, scene and settings are four different things, and a version that changed two of them cannot tell you which one worked.

Each version is then judged on the same three test poses, four candidates each, old and new side by side. A verdict is written per version, not per image: kept, rejected, or kept only on two of three. That fixed test set turns "this looks better" into a comparison, and it is also the only way to notice that an engine update changed how an old prompt behaves.

## The stop rule and the two-minute pre-flight

The stop rule is one sentence: **two rejects in the same category on the same prompt version means the prompt is wrong, not the roll.** Stop re-rolling seeds, fork the next version, change one block, and write down what you changed.

Before any re-run, the pre-flight is four questions:

1. Has this prompt got a `## Failures` entry for the thing I am about to change?
2. Which version is on disk, and is it the one that produced the keeper last time?
3. Am I changing one block only?
4. Is this attempt two or higher for this pose? If yes, do not re-roll; fork a version.

The pre-flight takes two minutes and it is the part that gets skipped at 1 a.m. The attempt counter is what makes skipping visible: when the weekly review shows a pose at attempt five, the question is not what the seed was, it is why nobody stopped.

## The weekly review is one query

Once the notes are in one folder with front matter, the review is a query instead of a meeting:

```dataview
TABLE length(rows) AS "Re-runs"
FROM "Runs"
WHERE outcome = "reject" AND date >= date(today) - dur(7 days)
GROUP BY category + " / " + prompt + " " + version
SORT length(rows) DESC
```

Read concentration before volume. If 20 percent of re-runs come from three notes, fix those three notes; if the same rate is spread evenly over forty prompts, the problem is how prompts are written, and that is a different week's work. Then cross the category with the version. A version that fails across many categories is badly structured and needs a rewrite; a version that fails in one category has a weak block and can be fixed in ten minutes.

The health check is the `seed` row. At the start it was 10 percent of re-runs because bad rolls were being labelled as prompt problems. At the end it was 25 percent of a smaller number, which is what a log should look like when it is telling the truth.

## What changed in three weeks

| Category | Before (of 1,286) | Before, per 100 | After (of 1,104) | After, per 100 | Count change |
| --- | --- | --- | --- | --- | --- |
| drift | 128 | 10.0 | 38 | 3.4 | -70.3% |
| hand | 91 | 7.1 | 30 | 2.7 | -67.0% |
| halo | 70 | 5.4 | 26 | 2.4 | -62.9% |
| text | 49 | 3.8 | 27 | 2.4 | -44.9% |
| oom | 33 | 2.6 | 21 | 1.9 | -36.4% |
| seed | 41 | 3.2 | 47 | 4.3 | +14.6% |
| Total | 412 | 32.0 | 189 | 17.1 | -54.1% |

The named, fixable failures fell from 371 to 142, a 61.7% drop. The `seed` bucket grew in absolute count and nearly doubled in rate, which is the log getting more honest, not the model getting worse. And the rate per 100 generations, the number that does not depend on how busy the three weeks were, fell 46.6%.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/obsidian-prompt-failure-tracking-reruns-1.png' | relative_url }}" alt="Grouped horizontal bar chart of re-runs per 100 generations by failure category before and after the log: drift 10.0 to 3.4, hand 7.1 to 2.7, halo 5.4 to 2.4, text 3.8 to 2.4, oom 2.6 to 1.9 and seed 3.2 to 4.3, with stat cards showing re-runs per 100 falling from 32.0 to 17.1, operator time from 20.6 h to 9.5 h, and GPU time from 9.6 h to 4.4 h" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Where the re-runs went.</strong> Re-runs per 100 generations by failure category, three weeks before the log against three weeks with it. The fixable categories collapse; the honest "bad roll" bucket becomes the largest share of a smaller pie.</figcaption>
</figure>

The time is the part that matters. One re-run is a four-candidate batch at 1024 pixels, 21 seconds an image on the RTX 4060 Ti 16 GB, 84 seconds of GPU, plus 3.0 minutes of my attention measured by the timer in the log. Cutting 223 re-runs over three weeks saved 5.2 GPU-hours and 11.2 operator hours, about 32 minutes a day.

The electricity saved by 5.2 GPU-hours at 265 W and 18.2 cents a kWh is 1.38 kWh, or 25 cents. Anyone selling this workflow on the power bill is selling it wrong. The bill is the evening, and the evening came back.

## The tiny script that makes it stick

The only code in the system is the note writer. Run it at the moment of rejection, from the vault root, and the six fields are never typed by hand:

```python
#!/usr/bin/env python3
import argparse, datetime, pathlib

p = argparse.ArgumentParser(description="Write one failure note into the Obsidian Runs folder.")
p.add_argument("prompt", help="e.g. prompt--sticker-lock")
p.add_argument("version", help="the prompt version that failed, e.g. v3")
p.add_argument("category", choices=["drift", "hand", "halo", "text", "oom", "seed"])
p.add_argument("--attempt", type=int, default=1)
p.add_argument("--seed", default="")
p.add_argument("--note", default="")
p.add_argument("--fix", default="")
a = p.parse_args()

stem = a.prompt.replace("prompt--", "")
day = datetime.date.today().isoformat()
out = pathlib.Path("Runs"); out.mkdir(exist_ok=True)
path = out / f"{day}--{stem}-{a.version}--{a.category}-a{a.attempt}.md"
path.write_text(f"""---
prompt: "[[prompt--{stem}]]"
version: {a.version}
category: {a.category}
attempt: {a.attempt}
seed: {a.seed}
outcome: reject
date: {day}
---
{a.note}

Fix: {a.fix}
""", encoding="utf-8")
print("wrote", path)
```

One call per rejection:

```bash
python3 log_rerun.py prompt--sticker-lock v3 drift --attempt 2 --seed 41822 \
  --note "Left ear loses the notch; scarf goes grey in batch 2." \
  --fix "ref weight 0.45 -> 0.55, fork v4; do not re-roll this seed."
```

It writes a file named like `Runs/2026-12-18--sticker-lock-v3--drift-a2.md`. The script is 30 lines with no dependencies, and it lives in the vault, so the vault stays portable Markdown with a little standard-library Python beside it. Commit after every session; `git diff` then shows what the log learned this week.

## Where it lives in the vault

The vault that already holds the prompts needs two additions: a `Runs` folder for the failure notes and a `templates/tpl--rerun.md` note that the script is a copy of. The existing prompt note keeps its own fields and gains a `## Failures` section that lists the versions and one-line lessons; the failure notes point back at it with a wikilink.

This sits on top of the structure this site already uses: the prompt library with its eight fields, the shared model library and prompt vault, and the minimalist vault with its small plugin list. If the question is how to make an Obsidian vault answer questions about a project in an afternoon, that is a different article; this one is the layer that turns past failures into a stop sign.

## What this does not fix

It does not make a 14B model draw hands, and it does not make a 27B fit a 16 GB card. Capability limits stay until the model, the reference or the workload changes, and the log only stops you from re-testing them.

It also does not replace a fixed test set. One batch of four is a noisy sample, and a rule that treats every reject as a pattern will overfit a single seed. That is why the stop rule is two rejects in the same category, not one.

And it only works if the note is written when the failure happens. A log reconstructed at the end of the day is a memory test, and memory is the thing that lost the failure in the first place.

## Actionable Next Steps

1. Make the `Runs` folder and paste the template note, then write one failure by hand so you know the fields fit your work.
2. Add the fixed category list and refuse to add a seventh word; "seed" is the bucket for everything unexplained.
3. Fork prompt versions instead of overwriting: one block per version, old version kept, one-line changelog at the top.
4. Adopt the stop rule today: two rejects in the same category on the same version means edit the prompt, not the seed.
5. Run the weekly query and fix the top three rows only. Cross category with version before you rewrite anything.

Before you start:

- [How I Organize 1,000+ AI Prompts and Workflows Inside Obsidian]({{ '/organize-1000-ai-prompts-obsidian/' | relative_url }})
- [One model library, two apps: the Obsidian vault that remembers every prompt]({{ '/creator-vault-shared-models-obsidian-prompts/' | relative_url }})
- [Minimalist Obsidian Vault Setup for Solo Creators (No Plugin Bloat)]({{ '/minimalist-obsidian-vault-solo-creators/' | relative_url }})
- [Obsidian + AI Coding Agents: The Workflow That Survives a Context Window]({{ '/obsidian-ai-coding-agents-workflow/' | relative_url }})
- [Automated Daily Backup & Sync for Obsidian Without Paying Monthly Fees]({{ '/automated-daily-backup-obsidian-free/' | relative_url }})
- [How to Fix ComfyUI Out-of-Memory (VRAM) Errors Without Buying a New GPU]({{ '/fix-comfyui-out-of-memory-vram-errors/' | relative_url }})
- [24 drawings in, two store specs out: the sticker pipeline we actually use]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }})
- [Best Budget GPUs for Local AI Image Generation (8GB vs 12GB vs 16GB VRAM)]({{ '/best-budget-gpus-local-ai-vram/' | relative_url }})

Counts come from my own ComfyUI history and LLM runner log for 7-27 November and 28 November-18 December 2026, and the failure notes written in Obsidian for both periods; the 21 seconds an image is the SDXL render time on the 16 GB card reported in this site's 16 GB benchmark, and the 3.0 minutes of operator time is the average from the timer in the log. The six-field retake log, the fixed failure categories, prompt versioning with a changelog and a fixed test set, and the four-block experiment log draw on published studio guides and tool notes read in November and December 2026 (AXIS AI Studios' retake log guide, Promptuary's prompt versioning guide, LoraTestKitchen's experiment log, Providia's reproducibility and budgets note, and Goragen's ComfyUI scaling guide). The 265 W and 18.2 cents a kWh are the same assumptions as the GPU power cost guide.

<p class="callout"><strong>The vault and the pipeline in this article:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> ships the prompt-note template, the folder layout and the scripts this workflow builds on; the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the validator that catches the cut-out, dimension and APNG failures before a human spends a re-run on them. Both are also sold in one download as the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> (saves $3).</p>
