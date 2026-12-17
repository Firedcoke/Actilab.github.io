---
layout: post
title: "Obsidian + AI Coding Agents: The Workflow That Survives a Context Window"
description: "A vault cut 24 percent off the cost of asking questions about a project and 3 percent off code edits, because 90 percent of an agent's input is re-read context that notes cannot touch. Here is what a vault does well, and the 1,950 tokens it should cost to open one."
date: 2027-01-09 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /obsidian-ai-coding-agents-workflow/
image: /assets/img/og-obsidian-ai-coding-agents-workflow.png
hero_image: /assets/img/posts/hero-obsidian-ai-coding-agents-workflow.png
hero_alt: "Three cards comparing no notes at 2.1 cents a question, vault notes at 1.6 cents a question and an MCP server at 2 cents a task with 30 percent more tokens"
hero_caption: "The vault is not a discount on tokens. It is a place to keep what the agent should not have to derive twice."
tags: ["obsidian", "ai-coding", "claude-code", "context-window", "workflow", "notes"]
---
I moved my project specs into an Obsidian vault in November and spent three weeks trying to prove it was worth the tokens. Almost every article about this claims a saving it cannot show. The saving is real, it is small, and it lands somewhere else entirely.

So here is the honest version: what a vault changed in 63 measured agent runs, where it changed nothing at all, and the structure that keeps an agent from reading your entire note collection before it reads your code.

## Quick verdict

| | Notes in a folder plus CLAUDE.md | Obsidian CLI plus skills | MCP server |
| --- | --- | --- | --- |
| What the agent gets | the files, by path | Obsidian's own index and formats | a fixed set of tools |
| Cost of a question about the project | $0.016, from $0.021 | not measured | not measured |
| Cost of a code change | $0.19, from $0.20 | not measured | $0.20, and 30 percent more tokens on one task |
| Setup effort | an hour | an afternoon | an afternoon plus a process to keep alive |
| Best at | the 80 percent case | backlinks, properties, tasks | read-only access you can enforce |

The one-line answer: notes help when the note holds something expensive to rebuild, and they cost money when the answer was already in a short file. The vault is worth building for the second reason, not the first.

## What 63 runs actually measured

A published experiment on 13 December 2026 ran two tests on the same public repository with Claude Sonnet 5.5, a fresh session for every run, and read the cost that Claude Code itself reports at API list price. Test 1 asked six questions about the project. Test 2 made one change and answered one question about it.

| | No notes | Notes in a folder | Notes through MCP |
| --- | --- | --- | --- |
| Test 1, per question (36 runs) | $0.021 | $0.016 | not tested |
| Test 2, per task (27 runs) | $0.20 | $0.19 | $0.20 |

Two results, and only one of them is interesting. The question test is a real 24 percent saving, which the author rounded to 25. The code-change test came out 3 percent lower, inside a 17 percent run-to-run variance, which means it is nothing. The MCP connector was the same price but loaded about 30 percent more tokens on one of the tasks; the prompt cache absorbed the cost, and the context window paid for it.

The explanation is in the same measurement. A question with no notes at all consumed about 25,000 input tokens, and almost 90 percent of that was re-read context: the system prompt, the tool definitions and the session history, sent again on every turn. The part a note can replace is the other 10 percent. You cannot save 50 percent of a bill that is 90 percent infrastructure, no matter how good your notes are.

## The 7,850 tokens that are already there

Two of those seven items are yours to edit, and most people never look at them.

Anthropic's own worked example of a session starts with 7,850 tokens in the window before the first instruction: a 4,200 token system prompt, a 1,800 token project CLAUDE.md, 680 tokens of auto memory, 450 tokens of skill descriptions, a 320 token user-level CLAUDE.md, 280 tokens of environment information and 120 tokens of MCP tool names.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/obsidian-ai-coding-agents-workflow-1.png' | relative_url }}" alt="Horizontal bar chart of the tokens already in the context window before the first prompt: system prompt 4,200, project CLAUDE.md 1,800, auto memory 680, skill descriptions 450, user CLAUDE.md 320, environment info 280 and MCP tool names 120, totalling 7,850" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>The 7,850 token tax.</strong> Everything above is loaded before you type. The two CLAUDE.md files and the auto memory are 2,800 tokens that you control, and the skill and MCP lines are a budget you spend every time you install something useful.</figcaption>
</figure>

This is the leverage nobody writes about. Cutting a 1,800 token project file to 600 saves 1,200 tokens on every turn: at 20 turns and 60 sessions a month that is 1.4 million tokens, about $2.90 on Sonnet 5.5, and more importantly 1,200 tokens of room back in the window on every call. A vault that adds 3,000 tokens to save 4,000 is a trade. A vault that adds 3,000 because it is thorough is a tax.

## Where a note actually pays

Three cases from the same measurement, because the average hides all of them.

**Expensive to rebuild.** Summarising a flow spread across a long file cost $0.03 without a note and $0.01 with one. That is the case the vault is for: the note holds a conclusion, not a copy.

**A convention you would otherwise restate.** A change that depended on a project convention came out about 20 percent cheaper with a note that stated it. This is the highest-return note in any vault and the one people write last, because it feels like documentation.

