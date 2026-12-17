---
layout: post
title: "n8n Self-Hosted vs Make vs Zapier in 2026: What 12,000 Runs a Month Actually Cost"
description: "Zapier bills tasks, Make bills credits, n8n bills executions, and the same five-node workflow is 60,000 tasks or 12,000 runs depending on who is counting. The normalized price, the tier that binds, and the error handling nobody compares."
date: 2027-01-07 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /n8n-vs-make-vs-zapier-solo-builders/
image: /assets/img/og-n8n-vs-make-vs-zapier-solo-builders.png
hero_image: /assets/img/posts/hero-n8n-vs-make-vs-zapier-solo-builders.png
hero_alt: "Three pricing cards comparing Zapier Professional at 433 dollars 50 cents for 50,000 tasks, Make Core at 81 dollars for 80,000 credits and a self-hosted n8n on a 23 dollar 59 cent VPS"
hero_caption: "Same workflow, same 12,000 runs, three meters. The gap between the first card and the third is a factor of eighteen."
tags: ["n8n", "make", "zapier", "automation", "self-hosting", "pricing"]
---
Every comparison of these three tools compares prices across different units, which is why the conclusions are all over the place and usually reflect which pricing page the author read last. Zapier bills a task. Make bills a credit, and a credit is one module action including the trigger. n8n bills an execution, and an execution is an entire workflow run whatever is inside it.

Those are not three prices for the same thing. They are three meters attached to the same water pipe, and until you convert between them the comparison is meaningless. So this is one five-node workflow, priced on all three, at a volume a solo builder would recognise: 12,000 runs a month.

## Quick verdict

| | Zapier Professional | Make Core | n8n Cloud | n8n self-hosted |
| --- | --- | --- | --- | --- |
| Unit | task | credit | execution | execution |
| Plan that covers 12,000 runs | 50,000 tasks, $433.50 | 80,000 credits, $81.00 | 50,000 executions, $144.00 | unlimited |
| Annual billing | $289.00 | $65.00 | $120.00 | n/a |
| Cost per run, plan full | $0.0347 | $0.00506 | $0.00288 | $0.00047 |
| Retry without work | Autoreplay, paid plans | 3 system error types | none by default | none by default |
| Runs where you want them | vendor cloud | vendor cloud | vendor cloud | your VPS |

The one-line answer: Make is the cheapest managed option at this volume, n8n Cloud overtakes it once workflows get step-heavy and busy, Zapier loses on price at every volume I modelled, and a self-hosted n8n is eighteen times cheaper than Zapier and three times cheaper than Make if your time is free.

## One run, three meters

Here is the workflow: a webhook trigger, an HTTP fetch to an internal API, a write to an Airtable record, a row in a Notion database, and a Slack message. Five nodes, four of which do real work after the trigger.

- **Zapier** charges four tasks. The webhook trigger is free, and so are built-ins like filters and formatters, which is genuinely generous until you need a fifth action step.
- **Make** charges five credits, because its trigger and its webhook read are module actions like any other.
- **n8n** charges one execution, no matter how many nodes you chain inside it.

Multiply by 12,000 runs and the same work becomes 48,000 tasks, 60,000 credits or 12,000 executions. That is the conversion, and it is the only part of this article that matters. Every pricing table you have read compares one of those numbers to another as if they were the same thing.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/n8n-vs-make-vs-zapier-solo-builders-1.png' | relative_url }}" alt="Stepped line chart on log scales of the monthly bill against workflow runs per month for Zapier, Make, n8n Cloud and self-hosted n8n, showing Zapier above 400 dollars at 12,000 runs, Make at 81 dollars, n8n Cloud at 144 dollars and self-hosted n8n flat at 23 dollars 59 cents" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>The staircase that decides it.</strong> Each step is a plan limit rather than a discount, which is why the bill jumps rather than rises. At 12,000 runs Zapier is 5.4 times Make and 18 times a VPS that you have to look after yourself.</figcaption>
</figure>

## The tier is the decision, not the price

A plan is not a rate, it is a bucket, and you pay for the next bucket up the moment you cross a line. That is what the staircase shows.

Zapier's free plan is 100 tasks and two steps, so a five-node workflow cannot run on it at all. From there the Professional tiers double in price per order of magnitude: 2,000 tasks for $73.50, 50,000 for $433.50, all at monthly rates. Crossing 50,000 by one task moves you to 100,000 tasks and $733.50, which is a $300 jump for one task.

Make's buckets are tighter and cheaper: 10,000 credits is $16, 80,000 is $81. Because 12,000 runs at five credits is 60,000 credits, you buy the 80,000 bucket and use three quarters of it. That waste is the hidden cost of granular pricing, and at small volumes it is bigger than the discount.

n8n's cloud tiers are the opposite trade. Starter is 2,500 executions for $24, Pro is 10,000 for $60, and 50,000 is $144. You pay for capacity you probably will not use, and in exchange a fifteen-node workflow costs the same as a two-node one. Above the top tier, n8n's published overage is about two euros per 1,000 extra executions.

Self-hosted n8n has no bucket. The Community Edition is free software under a fair-code licence with unmetered executions, so the marginal cost of a run is nothing and the fixed cost is a server.

## What the self-hosting actually costs

This is where those ratios come from, and where most articles stop being honest.

A 2 vCPU / 4 GB instance is enough for this volume. Hetzner's CPX22 at 2 vCPU and 4 GB is $23.59 a month with its IPv4 address; DigitalOcean's comparable 4 GiB Droplet is $24.00. Hetzner's cheaper cost-optimised CX line was listed as currently unavailable on 2 December 2026, so I am not pricing on it.

