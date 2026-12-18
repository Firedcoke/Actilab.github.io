---
layout: post
title: "Obsidian + Git + Local LLM: Zero-Cost Offline Personal Knowledge & Creator Workflow"
description: "One Markdown vault, versioned by Git and read by a model running on your own laptop. Obsidian is free for all uses, GitHub private repos are free, and Ollama runs qwen3:8b from 5.2 GB on disk. The folder layout, the git commands, the local plugins and a 20-minute weekly routine for a $0 software stack."
date: 2027-02-11 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /obsidian-git-local-llm-offline-workflow/
image: /assets/img/og-obsidian-git-local-llm.png
hero_image: /assets/img/posts/hero-obsidian-git-local-llm.png
hero_alt: "Three cards for an offline creator stack: Obsidian at $0, a Git repository at $0 with a 1 GB recommended ceiling, and a local Ollama model at 5.2 GB on disk"
hero_caption: "Notes on disk, history in Git, thinking on your own hardware."
tags: ["obsidian", "git", "local-llm", "ollama", "offline", "pkm", "workflow"]
---
The laptop is in airplane mode. The vault has 1,800 notes, the last commit is eleven minutes old, and the model that just tightened this opening paragraph is running on the same machine, using a port that never leaves localhost. No note, prompt or draft went anywhere. The monthly software bill for the three layers is zero dollars.

This is not a trick or a trial plan. Obsidian is free for personal and commercial use, Git hosting has a free private tier, and Ollama runs open-weight models locally. What the setup asks for instead is a little discipline about files and a laptop with enough memory to hold a model. This article is the exact stack I use for a one-person studio: how the vault is laid out, how Git handles versions and drafts, which local model fits which machine, which plugins keep the model offline, and how a note becomes a published article without a subscription appearing anywhere in the chain.

## Quick verdict

| Layer | Tool | Cost | What leaves your computer | Where it breaks |
| --- | --- | --- | --- | --- |
| Notes | Obsidian | $0, free for personal and work use | nothing by default | you bring your own sync if you need one |
| History | Git plus a private remote | $0 on GitHub's free private repos | the repository you push | single files over 100 MiB; merge conflicts on two devices |
| Thinking | Ollama plus an open-weight model | $0 | nothing while the model is local | speed and quality depend on your RAM |
| Optional | Obsidian Sync / Publish | $4 / $8 per month, billed annually | encrypted vault / pages you publish | not needed for the stack below |

**The one-line version:** Obsidian stores the knowledge, Git remembers every version and branch of it, and a local LLM is the editor that can read your notes without uploading them. Every other tool named here is optional.

## What "zero cost" actually means

Obsidian has been free for all purposes since 20 February 2025, including commercial and organisational use; the commercial licence at $50 per user per year and the $25 one-time Catalyst licence are optional ways to support development. Downloading it does not require an account. The paid services are separate: Sync Standard costs $4 per user per month billed annually ($5 monthly) for one vault, 1 GB of storage, a 5 MB maximum file and one month of version history; Sync Plus is $8 per user per month billed annually for ten vaults, 10 GB and a 200 MB maximum file; Publish is $8 per site per month billed annually. None of those is required for what follows.

Git is free, and GitHub's private repositories are free; the other git hosts work the same way. Ollama and the models it pulls are free. The costs you actually pay are the computer you already own and the electricity it draws. The practical question is therefore not "what does it cost" but "what hardware do I need to run a model that is useful for writing".

| Machine memory | Chat model | Download | Context listed by Ollama | Fit |
| --- | --- | --- | --- | --- |
| 8 GB | qwen3:4b | 2.5 GB | 256K tokens | comfortable next to Obsidian and a browser |
| 16 GB | qwen3:8b | 5.2 GB | 40K tokens | the default drafting and editing model |
| 16 GB or more | gemma3:12b | 8.2 GB | 128K tokens | slower, better prose, close everything else |
| any | gemma3:4b | 3.4 GB | 128K tokens | fast rewrites and short summaries |
| any | nomic-embed-text | 274 MB | 2K tokens in the Ollama tag | semantic search for English notes |
| any | bge-m3 | 1.2 GB | 8K tokens in the Ollama tag | semantic search for Korean or mixed-language notes |
| any | mxbai-embed-large | 670 MB | 512 tokens | higher-precision English search |

One caveat about that column: the file size is the weights, not the working memory. The context you give the model is held in memory too, so a 5.2 GB model can sit at roughly 5.9 GB while generating. On 16 GB of RAM that is fine; on 8 GB, start with a 4B model and keep the context short. If you want to know the real cost of a bigger model against cloud APIs, the break-even arithmetic is in [Local LLM vs Cloud API]({{ '/local-llm-vs-cloud-api-breakeven/' | relative_url }}); this article assumes you have picked local and want the workflow around it.