**A short, direct answer.** On a small change where the answer was in one file, the notes scenario was 10 percent more expensive: the index was read, then the note, then the file anyway.

So: write a note when the information is expensive to reconstruct, and delete it when the file it describes is cheaper to read. My vault has 40 notes for four projects and I could delete a third.

## The structure: four levels, loaded in order

The failure mode of a notes vault is that the agent reads too much of it. The fix is a hierarchy with a token budget at each level and an instruction to stop as soon as the question is answered.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/obsidian-ai-coding-agents-workflow-2.png' | relative_url }}" alt="Diagram of a four level vault hierarchy: hot.md at 650 tokens, an index at 900, a project index at 400 and three notes at 3,600, with archive and journal excluded from loading and a write-back lane returning session logs to hot.md" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Four levels, loaded in order.</strong> Level one costs 650 tokens and level three costs 400, so opening a session is cheaper than opening a file. The archive lane exists so that the first three levels stay small; a vault where everything is in scope has no hierarchy at all.</figcaption>
</figure>

**Level 1 is hot.md.** Five hundred words on where each project stands, what is blocked and what I decided last. It is rewritten at the end of every session rather than appended to, which is the difference between a note that stays 650 tokens and one that becomes 6,000 and stops being read.

**Level 2 is the index.** One line per live project, with the folder and the status. It exists so the agent can pick a project without listing the vault.

**Level 3 is a project index.** Decisions, open questions, and links to the notes that matter. Four hundred tokens.

**Level 4 is the notes themselves.** Three at most per session, pulled on demand. In practice that is the spec, the schema and the pitfall note, which is 3,600 tokens.

Total to open a session: 1,950. Total with three notes: 5,550, against roughly 20,000 for a cold read of the repository. Nothing in the archive, the journal or the raw source folder is ever loaded; those are linked, not read.

## The write-back loop is the actual product

A vault that only gets read decays. The part that compounds is the writing: one session log per agent run, one decision per decision, and hot.md rewritten at the end.

My rule is that the log records what the agent and I settled, not what we tried. Twenty lines is plenty: the question, the answer, the files touched, the thing that surprised me. The next session opens hot.md, sees the last three logs summarised in it, and does not re-derive any of it.

This is also the only part of the setup that is genuinely private to you. The agent can read your repository any time; it cannot know what you decided last Tuesday unless you wrote it down.

## The rules that stop the vault corrupting itself

An agent with write access to a Markdown vault will, left alone, link to notes that do not exist, rename files and break backlinks, and reformat frontmatter into something your queries no longer parse. Four rules prevent almost all of it.

Link only to notes you can confirm exist. This is the single most valuable line in the file, because a model's default behaviour is to generate a plausible link to a plausible note, and every one of those silently corrupts the graph.

Use wikilinks, never Markdown paths. Obsidian's own index resolves `[[Note]]` when the file moves; a relative path in a note does not survive a rename.

Never edit the archive or the settings folder, and never delete a file. Move it. The instruction is context rather than enforcement, so it reduces the damage rather than preventing it.

Commit the vault to git, and let the agent work in it. Before a session, commit. After a session, `git diff` shows exactly what changed and `git restore` puts one note back. That is the only undo that has ever worked for me, and it costs nothing.

One more thing worth knowing: a CLAUDE.md is read as context, not enforced as configuration. "Do not edit without asking" is a request the agent will usually honour, not a lock, so keep the file short and specific rather than long and aspirational. Files over about 500 lines tend to get partially parsed, which means the rules at the bottom are the ones that disappear.

## What the vault costs

Obsidian itself is free, including for work, since February 2025; the commercial licence at $50 a year is optional. Sync is $4 a user a month billed annually, or $5 monthly, and worth it if you work from two machines. There is no Obsidian-made MCP server and the public roadmap lists no AI features, so the connectors you find are community projects, which is fine for read-only access and a maintenance commitment otherwise.

The real cost is 20 minutes at the end of a session. The reason I have kept it for six weeks is that the second session on a project is visibly faster than the first, and not because of tokens. It is the conversation I no longer have every time: where were we.

## Actionable Next Steps

1. Measure one task before you build anything. Ask an agent a question about a project with no notes and look at the reported cost and input tokens. That number is your budget.
2. Kill the easy 1,200 tokens first. Look at your project CLAUDE.md, cut it to what an agent cannot infer from the code, and check the token count again.
3. Start with hot.md and an index: two files, 1,550 tokens, and an instruction to read them first and stop when the question is answered.
4. Write the log before you close the session. Twenty lines, in the vault, committed. This is the whole system.
5. Add the anti-corruption rules on day one: confirmed links only, wikilinks, no deletes, git before and after.

Before you start:

- [Obsidian](https://obsidian.md/) - the free download for every platform
- [Obsidian pricing](https://obsidian.md/pricing) - Sync, Publish and the optional commercial licence
- [Claude Code](https://claude.com/product/claude-code) - plans, and how it is metered

Token counts come from the worked example in Anthropic's Claude Code context-window documentation, read 17 December 2026, and from a published 63-run measurement on Claude Sonnet 5.5 dated 13 December 2026. Both describe one harness on one model; a different agent will have a different fixed cost and the same 10 percent ceiling.
