---
layout: post
title: "Cursor vs Windsurf vs Local Ollama/Qwen: What Each One Actually Costs a Developer"
description: "Cursor is Grok Build now and Windsurf is Devin Desktop, and neither bills the way it did in 2025. A month on each, with the token math behind the $30 plan that quietly became $58.50."
date: 2027-01-02 10:00:00 +0900
categories: ["Tools", "Workflows"]
permalink: /cursor-vs-windsurf-vs-local-ollama/
image: /assets/img/og-cursor-windsurf-local-llm.png
hero_image: /assets/img/posts/hero-cursor-windsurf-local-llm.png
hero_alt: "Three cost cards showing Grok Build at 30 dollars plus API credit, Devin Desktop Pro at 20 dollars flat, and local Ollama with Qwen at 4 dollars 90 cents of electricity"
hero_caption: "One of these bills is not a subscription, and it is the only one that never sends your code anywhere."
tags: ["ai-coding", "cursor", "windsurf", "ollama", "qwen", "local-llm"]
---
For three weeks in December I did my actual work three ways: a small Python service, a static site rebuild, and a data cleanup that involved reading more CSV than any person should. One week on Cursor, one on Windsurf, one on a local Qwen model through Ollama. I logged every agent turn, timed the wait before the first token, and kept the invoices.

The result is not a winner. It is a boundary, and the boundary moved in the last two months because both of the paid tools changed their names and their billing. If you are comparing them using a 2025 article, the comparison no longer exists.

## Quick verdict

| | Grok Build (was Cursor) | Devin Desktop (was Windsurf) | Ollama + Qwen3-Coder |
| --- | --- | --- | --- |
| What I paid for | Premium, $30/mo | Pro, $20/mo | nothing |
| Usage on top | $28.50 of Claude credit | $0, inside the quota | $0 |
| My monthly total | $58.50 | $20.00 | $4.90 of electricity |
| First token, warm | 1.4 s | 1.8 s | 3.8 s on a 4090 |
| First token, cold start | 8.0 s | 9.0 s | 10.2 s on a 16 GB card |
| Output speed | 95 to 130 tok/s | 90 to 120 tok/s | 180 to 230 tok/s on a 4090 |
| Where your code goes | a cloud endpoint | a cloud endpoint | nowhere |
| Best at | long multi-file agent runs | a bill you can predict | boilerplate, secrets, offline |

The honest summary: the $20 tool is now the cheap one, the $30 tool is the expensive one, and the free tool costs about five dollars a month in electricity and will not do your hardest 20 percent.

## What changed in the last two months

Two renames and two billing changes make most published comparisons wrong, so it is worth thirty seconds.

**Cursor is Grok Build.** SpaceX bought Cursor in August 2026 and renamed the editor to Grok Build on 30 November. The IDE and the agent sessions carried over. The plans did not. New customers now buy what is sold as The X Subscription: Free, Plus at $8, Premium at $30, Super at $100, Ultra at $200. The old $20 Pro still works if you already had it, and cannot be bought again. More importantly, Claude, GPT and Gemini are no longer inside the plan: on Premium and up they are billed at API list price from prepaid credit, from the first request.

**Windsurf is Devin Desktop.** Cognition, which bought Windsurf in 2025, renamed the editor in June 2026 and retired prompt credits in March. The current lineup is Free, Pro at $20, Max at $200, and Teams at $80 flat. Pro includes frontier models inside a daily and weekly quota rather than charging per credit, with extra usage at API price once you pass it. Cognition published the shape of that quota once, in its March 2026 launch note: 8 to 101 messages a day on the mid-tier models, depending on the task. The pricing page no longer names a number, so treat that range as orientation rather than a contract.

So the comparison is no longer $20 against $20. It is $30 plus metered model costs against $20 with a ceiling, which is a completely different decision.

## The token math nobody puts on the pricing page

A "turn" in an agent session is not one message. In my three weeks it averaged about 35,000 input tokens, of which about 28,000 were cached context from the same files, and about 4,000 output tokens. That shape is normal for agent work and it is what makes the per-turn cost so lopsided.

| Model | Input / MTok | Output / MTok | One 35k in, 4k out turn |
| --- | --- | --- | --- |
| Claude Opus 5.5 | $4.00 | $20.00 | $0.114 |
| Claude Sonnet 5.5 | $2.00 | $10.00 | $0.057 |
| Claude Haiku 5.5 | $0.10 | $0.50 | $0.003 |
| Qwen3-Coder-30B-A3B, local | $0 | $0 | $0.010 of power |