## Step 1: Build a vault Git can love

Git tracks text beautifully and binary files badly, so the vault is organised so that text is the default and attachments are deliberate. I use one vault with a small, boring skeleton:

```
vault/
  00_inbox/        quick captures, unsorted
  10_notes/        durable notes, one idea per file
  20_projects/     a note per project, links everything else
  30_drafts/       articles and posts in progress
  40_publish/      approved front matter, ready to export
  90_archive/      finished and retired material
  _templates/      note, project and article templates
  attachments/     images, PDFs and other binaries
```

Two conventions do most of the work. First, every note starts with properties: `status` (seed, note, draft, published), `created`, `updated`, `tags`, and `source` when the note is built from a URL, book or conversation. Second, a note earns its place in `10_notes/` only when it links to at least one project or another note; an unlinked note belongs in the inbox until it does. That single rule keeps the vault connected enough for search and for a model reading the links around a draft.

Before the first commit, create a `.gitignore` at the vault root so that window state and machine-specific caches never enter history:

```
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/cache
.trash/
.smart-env/
*.tmp
```

Keep the rest of `.obsidian/` if you want your plugin list and hotkeys to travel with the vault, but never commit a plugin folder that holds an API key. Then start the repository:

```
cd vault
git init -b main
git add -A
git commit -m "vault: initial commit"
git remote add origin git@github.com:<you>/<private-vault>.git
git push -u origin main
```

GitHub's documented limits are the reason for keeping images and video out of the repository: a file over 50 MiB produces a warning, a single file over 100 MiB is blocked, and repositories are recommended to stay under 1 GB and strongly under 5 GB, with 10 GB as the on-disk guidance. A few hundred Markdown notes are a rounding error against those numbers; a folder of PNG export sheets is not.

## Step 2: Let Obsidian drive Git

Installing the community plugin **Obsidian Git** (author Vinzent03, version 2.45.0 released 18 December 2026) turns the editor into a version-control client. On desktop it uses your system Git; on mobile it runs a JavaScript implementation of Git, which is why the settings say "desktop only" on a few options. These are the settings I keep:

| Setting | Value | Reason |
| --- | --- | --- |
| Auto commit-and-sync interval | 30 minutes | commits and pushes while you write |
| Auto commit-and-sync after stopping file edits | on | waits until you pause instead of committing mid-sentence |
| Start the automatic timer from the latest commit | on | a manual commit resets the clock |
| Pull on startup | on | you open on the newest text |
| Merge strategy | merge on desktop | simplest behaviour for Markdown |
| Pull on commit-and-sync | on if more than one device; off is fine on one laptop | avoids unnecessary network round trips |
| Push on commit-and-sync | on | turning it off leaves local-only commits |
| Globs for auto commit-and-sync | Exclude matches: `attachments/**` and `.smart-env/**` | big binaries and search indexes stay out of automatic staging |
| Squash commits before push | on, desktop | one tidy commit per session |

The plugin's documentation is worth reading on the interval: the timer works across Obsidian sessions, so if you close the app before the 30 minutes are up, the commit-and-sync runs the next time you open it. The exclusion globs affect automatic staging only; anything you stage by hand is still committed.

For an article, do not write straight on `main`. A branch per piece gives you a reversible experiment and a clean diff:

```
git switch -c draft/obsidian-git-local-llm
# write in 30_drafts/obsidian-git-local-llm.md
git add 30_drafts/obsidian-git-local-llm.md
git commit -m "draft: outline, sources, first pass"
git diff --word-diff main -- 30_drafts/obsidian-git-local-llm.md
git switch main
git merge --no-ff draft/obsidian-git-local-llm
```

`git diff --word-diff` is the part that replaces a track-changes subscription: it marks added and removed words inline between the branch and `main`, so a 2,000-word rewrite becomes readable in one screen. If the second pass made the piece worse, delete the branch and the file is exactly as it was. If you publish a short note instead of a long article, the same branch is still cheap.

## Step 3: Put a model beside the vault

Ollama is a local model runner: install it, and it listens on `http://localhost:11434`, exposing both its own API and an OpenAI-compatible endpoint at `http://localhost:11434/v1` that most Obsidian plugins expect. Check it is running and pull the two models you need:

```
curl http://localhost:11434
ollama pull qwen3:8b
ollama pull nomic-embed-text
ollama list
```

One environment variable matters if you want the offline promise to be literal: `OLLAMA_NO_CLOUD=1`. Ollama's library now includes cloud-tagged models whose names end in `-cloud`; they run on Ollama's servers, not your machine. Setting the variable and restarting the app keeps cloud models out of the picker, so nothing is sent anywhere by accident. Model licences are their own question: Qwen3 is published under Apache 2.0, Gemma 3 under Google's Gemma terms, and both are worth a look before you put model output into a paid product.

