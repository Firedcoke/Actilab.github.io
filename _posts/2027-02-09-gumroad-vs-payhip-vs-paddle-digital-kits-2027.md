---
layout: post
title: "Gumroad vs Payhip vs Paddle in 2027: Net Payout & Fee Math for $9-$19 Digital Kits"
description: "Gumroad takes 10 percent plus 50 cents, Payhip 5 percent on its free plan, Paddle 5 percent plus 50 cents as a merchant of record. For a Korean solo creator selling a $9-$19 kit, here is what reaches the bank: $9.65 vs $10.25 vs $10.90 on a $12 sale, and why a $15 monthly wire changes the winner."
date: 2027-02-09 10:00:00 +0900
categories: ["Tools"]
permalink: /gumroad-vs-payhip-vs-paddle-digital-kits-2027/
image: /assets/img/og-gumroad-vs-payhip-vs-paddle.png
hero_image: /assets/img/posts/hero-gumroad-vs-payhip-vs-paddle.png
hero_alt: "Three cards comparing what a $12 digital kit leaves after fees on Gumroad ($9.65), Payhip with PayPal Korea ($10.25) and Paddle ($10.90 before the monthly wire)"
hero_caption: "One $12 kit, three checkouts, and a Korean bank account at the end of each."
tags: ["gumroad", "payhip", "paddle", "digital-products", "fees", "korea", "creators"]
---
Going into 2027, a one-person studio in Korea can put a $9, $12 or $18 digital kit behind three different checkouts in an afternoon: Gumroad, Payhip or Paddle. All three take a card, deliver a file and send an English receipt. They do not leave the same amount in a Korean bank account, and the gap is wider than the difference between 5 percent and 10 percent, because fixed fees, the merchant-of-record question and the payout rail all land on the same small price.

I sell two kits, one at $12 and one at $9, plus an $18 bundle that contains both. For this piece I pulled the published rates for all three platforms, PayPal Korea's merchant schedule and the Korean payout rules on 19 December 2026, then ran them across a $9-$19 price ladder. Every figure below is arithmetic on those published rates. Rates change; the links at the bottom are the pages to re-check on the day you pick a checkout.

## Quick verdict

One $12 kit, sold to a buyer outside Korea, one unit, priced in US dollars.

| | Gumroad | Payhip (Free plan + PayPal Korea) | Paddle |
| --- | --- | --- | --- |
| Published platform fee | 10% + $0.50 | 5% on Free Forever | 5% + $0.50, all-in |
| Card and processing fee | 2.9% + $0.30, listed separately | PayPal Korea 4.4% + $0.30 | included |
| Tax collection | merchant of record, worldwide | EU/UK VAT, US and Canada sales tax only | merchant of record, worldwide |
| Net from a $12 sale | $9.65 | $10.25 | $10.90 |
| Payout to Korea | KRW bank, Wednesday, min KRW 40,000 | lands in PayPal; you withdraw USD to KRW | USD wire, monthly, $15 SWIFT |
| Fixed cost that bites small sellers | none per payout | 3% conversion at PayPal | $15 per wire, $100 minimum payout |

The Payhip $10.25 is after its 5 percent, PayPal Korea's 4.4 percent + $0.30 on an international commercial payment, and a 3 percent conversion when the USD balance becomes KRW. It is before PayPal's KRW 1,500 withdrawal fee that applies to withdrawals under KRW 150,000. The Paddle $10.90 is before the $15 SWIFT wire and before the bank's own USD-to-KRW spread.

**The one-line version:** at very low volume, Payhip through PayPal leaves the most on each $12 sale, Gumroad keeps the next-largest amount and does the tax filing, and Paddle costs the most until the $15 monthly wire is divided across about 23 sales. Above roughly 23 sales of a $12 kit a month, Paddle flips to first place.

## What each platform actually charges

### Gumroad: two percentages, two fixed cents

On a direct sale (a buyer who comes through your profile, a link or your own site), Gumroad's help page lists its own charge as 10 percent plus $0.50 for each transaction. The same page says card processing is **not** included: that is another 2.9 percent + $0.30. PayPal payments carry PayPal's own fees as well.

Three variations matter at kit prices:

- A sale through the **Gumroad Discover marketplace** (a buyer who found you while browsing gumroad.com) is a flat 30 percent, which includes processing.
- Once your paid sales in a calendar month reach **$20,000**, new direct sales that month are 5 percent + $0.50 instead of 10 percent + $0.50. It resets on the 1st, the $0.50 stays, and Discover stays at 30 percent. A small kit store will not see this line.
- If a buyer is refunded, Gumroad gives back its own share of that refunded amount; the card processor's share is not returned, so that part stays a cost.

Gumroad has been the merchant of record since 1 January 2025: it calculates, collects and remits sales tax and VAT itself, so the price on your page is your price.

For a direct card sale the arithmetic collapses to **price x 0.871 - $0.80**. Applied to the price ladder:

| Price | Gumroad fees | You keep | Share kept |
| --- | --- | --- | --- |
| $9 | $1.96 | $7.04 | 78.2% |
| $12 | $2.35 | $9.65 | 80.4% |
| $15 | $2.74 | $12.26 | 81.7% |
| $18 | $3.12 | $14.88 | 82.7% |
| $19 | $3.25 | $15.75 | 82.9% |

### Payhip: a platform fee, then your own processor

Payhip has three plans and no feature difference between them: **Free Forever** at $0 a month with a 5 percent transaction fee, **Plus** at $29 a month with 2 percent, and **Pro** at $99 a month with no Payhip transaction fee. PayPal and Stripe still charge their standard rates on top, on every plan. Payhip's help centre says the 5 percent is charged on the pre-VAT product price when tax is included in the displayed price.

The Korean complication is the processor. Payhip asks which gateways are available in your business location. Stripe's own global availability page does **not** list South Korea (checked 12 December 2026; the list covers 40-plus countries and includes Japan, Singapore and Hong Kong, but not Korea). For a Korean seller, that leaves PayPal. Payhip's PayPal help article notes that sellers in countries that are not on its personal-or-business list need a **business PayPal account**, so check that before you build the store.

PayPal Korea's published merchant fees (last updated 28 May 2026) charge **4.40 percent + a fixed fee** for international commercial payments received from outside Korea: the USD fixed fee is $0.30. When a USD balance is converted to KRW for withdrawal, PayPal's "other conversions" rate of **3.00 percent** applies. Withdrawing KRW to a Korean bank account costs nothing above KRW 150,000 and KRW 1,500 below it.

So a Korean Payhip seller keeps, before the withdrawal fee:

**(price x 0.906 - $0.30) x 0.97**

| Price | After Payhip 5% and PayPal | After 3% conversion | Share kept |
| --- | --- | --- | --- |
| $9 | $7.85 | $7.62 | 84.7% |
| $12 | $10.57 | $10.25 | 85.4% |
| $15 | $13.29 | $12.89 | 85.9% |
| $18 | $16.01 | $15.53 | 86.3% |
| $19 | $16.91 | $16.41 | 86.4% |

For comparison only, because a Korean resident cannot open a Stripe account directly: with Stripe's 2.9 percent + $0.30 instead of PayPal Korea, Payhip would keep $7.69 on $9, $10.45 on $12 and $15.98 on $18. A US LLC with a US bank account is the usual way people reach that column, and that is a company and tax decision well beyond a checkout choice.

Payhip is **not** a merchant of record. Payments go straight to your PayPal or Stripe account, and refunds and chargebacks happen there too. On tax, Payhip acts as your reseller for digital EU and UK VAT (on by default, remitted quarterly), as a marketplace facilitator for US sales tax, and as a digital platform operator for Canadian sales tax since 1 July 2026. For buyers anywhere else (Japan, Australia, Switzerland and so on) you configure the tax and report and pay it yourself; Payhip supplies a monthly report. Payhip charges no payout minimum and holds no balance: the money is in PayPal when the sale clears.

### Paddle: the all-in merchant of record

Paddle's pay-as-you-go price is **5 percent + $0.50 per Checkout transaction**, all-inclusive: payment processing, global sales tax and VAT collection and remittance, fraud screening and buyer payment support are part of it. There is no monthly fee, setup fee or migration fee. Paddle also pays out monthly: a balance above your threshold (minimum $100) becomes a payout on the 1st of the month and is sent by the 15th; you cannot withdraw on demand.

Three cautions separate Paddle from the other two:

