---
layout: post
title: "How to Build a $0 Automated Gumroad + GitHub Pages + Notion Creator Analytics Stack"
description: "Gumroad Ping to a free Cloudflare Worker, sale read-back through GET /v2/sales/:id, rows upserted into a Notion data source, UTM tags on GitHub Pages: conversion rate and SKU ROI at $0 fixed cost."
date: 2027-02-02 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /gumroad-github-pages-notion-creator-analytics-stack/
image: /assets/img/og-gumroad-github-pages-notion-creator-analytics-stack.png
hero_image: /assets/img/posts/hero-gumroad-github-pages-notion-creator-analytics-stack.png
hero_alt: "Three cards: GitHub Pages UTM layer at $0 fixed monthly cost, Gumroad Ping plus Sales API at 1,500 requests per minute per token, and a Notion data source with 5,000 free blocks on a new single-member workspace"
hero_caption: "One static blog, one free Worker and one Notion data source: the sale record comes back from Gumroad with its UTM tags attached, and the ROI table computes itself."
tags: ["gumroad", "notion", "github-pages", "analytics", "utm", "webhook", "api", "automation"]
---
Two earlier articles built the shop and the shipping dock: [Zero-Cost Creator Stack]({{ '/zero-cost-creator-stack-github-pages-gumroad/' | relative_url }}) laid out the GitHub Pages plus Gumroad storefront and its fees, and [the Obsidian plus Python plus Gumroad pipeline]({{ '/obsidian-python-gumroad-automated-product-pipeline/' | relative_url }}) shipped a download in five HTTP calls. Neither answers the question that arrives the morning after the first sale: where did that buyer come from, which article paid for itself, and which kit earns its keep?

Gumroad already knows most of the answer. Each sale carries a price, a fee, a referrer, a country and, if the link was tagged, five UTM fields. The problem is the join: the record lives behind a webhook that fires once and is gone, and the page that produced the click is a static file on GitHub Pages with no server logs. This stack closes the loop for $0 a month in fixed cost: a few lines of JavaScript on the blog, a free Cloudflare Worker that catches Gumroad's Ping, a read-back of the sale from the Sales API, and a Notion data source whose formulas compute conversion rate and SKU ROI. Fee arithmetic is in [Selling Your First Digital Kit on Gumroad]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }}), so the fee here is just a field from the API.

## Quick verdict

| Layer | What it does | Free allowance | The catch |
| --- | --- | --- | --- |
| GitHub Pages + inline JS | Tags the three Gumroad links with utm_* values and fires a click beacon | 1 GB site, 100 GB a month soft, 10 builds an hour | No server logs; UTM capture is client-side only |
| Gumroad Ping | Real-time POST on every sale and refund | Included with the store | At least once, no ordering, retries stop after an hour |
| Cloudflare Worker | Verifies the signature, acks, reads the sale, upserts Notion | 100,000 requests a day, 10 ms CPU each, 50 subrequests | KV free tier is 1,000 writes a day |
| Gumroad Sales API | The source of truth: one sale object with utm_* fields | 1,500 requests a minute per token | 100 sales a page, cursor with page_key, scope view_sales |
| Notion API | Rows in two data sources: Sales and Campaigns | 180 requests a minute on non-Business plans | Free workspace block limit; 2026-12-01 title-only queries |
| Cloudflare Web Analytics | Page views and visits for the blog | Free, cookie-less beacon | 10 sites when the domain is not proxied by Cloudflare |
| Scheduled walk (GitHub Actions or a local cron) | Nightly reconcile and product snapshots | Free on public repositories | Runs outside the Worker's 10 ms CPU budget |

The shape is one direction of travel: a reader lands on an article, the script tags the Gumroad link, Gumroad stores the tags on the sale, the Ping wakes the Worker, the Worker reads the sale back and writes one Notion row. A nightly job walks the Sales API again for anything the Ping dropped. Nothing here costs a fixed penny.

## Step 1: UTM tags on a static blog

GitHub Pages serves HTML files and cannot run anything on the server, so the browser is the only place to tag outbound links. That works because every kit link goes to one of three Gumroad permalinks. The script below runs on a post page, finds every anchor carrying a data-kit attribute, adds the campaign parameters and sends a fire-and-forget beacon to the Worker for click counts.