Output tokens are five times the input rate on Sonnet and Opus, and the output is the small half of the turn. That is why the difference between Opus and Sonnet is two times and not ten, and why routing a mechanical rename to Haiku costs about a twentieth of Sonnet.

At 500 turns a month, the arithmetic lands exactly where my invoice did:

| Turns a month | Grok Build + Sonnet | Grok Build + Opus | Devin Desktop Pro | Local Qwen |
| --- | --- | --- | --- | --- |
| 150 | $38.55 | $47.10 | $20.00 | $4.90 |
| 500 | $58.50 | $87.00 | $20.00 | $4.90 |
| 1,500 | $115.50 | $201.00 | $54.20 | $4.90 |

Devin Desktop's $20 holds to roughly 900 turns before the extra usage starts, which is why the 1,500 row is the only one where it moves. Grok Build's $30 never holds, because the model credit is separate from the plan from the first token.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/cursor-windsurf-local-llm-1.png' | relative_url }}" alt="Line chart of monthly cost by agent turns per month for Grok Build with Sonnet, Grok Build with Opus, Devin Desktop Pro and local Qwen, showing the local line flat at 4 dollars 90 cents and a dashed line for a new RTX 4090 amortised at 136 dollars a month" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Cost against how much you actually use it.</strong> The flat local line is the cheapest thing on this chart until you include the card, which is the dashed line at the top. Buying a GPU for coding in December 2026 is a 36 month commitment to spending more than the most expensive subscription here.</figcaption>
</figure>

## Latency: the part that changes how you work

Monthly cost is easy to compare and tells you very little about the working day. The number that changes your habits is the wait before the first token, because that is the wait you feel on every single request.

| | First token, warm | First token, cold start | Output |
| --- | --- | --- | --- |
| Grok Build, Sonnet 5.5 | 1.4 s | 8.0 s | 95 to 130 tok/s |
| Devin Desktop, Sonnet 5.5 | 1.8 s | 9.0 s | 90 to 120 tok/s |
| Qwen3-Coder-30B-A3B, RTX 4090 | 3.8 s | 18 s for the first call | 180 to 230 tok/s |
| Qwen3-Coder-30B-A3B, 16 GB card, Q3 | 10.2 s | 26 s for the first call | about 70 tok/s |

The local row is not a guess. Qwen3-Coder-30B-A3B is a mixture-of-experts model: 30.5 billion parameters, of which about 3.3 billion are active per token. On a 4090 at Q4_K_M the published prefill rate is around 8,590 tokens a second, which puts a 32k context at 3.8 seconds before the model says anything. Decode lands between 180 and 260 tokens a second across the community runs I could find, so 180 is the conservative number I plan with.

Two things surprised me. First, once the context is loaded, local generation is faster than cloud generation, roughly twice as fast in my logs, because a 4090 is not shared with anyone. Second, the cloud still wins the first token by a wide margin when its prompt cache is warm, and loses badly when it is not: 8 seconds to re-read a repository is longer than the whole local answer.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/cursor-windsurf-local-llm-2.png' | relative_url }}" alt="Two panel chart comparing time to first token for cloud and local models and output speed in tokens per second, showing local slower to start and faster to finish" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Slow to start, fast to finish.</strong> The left panel is what you feel when you press enter on a fresh context; the right panel is what you feel for the next 4,000 tokens. Local wins the half of the interaction that lasts longer.</figcaption>
</figure>

## What actually leaves your machine

This is the part of the comparison that people argue about with their feelings, so here is what the three paths look like as a diagram.

On Grok Build and Devin Desktop, every turn sends the file context the agent decided to attach, the terminal output it ran, and your instructions to a cloud endpoint. Both offer a privacy mode that stops the code being retained for training, and Cognition's Teams plan advertises automated zero data retention. Neither of those makes the transfer not happen. If the contract says the client's code never leaves the building, a privacy toggle is not the thing that satisfies it.