1. **Products under $10 are outside the published rate.** Paddle's pricing FAQ tells sellers with products under $10 to contact the company for bespoke pricing. The $9 row in the tables here assumes the standard rate only to keep the ladder comparable; a $9 kit needs a quote first.
2. **Paddle is built for software businesses** (B2B SaaS, consumer software, games). Its acceptable-use policy bans physical goods and services that are not tied to a software offering. Its pages describe e-books, courses, software licences, plugins, audio and other downloadable files; templates are not named, so a template-only kit depends on account review.
3. **There is no KRW payout.** Paddle's payout currencies are AUD, GBP, CAD, CNY, CZK, DKK, EUR, HUF, PLN, ZAR, SEK, CHF and USD. A Korean bank receives a USD wire. When the payout currency differs from your bank's local currency, Paddle sends it by SWIFT for $15 (or EUR/GBP 15), deducted before the invoice; Paddle charges no other payout fee, and your bank then converts USD to KRW at its own rate. Choosing a payout currency different from your Balance Currency can add a conversion margin of up to 1.5 percent.

Paddle is a merchant of record worldwide, so VAT and sales tax are handled for every buyer it accepts. Its seller list works by exclusion: anywhere except the published unsupported countries, and South Korea is not on that exclusion list.

Paddle's per-sale arithmetic is **price x 0.95 - $0.50**, before the wire:

| Price | Paddle fee (standard rate) | You keep | Share kept |
| --- | --- | --- | --- |
| $9 (bespoke pricing required) | $0.95 | $8.05 | 89.4% |
| $12 | $1.10 | $10.90 | 90.8% |
| $15 | $1.25 | $13.75 | 91.7% |
| $18 | $1.40 | $16.60 | 92.2% |
| $19 | $1.45 | $17.55 | 92.4% |

## The $9-$19 ladder, side by side

| Price | Gumroad | Payhip + PayPal Korea | Paddle (before wire) | Best per sale |
| --- | --- | --- | --- | --- |
| $9 | $7.04 (78.2%) | $7.62 (84.7%) | $8.05 (89.4%) | Paddle, but needs a bespoke quote |
| $12 | $9.65 (80.4%) | $10.25 (85.4%) | $10.90 (90.8%) | Paddle |
| $15 | $12.26 (81.7%) | $12.89 (85.9%) | $13.75 (91.7%) | Paddle |
| $18 | $14.88 (82.7%) | $15.53 (86.3%) | $16.60 (92.2%) | Paddle |
| $19 | $15.75 (82.9%) | $16.41 (86.4%) | $17.55 (92.4%) | Paddle |

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gumroad-vs-payhip-vs-paddle-1.png' | relative_url }}" alt="Grouped horizontal bar chart of net payout per sale at $9, $12 and $18 for Gumroad, Payhip with PayPal Korea and Paddle, with a second panel listing the fixed payout fees that apply afterwards" width="1700" height="956" loading="lazy" decoding="async">
  <figcaption><strong>Net per sale, before payout fixed costs.</strong> Payhip includes PayPal Korea's 4.4 percent + $0.30 and a 3 percent conversion to KRW. Paddle is shown before the $15 monthly SWIFT wire and the bank's USD-to-KRW spread, which is why the right-hand panel matters as much as the bars.</figcaption>
</figure>

Look at the steps between rows rather than the share percentages. Moving a kit from $9 to $12 adds $2.61 on Gumroad, $2.63 on Payhip and $2.85 on Paddle, because the fixed cents were paid either way. A $9 kit that can honestly become a $12 kit by adding one more file or one worked example is the best fee optimisation available on any of these platforms. The $18 kit is where the fixed cents stop being the story and the tax handling starts being it.

## The Korea column: payout rails and the fixed fees

| | Gumroad | Payhip | Paddle |
| --- | --- | --- | --- |
| Where the money waits | Gumroad balance | your PayPal account | Paddle balance |
| Minimum | $100 standard; KRW 40,000 listed for Korea | none from Payhip; PayPal's rules apply | $100 (adjustable to $100,000) |
| Timing | weekly, monthly or quarterly; sales through the previous Friday (UTC); 7-day hold; Korean bank paid Wednesday; 2-7 business days to land | credited to PayPal at sale; withdrawal manual by default (auto transfer only on PayPal Premier or Business) | balance above threshold on the 1st; sent by the 15th; up to 3 working days |
| Payout fee | none listed for a Korean bank; PayPal payout is 2% | PayPal 3% conversion; KRW 1,500 under KRW 150,000 | $15 SWIFT for USD to a Korean bank; bank FX spread; up to 1.5% margin if payout currency differs from balance currency |