```javascript
// post template, after the article body
const params = new URLSearchParams(location.search);
const inbound = { source: params.get("utm_source") || "direct",
                  medium: params.get("utm_medium") || "none" };
const slug = document.body.dataset.slug; // set in the layout

document.querySelectorAll("a[data-kit]").forEach((a) => {
  const url = new URL(a.href);
  url.searchParams.set("utm_source", "actilab");
  url.searchParams.set("utm_medium", "article");
  url.searchParams.set("utm_campaign", slug);
  url.searchParams.set("utm_content", a.dataset.kit);
  a.href = url.toString();
  a.addEventListener("click", () => {
    navigator.sendBeacon("/analytics/c", JSON.stringify({
      kit: a.dataset.kit, campaign: slug, inbound: inbound }));
  });
});
```

Two facts from Gumroad's documentation make this work. Unique URL parameters added to any Gumroad product URL come back in the Ping's `url_params` dictionary. And the Sale object from the Sales API has dedicated fields `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` and `utm_content`, each omitted when the purchase was not driven by a UTM link. With `utm_source=actilab` and `utm_campaign` set to the post slug, a sale answers "which article"; `utm_content` is the kit permalink, so it answers "which SKU". The article's own inbound parameters are used only by the click beacon; page views come from the free Cloudflare Web Analytics beacon, which stores nothing in the browser.

One rule for the links: keep the three canonical Gumroad URLs as the base and let JavaScript decorate them. The post source still contains the plain destinations, and a reader with JavaScript off still reaches the product.

## Step 2: What the Ping delivers, and what it does not

The Ping is configured in Gumroad's settings as a URL. Each delivery is an HTTP POST with an `application/x-www-form-urlencoded` body; any 2xx response counts as acknowledged and the response body is not read. The details that decide your Worker design are all in Gumroad's Ping page:

- **At least once, no ordering.** The same Ping can arrive twice, and a refund Ping can arrive before the sale Ping it refers to. Deduplicate on `sale_id` together with `resource_name`, not on `sale_id` alone, because a refund carries the same `sale_id` as the sale it reverses.
- **Five seconds to answer.** A failed delivery is retried after 1 minute, 3 minutes, 10 minutes and 1 hour, then stops. Only 499, 500, 502, 503 and 504 are retried; any other non-2xx response, a connection error or a timeout is not.
- **The signature is off by default.** Turn it on and every Ping carries `X-Gumroad-Signature: t=1751472000,v1=...`, where `v1` is the hex HMAC-SHA256 of the timestamp, a period and the request body exactly as it arrived. Sign the raw bytes, not a re-encoded copy; a retried Ping gets a new timestamp and therefore a new signature.

The useful body fields are `sale_id`, `resource_name` (`sale` or `refund`), `sale_timestamp`, `product_id`, `product_permalink`, `product_name`, `price` and `gumroad_fee` in USD cents, `currency`, `quantity`, `url_params`, `referrer`, `ip_country`, `refunded`, `discover_fee_charged`, `offer_code`, `test` and `retry_count` on retries. The Ping carries no guarantee: deliveries can be dropped once retries run out, and the payload is whatever was true at that moment. So treat it as a trigger: take `sale_id`, read the sale back through `GET /v2/sales/:id`, and reconcile periodically.

## Step 3: The Worker

Cloudflare's free Workers plan allows 100,000 requests a day, 10 milliseconds of CPU per invocation and 50 subrequests; time spent waiting on `fetch()` does not count toward CPU. That budget is enough for the whole pipeline if the handler does one thing before answering: verify and deduplicate. The sale read-back and the Notion write happen after the response, in `waitUntil`.