That server needs Docker, a reverse proxy with a certificate, a nightly database dump somewhere off the box, and an upgrade every few weeks that occasionally breaks a node. At 50,000 executions a month you also want queue mode, which means Postgres and Redis instead of SQLite and an 8 vCPU / 16 GB box at about $68 a month. I budget two hours a month for all of it, and I have spent four in a bad month.

Eighteen times cheaper, then, is a statement about dollars and not about cost. If your hourly rate is anything normal, the two hours are worth more than the $410 you saved against Zapier, and the calculation flips. The self-hosted case is not really about the money at this volume. It is about owning the execution data, having no per-run ceiling, and being able to run a workflow that takes forty minutes without a vendor timing it out.

## Error handling is the real difference

Pricing is visible and architecture is not, which is backwards, because the architecture is what you live with at 3 a.m.

**Zapier** has Autoreplay, which replays errored runs up to five times on a 5 minute, 30 minute, 1 hour, 3 hour, 6 hour backoff, ending about ten and a half hours after the first failure. It is off by default, it is not on the free plan, and it only touches runs marked errored. Runs that are held, because a connection dropped or a task limit was hit, sit in the history waiting for you. There is no per-step retry policy; you get the account or Zap setting and, on Team and Enterprise, custom error handlers as an extra step.

**Make** is the most complete out of the box. It retries three system error types, rate limits, connection errors and module timeouts, up to eight times over about eight hours, with no configuration at all. For anything else you attach one of five error handlers to a module: Skip, Retry, Resume with a substitute value, Rollback, or Break. The Break handler is the one people use, and its default is three attempts fifteen minutes apart. That is a real per-module policy, drawn on the canvas, which is more than Zapier offers.

**n8n** does nothing by default. A node fails, the workflow stops, and no alert is sent. You then turn on Retry On Fail per node, where Max Tries caps at five and Wait Between Tries caps at 5,000 ms, which is a 25 second window: it absorbs a slow API and nothing else. The real feature is the error workflow: a separate workflow that starts with an Error Trigger node and receives the execution ID, the URL, the message, the stack trace and the last node that ran. You can post that to Slack with a link straight to the failed execution, which is the fastest incident report of the three, once you have built it. You cannot test it by running the parent workflow by hand; you have to break something on purpose to know it works.

The summary, since nobody puts it in a table: Zapier gives you the longest retry window with the least control, Make gives you the best control without custom code, and n8n gives you the best incident payload after the most work.

## What one run costs when the plan is full

The sticker price rewards whichever plan has the smallest bucket. The useful number is the price per run once the plan you are already paying for is full, because that is what the next thousand runs cost.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/n8n-vs-make-vs-zapier-solo-builders-2.png' | relative_url }}" alt="Horizontal bar chart on a log scale of the cost of one workflow run at plan capacity, from 3.47 cents on Zapier and half a cent on Make to a tenth of a cent on self-hosted n8n" width="1600" height="1050" loading="lazy" decoding="async">
  <figcaption><strong>Seventy times cheaper, same workflow.</strong> Zapier's 50,000 task bucket is 12,500 runs at $0.0347 each. Make's 80,000 credits is 16,000 runs at half a cent. Self-hosted n8n on a $23.59 VPS is $0.00047 a run at 50,000 runs, and that is the number the vendor comparisons never put next to each other.</figcaption>
</figure>

## Where each one wins

**Zapier** wins when you do not want to think about it. The app catalogue is the largest, the editor is the most forgiving, and a two-step Zap takes four minutes. If your automation is six Zaps rather than sixty, the $29.99 tier is fine and the price argument is not worth having.

**Make** wins on price for everything between a hundred and about 30,000 runs, and on error handling at every volume. It is the one I would recommend to someone who wants a paid tool and cares about the bill.

**n8n Cloud** wins once workflows are step-heavy and there are a lot of them, because an execution does not count what is inside it. A workflow with fifteen action steps run 4,000 times a month is 60,000 tasks and $433.50 on Zapier, or 4,000 executions and $60 on n8n Cloud.

**Self-hosted n8n** wins when you need data locality, an unusual trigger, a long-running job, or a volume nobody will sell you cheaply. It also wins on cost, at the price of being the person who gets paged.

## Actionable Next Steps

1. Convert your volume before you compare. Count runs, multiply by the number of action steps, and see which bucket you land in.
2. Price the bucket, not the rate. The jump from 50,000 to 100,000 tasks costs $300 a month for one task of headroom.
3. If you are staying managed, keep a cheap runner for the heavy workflows and a hosted tool for the fiddly ones. Nothing obliges you to use one vendor.
4. If you self-host, write the error workflow on day one, then break a node on purpose to prove it fires.
5. Budget the maintenance honestly. Two hours a month is a real cost, and at $410 a month of savings against Zapier it is still usually worth it.

Before you pick a plan:

- [n8n Cloud pricing](https://n8n.io/pricing/) - Starter, Pro and the 50,000 execution tier
- [Make pricing](https://www.make.com/en/pricing) - the credit calculator, which is the only way to price a volume
- [Zapier pricing](https://zapier.com/pricing) - the task buckets, monthly and annual

Plan prices were read from zapier.com, make.com, n8n.io and Hetzner's and DigitalOcean's price pages between 28 November and 16 December 2026, at monthly billing unless marked. Bucket sizes in this market change two or three times a year, so check the live page before you commit to an annual plan.