The Gumroad help page lists **KRW 40,000** as Korea's local minimum and describes the local figures as higher than the standard $100. At recent exchange rates KRW 40,000 is well under $100, so the number your own Payouts page shows is the one to trust. Korean bank payouts go out on Wednesdays and take 2-7 business days to arrive. If you choose the PayPal payout instead, it is sent in USD in 1-3 business days on Fridays and costs 2 percent.

The $15 wire is the number that decides Paddle's place. On a $100 payout it is 15 percent of the money. On a $500 payout it is 3 percent. On a $1,000 payout it is 1.5 percent. Paddle does not charge a monthly fee, but for a seller clearing $120 a month it behaves like a $15 monthly plan with a 5 percent + $0.50 rate attached to it.

## The tax question is worth more than the fee gap

The fee tables assume the buyer pays the listed price and the platform remits any VAT or sales tax. That is true on Gumroad and Paddle for buyers worldwide. On Payhip it is true for EU and UK VAT and for US and Canadian sales tax, and you are the tax authority for the rest.

Whether that matters depends on where your buyers are. A sticker kit or a Notion template sold to buyers in the US, Germany, the UK and Canada can sit entirely inside Payhip's four covered regions; a store with buyers in Japan, Australia and Korea has obligations Payhip will help you collect but not report or pay. Remember also that on every one of the three platforms, Korean income tax and any Korean VAT on your business stay yours; a merchant of record does not file Korean returns for you. This is arithmetic and reading, not tax advice.

## Volume decides the winner

The bar chart above ranks platforms per sale. A month is not one sale. Here is the same $12 kit at increasing monthly volume, using the rates above; Paddle's column subtracts the $15 wire once for the month.

| Sales of the $12 kit per month | Gumroad | Payhip + PayPal | Paddle, after $15 wire |
| --- | --- | --- | --- |
| 5 | $48.26 | $51.27 | $39.50 |
| 10 | $96.52 | $102.55 | $94.00 |
| 20 | $193.04 | $205.10 | $203.00 |
| 30 | $289.56 | $307.65 | $312.00 |
| 50 | $482.60 | $512.74 | $530.00 |
| 100 | $965.20 | $1,025.48 | $1,075.00 |

Paddle's advantage over Gumroad is $1.25 per $12 sale, so it takes 12 sales a month to cover the $15 wire. Its advantage over Payhip is $0.65 per sale, so it takes about 23 sales a month to overtake Payhip. On the $18 kit the gaps are $1.72 and $1.07 per sale, and the crossover comes down to about 9 and 14 sales a month. These are before the bank's own spread on Paddle's USD wire.

Payhip has its own volume thresholds, but they are much higher. The Plus plan saves 3 percentage points for $29 a month, so it only pays off above **$967 of monthly sales** (about 81 sales of a $12 kit). The Pro plan saves 5 points over Free for $99 a month, breaking even at **$1,980 a month**; compared with Plus it costs $70 more to save 2 points, which takes **$3,500 a month**. A hobby store at 20 sales a month should stay on the free plan.

## What I would pick at each stage

| Situation | Pick | Reason |
| --- | --- | --- |
| First sales, Korea, willing to register for tax outside EU/UK/US/Canada | Payhip Free + PayPal | $0.60 more than Gumroad on a $12 sale after all per-sale fees and conversion |
| Small volume, want tax handled worldwide | Gumroad | merchant of record; KRW bank payout; no fixed payout cost; $9.65 on $12 |
| Around 25 or more sales a month of a $12 script kit | Paddle | 90.8 percent of the sale; tax handled; only flips after the $15 wire is absorbed |
| A $9 kit | Gumroad or Payhip | Paddle needs a bespoke quote below $10 |
| A pure template or e-book that is not software | Gumroad or Payhip | Paddle's acceptable-use review is written around software businesses |