```javascript
const SCHEME = "https";
const GUMROAD_API = "api.gumroad.com";
const NOTION_API = "api.notion.com";

export default {
  async fetch(request, env, ctx) {
    if (new URL(request.url).pathname !== "/gumroad/ping") return new Response("not found", { status: 404 });
    const raw = await request.text();
    const header = request.headers.get("X-Gumroad-Signature") || "";
    const parts = Object.fromEntries(header.split(",").map((p) => p.split("=").slice(0, 2)));
    const ts = Number(parts.t || 0);
    if (!ts || Math.abs(Date.now() / 1000 - ts) > 300) return new Response("stale", { status: 400 });
    const key = await crypto.subtle.importKey("raw", new TextEncoder().encode(env.PING_SECRET),
      { name: "HMAC", hash: "SHA-256" }, false, ["verify"]);
    const sig = Uint8Array.from((parts.v1 || "").match(/.{2}/g) || [], (h) => parseInt(h, 16));
    const msg = new TextEncoder().encode(ts + "." + raw);
    if (!(await crypto.subtle.verify("HMAC", key, sig, msg))) return new Response("bad signature", { status: 400 });

    const form = new URLSearchParams(raw);
    if (form.get("test") === "true") return new Response("ok", { status: 200 });
    const seen = "evt:" + form.get("sale_id") + ":" + form.get("resource_name");
    if (await env.KV.get(seen)) return new Response("ok", { status: 200 });   // duplicate
    ctx.waitUntil(env.KV.put(seen, "1", { expirationTtl: 604800 }));

    ctx.waitUntil(handle(form.get("sale_id"), form.get("resource_name"), env));
    return new Response("ok", { status: 200 });
  },
};
```

The `handle()` function is plain. It fetches the sale with the access token in an Authorization header (scope `view_sales` is enough), builds a row from the fields it trusts and upserts into a Notion data source. Notion has no native upsert by external key, so the pattern is query then write: `POST /v1/data_sources/{data_source_id}/query` with a filter on the "Sale ID" property, then `PATCH /v1/pages/{page_id}` if a row came back, or `POST /v1/pages` with the parent `{"type": "data_source_id", "data_source_id": "..."}` if it did not. Two headers are mandatory: `Authorization: Bearer ...` and `Notion-Version: 2026-12-01`. The 2025-09-03 data-source model moves the query path to `/v1/data_sources`; `GET /v1/databases/{id}` lists the data sources under a database when you need the id.

For a refund Ping, `resource_name` is `refund` and `sale_id` is the original sale, so the same upsert finds the row and flips its Status to refunded. Because a refund can arrive first, the row is created from the read-back if it does not exist and the later sale Ping updates it. The local harness in `analytics/stack_test.py` runs this logic on synthetic deliveries: 1,007 deliveries produced 960 unique events (900 sales, 60 refunds), 40 duplicate deliveries were dropped, 2 tampered bodies failed the HMAC check, 2 stale timestamps were rejected, 3 test Pings were filtered, and the order-independent upsert ended with 900 rows, 60 refunded and 840 paid, grossing $10,752.00 with $2,058.63 of fees and $8,693.37 net. Signature check, dedupe and normalisation took 0.025 milliseconds per delivery in pure Python, so the Worker's 10 ms CPU allowance is not the constraint.

## Step 4: The Notion data model

Two data sources carry the analytics, and a third keeps the long-run history if the block limit bites.

**Sales** holds one row per sale. Sale ID is the title; Date, Product (select: the three kit permalinks), Price USD, Gumroad fee USD, Net USD (Price minus fee), UTM source, UTM campaign, UTM content, Referrer, Country, Status (paid, partial or refunded), Discover fee, Offer code and Test flag complete the row. Deliberately absent: the buyer's email and name. The read-back returns them; they are not needed for attribution and they are the one piece of the payload that is personal data.

**Campaigns** holds one row per campaign (the article slug) or per SKU. Its properties are Campaign (title), Kit (select), Cost USD, Clicks (from the click beacon), Sales (a relation to Sales or a rollup), Net USD, Conversion % (Sales divided by Clicks, guarded for zero), ROAS (Net divided by Cost) and ROI percent ((Net minus Cost) divided by Cost). When Cost is zero, show "organic" instead of dividing by zero. Notion formulas do the rest; the only inputs from outside are clicks and cost.

**Daily** is one row per day per campaign, upserted by the nightly job. It is not needed at 100 sales a year; it is the escape hatch from the free plan's block limit. One page per sale means one block per sale, and a single-member Free workspace created on or after 23 November 2026 has 5,000 lifetime blocks (1,000 with two or more members; older single-member workspaces have none). Notion's REST API enforces the limit: block-creating writes fail with HTTP 403, code `restricted_resource` and `additional_data.block_limit`; deleting blocks does not restore capacity. So a fast-selling store keeps per-sale rows for the current year and rolls older history into Daily rows or an archive in the repository.