You can use the model from the terminal without a single plugin. Two habits cover most of the drafting work:

```
cat 30_drafts/obsidian-git-local-llm.md | ollama run qwen3:8b "Tighten this draft for a technical reader. Keep every number and link exactly. Return only the revised text."

ollama run qwen3:8b "You are given one note. List any claim in it that needs a source, and nothing else: $(cat 10_notes/git-large-files.md)"
```

The first command is an editor; the second is a reading list. Neither one has the model fetch anything from the internet: it only knows what you pipe into it.

## Step 4: Plugins that keep the model local

Four community plugins cover the useful cases, and they can be combined, but two are enough for most people.

| Plugin | What it does | Local model setup | Watch out for |
| --- | --- | --- | --- |
| Local GPT + AI Providers (pfrankov, MIT, 4.3.13, 26 Oct 2026) | runs actions on selected text: continue writing, summarise, fix grammar, find action items, custom prompts | add an Ollama provider in AI Providers at `http://localhost:11434`; choose the provider in Local GPT | the AI Providers plugin also supports cloud services; add only Ollama if you want the offline promise |
| Copilot for Obsidian (logancyang, 4.1.2, 9 Dec 2026) | chat beside the note; Quick Chat; agent chat that can search and edit notes with permission | Settings, Copilot, BYOK, add provider, Ollama, `http://localhost:11434/v1`, leave the key empty, Enable CORS if replies stall | hosted models and agent backends such as Claude Code send prompts to cloud services; pick the Ollama model in the picker |
| Smart Connections (Brian Petro, 4.7.2, Aug 2026) | sidebar of semantically related notes; lookup by meaning | ships a built-in local embedding model; no Ollama or API key needed for the core | index lives in `.smart-env/`; run it before adding that folder to `.gitignore` and exclude archive folders first |
| Smart Composer | chat, apply-edit and vault search with Ollama or other providers | add Ollama at `127.0.0.1:11434`; embedding list includes nomic-embed-text, mxbai-embed-large, bge-m3 | the README says it is no longer under active development |

Local GPT is the one I would install first, because its actions map one-to-one onto editing tasks and it uses the links and backlinks of the current note (plus PDFs) as context. Its author's own note recommends `nomic-embed-text` for English notes and `bge-m3` when the vault mixes languages, which matches the table above. Copilot is the better choice if you want a conversation in a side panel; its free Quick Chat works with Ollama, and the semantic vault search has moved to a separate local app called Miyo in version 4. Two settings deserve a check after installation: select the Ollama model explicitly rather than leaving a hosted default, and turn on CORS for the Ollama provider if the first request returns nothing.

## The creator loop, start to finish

Here is how a note becomes a published post with this stack, using only local operations until the final export.

1. **Capture** in `00_inbox/` with the template. The model is not involved. Write the raw observation, paste the link, add `status: seed`.
2. **Connect** by promoting it to `10_notes/` and linking the project note plus two to five related notes. Smart Connections lists related notes in the sidebar as you type, which catches duplicates and missing links.
3. **Outline** with Local GPT on the project note: "Here are the linked notes. Propose three article outlines for a technical reader, with the notes each section would use." Keep the outline you like in `30_drafts/`.
4. **Draft** in `30_drafts/` on a branch. Use the terminal editor prompt above for tightening; use Local GPT's summarise action on long notes instead of rereading them.
5. **Audit** with the model before a human read: "List any sentence in this draft that is not supported by these notes." It is not a fact-checker, but it reliably surfaces the paragraph where you drifted from your own material.
6. **Version** the change with `git diff --word-diff main` and commit on the branch. If a rewrite goes wrong, the branch is one command away from gone.
7. **Export** to `40_publish/` with the final front matter, then copy the Markdown into your static site's `_posts/`. Publishing is a deliberate manual copy; nothing in the vault pushes to the public web.
8. **Archive** the notes and the draft in `90_archive/` with `status: published` and a link to the live URL.

Published articles done with the earlier version of this workflow include [Obsidian + AI coding agents]({{ '/obsidian-ai-coding-agents-workflow/' | relative_url }}) and [organizing 1,000 AI prompts in Obsidian]({{ '/organize-1000-ai-prompts-obsidian/' | relative_url }}). Those pieces cover the context-window economics and the prompt library structure; this one is the offline plumbing that holds them together.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/obsidian-git-local-llm-1.png' | relative_url }}" alt="Five-stage offline creator loop: capture in Obsidian, connect with links and local embeddings, draft with Ollama, version in Git and export to the blog, above a hardware fit table and a list of files kept out of Git" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>Five stages, zero cloud calls.</strong> Capture, connect, draft, version, export. Every tool in the loop reads and writes either the vault folder or localhost:11434; the only step that leaves the machine is the final manual copy to your blog. The panels below the loop are the two settings that keep it alive: a model that fits your RAM and a repository that never swallows a binary.</figcaption>
</figure>