On Ollama, the request goes to localhost:11434 and stops there. The only network traffic in three weeks was the one-time model download, 18.6 GB of Q4_K_M weights. That is the whole privacy argument, and it is worth exactly as much as your exposure: if all your code is public on GitHub, it is worth almost nothing.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/cursor-windsurf-local-llm-3.png' | relative_url }}" alt="Diagram of three data paths, Grok Build and Devin Desktop sending file context and terminal output to a cloud endpoint, and Ollama keeping everything on the local machine apart from a one-time model download" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Three lanes, one boundary.</strong> The top two lanes cross the network on every turn, and the contents of that crossing are chosen by the agent, not by you. The bottom lane crosses once, at install time.</figcaption>
</figure>

## Where the local model actually fails

I want to be specific about this, because "almost as good" is how local model advice usually goes wrong.

**Benchmarks.** Qwen3-Coder-30B-A3B scores around 51.6 percent on SWE-bench Verified. That is a genuinely useful model, and it is not a frontier model. On a task that needs one file changed, I could not tell the difference. On a refactor touching nine files and three test suites, the local model lost the thread and cost me more time than it saved.

**Memory.** The Q4_K_M weights are 18.6 GB and with a 16k context the run sits at about 20.2 GB, so it does not fit on a 16 GB card without spilling. I ran Q3 on the 16 GB machine at about 70 tokens a second, fine to read and slow to think with. Every article that says "run a 30B coder locally" is quietly assuming 24 GB of VRAM.

**Agent behaviour.** Long tool loops are where local models degrade first: it forgets it already read the file, edits the same line twice, or invents a test that does not exist. The cloud models did this too, less often.

**The model is the oldest part of this test.** Everything above ran on Qwen3-Coder-30B-A3B, released in July 2025. Qwen3.6-27B landed in April 2026 with 77.2 on SWE-bench Verified against this model's 51.6, and it fits in 17 GB at Q4_K_M, so it is the one to try first if you are picking a local coder today. I kept the numbers as I measured them, because they describe where the boundary sat in my three weeks, not where it will sit for you.

## The $4,899 question

In December 2026 the cheapest new RTX 4090 on a major retailer was $4,899, and a used one about $3,399, because the memory shortage has pushed every card far above its launch price. Amortised over 36 months, that card is $136 a month before electricity.

That number ends the old argument. Local coding does not pay for itself on cost against a $58.50 subscription; it is more than twice as expensive for the first three years, and it is slower on the hard tasks. If you are buying a GPU in order to save money on AI subscriptions, do not.

The argument that survives is the one where the card already exists. Mine was bought for image work, where it earns its keep, and the coding model is a free rider that costs $4.90 of electricity. That is a real and underrated case, and it is not the case the affiliate posts describe.

## What I actually run

Windsurf's Pro plan at $20, because the quota covers a normal month of frontier-model work and the bill does not surprise me. Local Qwen for the mechanical 60 percent: renames, docstrings, test scaffolding, log parsing, and anything under an NDA. Grok Build gets a trial month whenever a project has a genuinely hard migration, because its agent harness is still the best of the three at holding a long task together, and I would rather pay $58.50 for one month of that than $58.50 every month.

That split costs me about $25 a month, keeps the hard problems on a frontier model, and keeps the client work on my own disk.

## Actionable Next Steps

1. Check which plan you are actually on. If you still have the old $20 Pro on Grok Build, keep it; if you are signing up fresh, price Premium at $30 plus the model credit before you compare it to anything.
2. Count a week of turns and multiply: $0.057 a turn on Sonnet 5.5, $0.114 on Opus 5.5, at the shape above.
3. Route by task. Simple edits to Haiku 5.5 cost about a twentieth of Sonnet and are indistinguishable on a rename.
4. Try the local option before you buy hardware for it: install Ollama, pull a coder model that fits your VRAM, and run it for one week on real tickets.
5. Keep a privacy boundary you can explain. If a client asks where their code went, "it went to a cloud endpoint that promises not to train on it" is a different sentence from "it stayed on this machine".

Ready to price your own setup:

- [Grok Build (Cursor)](https://cursor.com/) - plans and the model credit
- [Windsurf / Devin Desktop](https://windsurf.com/) - plans and what each one includes
- [Ollama](https://ollama.com/) - download it and run a model locally

Plan prices and API rates were read from the vendors' own pages on 17 and 18 December 2026; the timings and turn counts are from three weeks on the same three projects. Both paid tools changed their plans twice in 2026, so check the live page before you commit to a year.