One 2026-12-01 API change is a ready-made silent bug. From that version, Search and Query a data source return only the title property unless you pass `filter_properties`. The nightly rollup must list the properties it computes with, for example `filter_properties=title&filter_properties=Net USD&filter_properties=Campaign`, or it will see blank rows and write zeros.

## Step 5: The nightly reconcile

The Worker catches what the Ping delivers; the nightly walk catches what it missed (a dropped Ping, a deployment error, a Notion 429 that outlived its retries). It runs outside Cloudflare as a scheduled GitHub Actions job on the blog's repository, and it only reads:

1. `GET /v2/sales` with `after` and `before` in `YYYY-MM-DD` form. The response holds up to 100 sales per page and a `next_page_key`; pass it back as `page_key` until it is absent. The old `page` parameter is deprecated; the cursor is the supported path.
2. Upsert each sale into Sales exactly as the Worker does, and copy `refunded`, `partially_refunded`, `chargedback` and `disputed` into Status instead of ignoring them.
3. `GET /v2/products/{id}` returns `sales_count` and `sales_usd_cents` with the `view_sales` scope; store that snapshot next to the Daily rows so all-time totals survive the block limit.
4. Update Campaigns: clicks from the beacon, sales and net summed from Sales, conversion and ROI computed.

The Sales API's limit is 1,500 requests a minute per access token, with a 429 and `Retry-After` above it; at 100 sales a page, 10,000 sales a month is 100 list calls. The limit to respect is Notion's: 180 requests a minute on non-Business plans, about 3 a second (600 a minute on Business and Enterprise), and on a 429 or 529 wait the `Retry-After` seconds instead of inventing a backoff.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gumroad-github-pages-notion-creator-analytics-stack-1.png' | relative_url }}" alt="Six-box pipeline diagram: a GitHub Pages post tags the Gumroad link with UTM values and a click beacon; Gumroad checkout stores the tags and sends a Ping; a Cloudflare Worker verifies the HMAC signature, deduplicates and answers before reading the sale; the Sales API returns price, gumroad_fee, utm fields and refund state; a Notion upsert queries then patches or creates the row; a nightly reconcile walks the Sales API again. Bottom strip: 100,000 requests a day, 1,500 requests a minute per token, 100 sales a page, $0 fixed cost, 1,000 to 5,000 Notion free blocks" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>One sale, six steps, one free Worker.</strong> GitHub Pages cannot run code on the server and Notion has no webhook of its own, so the Worker answers Gumroad's Ping first and does the sale read-back and the Notion write afterwards. The nightly walk is the safety net for a Ping that was dropped after its retries.</figcaption>
</figure>

## Step 6: The numbers that decide where the next hour goes

With the rows in place, four measures cover almost every question a one-person store asks.

- **Conversion rate** = sales divided by clicks for a campaign. Clicks come from the beacon or from the article's visits in Cloudflare Web Analytics. The two differ: one reader may click two kits, so report both click-through and visit-to-sale.
- **Net revenue** = price minus `gumroad_fee` from the sale object. Do not recompute the fee from the list price: a discount code or a Discover sale changes it, and the API already knows. As a sanity check, the direct-sale rule is 10 percent plus $0.50 to Gumroad and 2.9 percent plus $0.30 to the card processor, so a $12 kit keeps $9.65, a $9 kit keeps $7.04 and an $18 bundle keeps $14.88 ([the full fee table]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }})).
- **ROAS** = net revenue divided by campaign cost; **ROI** = (net minus cost) divided by cost. For an organic newsletter or a free social post the cost is zero and ROI is undefined; rank those by net per click instead.
- **Payback per SKU** = campaign cost divided by net per sale. A $120 sponsorship of a $12 kit must sell 13 copies to break even: five copies return $48.25 and lose $71.75; two return $19.30 and lose $100.70.