## A 20-minute weekly routine

| Minutes | Task | Where |
| --- | --- | --- |
| 0-5 | Read last week's history | `git log --oneline --since="1 week ago"` |
| 5-10 | Empty the inbox: link, promote or delete | `00_inbox/` |
| 10-15 | Re-index semantic search and exclude stale folders | Smart Connections or Local GPT settings |
| 15-18 | Check the repository is still light | `git status`, `du -sh .git` |
| 18-20 | Update one project note with what changed | `20_projects/` |

If `du -sh .git` crosses a few hundred megabytes, something binary got committed. Move it to Git LFS or out of the repository; the page on [automated Obsidian backup]({{ '/automated-daily-backup-obsidian-free/' | relative_url }}) covers the separate question of keeping a second copy, which this workflow does not replace.

## What zero cost does not buy

- **Syncing between devices.** Git is a history, not a live sync for simultaneous edits on a phone and a laptop. If you want the official sync with encrypted storage and version history, Obsidian Sync starts at $4 a month billed annually (1 GB, 5 MB maximum file); on the free path, pull before you edit and push after.
- **Frontier model quality.** A 4B model on a laptop is a competent summariser and a fair editor; it is not a research assistant. The local model is best on text you supply, not on questions about the world.
- **Speed on CPU.** Without a GPU, long prompts with an 8B model take tens of seconds. Keep prompts short, use a 4B model on 8 GB machines, and close heavy apps.
- **Large binaries.** The 50 MiB warning and the 100 MiB block are hard limits for ordinary Git objects. Video, PSD files and export sheets live outside the vault repository.
- **Nobody to call.** When Git conflicts or a plugin breaks, the fix is a text editor and a search. That is the trade for keeping your notes in plain files.

## Actionable Next Steps

1. Download Obsidian, create the folder skeleton and add the `.gitignore` before the first commit.
2. Create a private repository, push the vault, install Obsidian Git and set a 30-minute commit-and-sync with commit-after-edits and pull-on-startup.
3. Install Ollama, run `ollama pull qwen3:8b` (or `qwen3:4b` on 8 GB) and set `OLLAMA_NO_CLOUD=1` before restarting.
4. Pull `nomic-embed-text` for English notes, or `bge-m3` if your notes are in Korean or mixed languages.
5. Install Local GPT with AI Providers (or Copilot), select only the Ollama provider, and turn on CORS if the first request stalls.
6. Draft every article on a branch and run `git diff --word-diff` before merging to `main`.
7. Keep images, video and export sheets out of the Git repository and keep the repository under 1 GB.

Sources and checks, all read on 19 December 2026:

- [Obsidian pricing](https://obsidian.md/pricing) - free plan, Sync $4, Publish $8, Commercial $50 per user per year, Catalyst $25
- [Obsidian licence overview](https://obsidian.md/license) and [Obsidian is now free for work](https://obsidian.md/blog/free-for-work/) - free for personal and commercial use since 20 February 2025
- [Obsidian Sync](https://obsidian.md/sync) - Standard and Plus limits
- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) and [its feature notes](https://github.com/Vinzent03/obsidian-git/blob/master/docs/Features.md) - automatic commit-and-sync, globs, pull on startup; version 2.45.0 on 18 December 2026
- [GitHub: about large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) and [repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits) - 50 MiB warning, 100 MiB block, 1 GB and 5 GB recommendations, 10 GB on-disk guidance
- [Ollama: qwen3](https://ollama.com/library/qwen3), [gemma3](https://ollama.com/library/gemma3), [nomic-embed-text](https://ollama.com/library/nomic-embed-text), [bge-m3](https://ollama.com/library/bge-m3), [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large) - download sizes and listed context windows
- [Local GPT](https://community.obsidian.md/plugins/local-gpt) - actions, Ollama embedding options, version 4.3.13 on 26 October 2026
- [Smart Composer](https://community.obsidian.md/plugins/smart-composer) - Ollama, vault search, maintenance notice
- [Copilot for Obsidian](https://github.com/logancyang/obsidian-copilot) - version 4.1.2 on 9 December 2026, Ollama provider setup and CORS setting
- [Smart Connections](https://community.obsidian.md/plugins/smart-connections) - built-in local embedding model, version 4.7.2 in August 2026

Prices, version numbers and download sizes are as published on those pages on the date checked and can change. Nothing in this article is legal advice about model or software licences; check the licence of any model whose output you sell.

<p class="callout"><strong>The vault behind this workflow:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> is $9 and documents the folder layout, prompt notes and shared model library I use. The sticker and emoticon production scripts are the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> at $12, and both together are the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle at $18</a>.</p>
