---
layout: post
title: "Setting Up a Lean Solo Creator Stack Under $20/Month"
description: "My fixed bill is $13.93 a month, including the domain, the mail and the design tool. What each line buys, what I refuse to pay for, and the exact point where the cheaper stack stops being the better one."
date: 2026-12-30 10:00:00 +0900
categories: ["Tools"]
permalink: /lean-solo-creator-stack-under-20/
image: /assets/img/og-lean-stack.png
hero_image: /assets/img/posts/hero-lean-stack.png
hero_alt: "A monthly bill card listing domain, mail and design software, with a total of thirteen dollars ninety-three against a twenty dollar ceiling"
hero_caption: "The whole fixed stack, itemised. Everything else in the business is billed per sale, not per month."
tags: ["creator-stack", "budget", "github-pages", "gumroad", "newsletter"]
---
My fixed monthly bill, for a blog, a shop and a newsletter that between them run a small business, is $13.93. In January it was $31.40, and nothing about the work got worse when I cut $17.47 out of it. Most of that money was paying for tools I had installed during a motivated weekend and then stopped opening.

This is the stack as it actually stands, with prices from the vendors' own pages in December 2026, and the reasoning for every line. If you are starting from nothing, the first three lines cost $1.93 and you can add the fourth when a client pays for it.

## The whole bill

| Line | Tool | Monthly | What it replaces |
| --- | --- | --- | --- |
| Domain | Cloudflare Registrar, .com | $0.93 | $11.17 a year, renewal included |
| Mail | Zoho Mail Lite, 5 GB | $1.00 | A Google Workspace seat at $6 and up |
| Design | Canva Pro, billed yearly | $12.00 | A freelancer and three stock subscriptions |
| Hosting | GitHub Pages | $0 | A $5 to $9 VPS and its maintenance |
| DNS, CDN, analytics | Cloudflare Free | $0 | A paid CDN and a $9 analytics plan |
| Newsletter | Buttondown Free | $0 | A $29 email platform |
| Writing | Obsidian, local vault | $0 | A $10 notes subscription |
| Video | DaVinci Resolve | $0 | A $300 editor licence |
| Payments | Gumroad | 10% + $0.50 per sale | A merchant account with a monthly fee |
| **Fixed total** | | **$13.93** | About $6 of headroom under $20 |

The last line is the one people misread. Gumroad has no monthly fee, and 10% of a $9 sticker pack is $0.90, which I would rather pay on a sale than $29 a month for the privilege of making none.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/lean-stack-cost-breakdown.png' | relative_url }}" alt="A horizontal bar to a twenty dollar ceiling, filled by a twelve dollar design subscription, one dollar of mail and ninety-three cents of domain, leaving about six dollars of hatched headroom" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>The bill against the ceiling.</strong> Two thirds of the fixed cost is one design subscription, which is the line to renegotiate if the budget ever has to shrink. The hatched part is the reserve I deliberately do not spend on another subscription.</figcaption>
</figure>

## Why each line is on the list

**The domain is the only thing you truly own.** Everything else here can be replaced in an afternoon. A domain keeps links, email and search history attached to you, and $11.17 a year at Cloudflare's at-cost price is close to the floor of what a .com costs anywhere. Do not pay $1 for the first year and $22 forever after; the renewal is the price.

**Mail is $1 because a blog needs an address that is not Gmail.** Zoho Mail Lite is a dollar per user per month, billed annually, with 5 GB of storage and IMAP. Google Workspace starts at $6 and gives you a much better product for that money; I do not need a better product, I need `hello@mydomain` to arrive. The free Zoho plan covers five users on one domain but no IMAP or ActiveSync, which rules it out the moment you want mail on your phone through a normal client.

**Design is the one line I would defend in an argument.** Canva Pro is $18 a month billed monthly, or $12 billed yearly, and it covers thumbnails, social cards, PDF lead magnets and the images for this blog. The yearly price is the only sane way to buy it: $144 once versus $216 spread over twelve months, for the same product. If you cannot pay yearly, do not pay at all; the free tier plus a local tool covers more than people admit.

**Hosting is free because a static site does not need a server.** GitHub Pages serves the blog from a repository with TLS included, and my only cost is remembering to compress images before I commit them. The trade is that there is no database and no server-side code, which for a blog is a feature.

**The newsletter is free until it is not.** Buttondown charges nothing for the first 100 subscribers, with sending from a custom domain and a hosted archive included. At 101 subscribers it becomes $9 a month, and that $9 does not fit under a $20 ceiling with Canva in it. More on that below, because this is exactly where a lean stack breaks.