The synthetic run shows the shape of a finished Campaigns table: an x-post campaign at 4,000 clicks and 210 sales converts at 5.25 percent, nets $2,175.95 and returns $0.54 per click; against $120 of cost that is ROAS 18.13 and ROI 1,713 percent. A search campaign at 3,000 clicks and $60 turns $0.72 per click into ROAS 36.22. The newsletter at 6,000 clicks converts at 3.50 percent and $0.36 per click with no cost; direct visitors at 10.50 percent and $1.09 per click. These are synthetic numbers, not a forecast: with UTM fields on every sale and a cost column, a campaign either earns its line or it does not.

## What breaks, and what it costs

The fixed bill is $0: GitHub Pages for the blog, Cloudflare Workers and KV for the webhook, Notion Free for the tables, Cloudflare Web Analytics for page views. The only cost is Gumroad's per-sale fee, which exists whether or not anyone measures it.

The traps:

- **Test Pings count.** The Ping page has a test button and your own purchases carry `test=true`; filter them or the dashboard lies about revenue.
- **Retries are narrow.** Only 499, 500, 502, 503 and 504 are retried. A 400 from your own Worker because of a clock skew is not. That is the case for the nightly walk.
- **Signature on raw bytes.** Re-encoding the parsed form and re-signing it changes the bytes and breaks the HMAC. Verify first, parse second.
- **Notion title-only default.** On 2026-12-01, a query without `filter_properties` returns only the title; rollups and formulas read as empty.
- **The block limit is a plan limit, not a rate limit.** A 403 with `restricted_resource` will not fix itself on retry. Check `additional_data.block_limit`, then move old rows to Daily or upgrade.
- **Worker CPU and KV.** 10 ms is plenty for HMAC and parsing, not for a loop over Notion rows: one sale per invocation. The free KV tier allows 1,000 writes a day, enough for one dedupe key per event, not for an analytics database.
- **Token scope and privacy.** The Gumroad token needs `view_sales` to read sales. Store country, UTM fields, product and money; leave buyer email out of Notion.

## Actionable Next Steps

1. Tag the links first: add the data-kit attributes and the script to the post layout, buy your own product once from a tagged link, and confirm `utm_source`, `utm_campaign` and `utm_content` arrive in `GET /v2/sales/:id`.
2. Create two Notion data sources (Sales and Campaigns), share them with the integration, and read their ids with `GET /v1/databases/{id}`.
3. Deploy the Worker with `PING_SECRET`, a Gumroad `view_sales` token, the Notion token and the Sales data source id as environment variables; turn on Ping signing and paste the Worker's Ping URL.
4. Run `python3 analytics/stack_test.py` before changing the Worker; it covers duplicates, tampered bodies, stale timestamps, refunds before sales and the campaign arithmetic on 1,007 deliveries.
5. Add the nightly walk and write down your block budget: 5,000 sale rows on a new single-member Free workspace, 1,000 with a second member.

Before you build:

- [Zero-Cost Creator Stack]({{ '/zero-cost-creator-stack-github-pages-gumroad/' | relative_url }})
- [The $0/Month Automated Product Pipeline]({{ '/obsidian-python-gumroad-automated-product-pipeline/' | relative_url }})
- [Selling Your First Digital Kit on Gumroad in 2026]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }})
- [Free Static Blog Setup with GitHub Pages + Custom Domain]({{ '/free-static-blog-github-pages-custom-domain/' | relative_url }})
- [Lean Solo Creator Stack Under $20/Month]({{ '/lean-solo-creator-stack-under-20/' | relative_url }})
- [n8n vs Make vs Zapier for Solo Builders]({{ '/n8n-vs-make-vs-zapier-solo-builders/' | relative_url }})

Sources read 19 December 2026. Gumroad Ping page and API docs (delivery rules, retries, signature header, parameter table, utm_* and referrer fields, 429 and Retry-After, page_key cursor, 100 sales per page, view_sales scope); antiwork/gumroad sales controller and pulls 9195 and 9202; Notion API docs (data sources since 2025-09-03, 2026-12-01 upgrade guide, request limits, workspace block limits, restricted_resource 403); Cloudflare Workers limits and the free KV allowance; Cloudflare Web Analytics docs. Local test: analytics/stack_test.py and analytics/stack_test_output.txt.

<p class="callout"><strong>The kits this desk sells around the $0 storefront:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> is the notes vault where prompts, product notes and the campaign log live; the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the product the pipeline was first run on; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> packages both (saves $3).</p>