If I were starting over from zero in Korea today with a single $12 kit, I would open Payhip with PayPal first, because the discount is measurable per sale and the store has no monthly minimum. The moment the kit store sells to buyers in five or six tax regions, I would move the checkout to a merchant of record, and which one depends on whether the volume is above about 20 sales a month: Gumroad below it, Paddle above it.

## Actionable Next Steps

1. Put your own $9, $12 and $18 prices into the three formulas: Gumroad `0.871P - 0.80`, Payhip + PayPal Korea `(0.906P - 0.30) x 0.97`, Paddle `0.95P - 0.50` before the wire.
2. Estimate a realistic monthly unit count before choosing Paddle: its per-sale lead must earn back $15 every month.
3. In Korea, treat Payhip as PayPal-only: open a business PayPal account, budget the 3 percent conversion, and keep withdrawals above KRW 150,000.
4. Check Paddle's acceptable-use review against what your kit actually contains, and get a quote if any product is under $10.
5. Price for the merchant-of-record service if you want zero VAT paperwork: the gap between $9.65 and $10.25 is what you pay for being the seller of record.
6. Keep your Korean tax records whatever you choose; none of these platforms files Korean income tax or VAT for you.

Before you pick a checkout:

- [Gumroad: fees](https://gumroad.com/help/article/66-gumroads-fees) - 10% + $0.50 direct, 2.9% + $0.30 card processed separately, 30% Discover, $20,000 monthly threshold
- [Gumroad: getting paid](https://gumroad.com/help/article/13-getting-paid) - Korea KRW (min 40,000), Wednesday payouts, $100 standard minimum, 2% PayPal payout
- [Payhip: pricing](https://payhip.com/pricing) - Free 5%, Plus $29/mo 2%, Pro $99/mo 0%
- [Payhip: billing and upgrading](https://help.payhip.com/article/102-billing-and-upgrading) - plan fees and cancellation
- [Payhip: connecting Stripe](https://help.payhip.com/article/65-connecting-your-stripe-account) - supported countries list excludes Korea; 2.9% + $0.30 in the US
- [Payhip: connecting PayPal](https://help.payhip.com/article/64-connecting-your-paypal-account) - business account requirement for other countries
- [Payhip: payment issues as a seller](https://help.payhip.com/article/396-resolve-payment-issues-as-a-seller) - no Payhip balance; money lands in the processor
- [Payhip: sales tax and VAT](https://payhip.com/features/vat-taxes) and [digital EU VAT](https://help.payhip.com/article/127-digital-eu-vat) - covered regions and the on-by-default VAT setting
- [PayPal Korea: business seller fees](https://www.paypal.com/kr/business/paypal-business-fees) - 4.40% + fixed fee international, 3% other conversions, KRW withdrawals
- [Stripe: global availability](https://stripe.com/global) - South Korea not listed
- [Paddle: pricing](https://www.paddle.com/pricing) - 5% + $0.50 per Checkout transaction; bespoke pricing under $10
- [Paddle: when and how do I get paid?](https://www.paddle.com/help/manage/get-paid/when-and-how-do-i-get-paid) - monthly, 1st to 15th, $100 minimum
- [Paddle: is there a fee taken for payouts?](https://www.paddle.com/help/manage/get-paid/is-there-a-fee-taken-for-payouts) - $15 SWIFT, up to 1.5% conversion margin
- [Paddle: can I be paid in my local currency?](https://www.paddle.com/help/manage/get-paid/can-i-be-paid-in-my-local-currency) - payout currency list, no KRW
- [Paddle: which countries are supported](https://www.paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle) and [acceptable use policy](https://www.paddle.com/help/start/intro-to-paddle/what-am-i-not-allowed-to-sell-on-paddle) - Korea supported; software-business scope

All rates and rules cited were read from the pages above on 19 December 2026. Card processing is modelled at the 2.9 percent + $0.30 rate Gumroad's help page lists and Payhip's Stripe article quotes for US cards; other cards, currencies and countries can differ. The tables are before income tax and are not tax or legal advice. For the Gumroad-only version of the fee ladder, see [what a $9, $12 and $18 download nets on Gumroad]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }}).

<p class="callout"><strong>The three kits this math was run on:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline</a> is $12, the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault</a> is $9, and both together are the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle at $18</a>. All three are live on Gumroad.</p>