**Payments take a cut instead of a fee.** Gumroad charges 10% plus $0.50 per direct sale, plus card processing of 2.9% plus $0.30, and 30% for sales it finds for you. On a $9 sale that is about $2.06 all in, and I keep $6.94. On a $49 template it is $7.12 and I keep $41.88. There is no monthly cost, which means a month with no sales costs nothing.

## The stack, as a system

The point of the stack is not the tools. It is that one piece of work can reach the shop, the newsletter and the blog without being redone three times.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/lean-stack-map.png' | relative_url }}" alt="A diagram of the stack from writing to the shop, showing GitHub Pages, Cloudflare, Zoho Mail, Buttondown and Gumroad, with free lines in grey and paid lines marked with their monthly cost" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Where the money goes, and where it does not.</strong> The paid lines are the two that face a stranger directly: the design a buyer judges in half a second, and the domain on the invoice. Everything behind them is free, and deliberately boring.</figcaption>
</figure>

The workflow that this supports, in one paragraph: I write a post in Obsidian, export the Markdown into the Jekyll repository, generate a hero image and a couple of charts with a Python script, commit, and GitHub Pages publishes it. The same post becomes a Buttondown email by pasting the text into a draft. The artwork made for the post becomes a product on Gumroad when it is good enough, and the shop link goes into the next newsletter. Four tools, one piece of work, no per-tool monthly bill except the design one.

## What I stopped paying for

Every line I cut was rationalised at the time. Here is what the rationale was, and what actually happened.

- **A social scheduler at $15 a month.** I post three times a week at most, which is a manual job of six minutes. The scheduler was saving four of those minutes and costing more than the domain.
- **A stock photo subscription at $12.** I used it for three images in two months, both of which I could have generated or drawn. Revenue per image: zero.
- **An "all-in-one AI" bundle at $20.** It replaced nothing. It added a second place to look for the same output as the local models I already run for free.
- **A lifetime deal at $79.** The product was gone in eleven months, and the "lifetime" was the company's.
- **Cloud storage I was paying for twice.** The laptop sync, the phone backup and the shop's file host were the same 200 GB billed three ways.

The pattern is not "subscriptions are bad". It is that each tool felt small on its own, and the total was a day's revenue. Adding them up once a quarter is the whole discipline.

## Where the $20 ceiling actually breaks

Two things push a stack past $20, and both are good problems:

**The newsletter passes 100 subscribers.** Buttondown becomes $9. With Canva yearly, the bill becomes $22.93 and the ceiling is gone. Three honest options:

1. Drop Canva to monthly and pay it only in months you design something. Unstable, but if design is seasonal it works.
2. Move design to the free tier plus Figma or Inkscape, and keep the newsletter. For a blog that earns from products rather than from visual identity, this is the right cut.
3. Accept $23 and stop pretending the ceiling is $20. The ceiling is a discipline, not a religion, and a newsletter with 101 subscribers is worth more than $9 a month.

**You start selling video or courses.** Storage and delivery stop being free at meaningful scale, and no amount of cleverness replaces a real host. That is the moment to spend, because the cost is attached to revenue rather than to hope.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/lean-stack-tiers.png' | relative_url }}" alt="Three stacked tiers of the stack: a two dollar start with domain and mail, a fourteen dollar standard adding design, and a twenty-three dollar growth tier adding a paid newsletter" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>Three tiers, in the order I would build them.</strong> The first tier is enough to publish. The second is enough to sell. The third only makes sense once an audience exists, and it is the only one that crosses the twenty dollar line.</figcaption>
</figure>

## The annual-versus-monthly arithmetic

One table explains most of the waste in a creator budget:

| Tool | Monthly | Yearly | Difference |
| --- | --- | --- | --- |
| Canva Pro | $18 a month, $216 a year | $12 a month, $144 a year | $72 saved |
| Zoho Mail Lite | not offered monthly | $1 a month, $12 a year | $0, but no monthly option exists |
| Buttondown | $9 a month | $90 a year, two months free | $18 saved |
| Domain | n/a | $11.17 a year | The only way it is sold |

Paying yearly on the two tools that allow it saves $90 a year, which is more than half of the entire fixed bill. The catch is commitment: only pay yearly for something you have already used monthly for three months. Paying yearly to save money on a tool you abandon in week two is how a "cheap" stack becomes an expensive one.

## The checklist before you add a subscription

- [ ] Does this line make money, or protect something that makes money?
- [ ] Can the free tier or a local program do 80% of it?
- [ ] Have I used it for a month before committing to a year?
- [ ] What does the renewal cost, not the first payment?
- [ ] Which existing line does this replace? If none, wait a week.
- [ ] Is the whole bill still under the ceiling I set, in the worst month?

That last question is the one that keeps the stack lean. A budget that only works in a good month is not a budget; it is a hope with a spreadsheet attached.

