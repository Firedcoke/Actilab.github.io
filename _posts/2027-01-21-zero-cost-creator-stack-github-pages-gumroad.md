---
layout: post
title: "Zero-Cost Creator Stack: GitHub Pages + Gumroad Digital Storefront Architecture"
description: "A blog on GitHub Pages and a Gumroad storefront with $0 fixed cost: the repo layout, the SEO plumbing, the 12.9% + $0.80 fee and the funnel from article to checkout."
date: 2027-01-21 10:00:00 +0900
categories: ["Tools"]
permalink: /zero-cost-creator-stack-github-pages-gumroad/
image: /assets/img/og-zero-cost-creator-stack-github-pages-gumroad.png
hero_image: /assets/img/posts/hero-zero-cost-creator-stack-github-pages-gumroad.png
hero_alt: "Three cards: blog on GitHub Pages at $0 a month with a 1 GB site and 100 GB bandwidth, Gumroad store at $0 a month with 10% + $0.50 per sale, and $9.65 kept on a $12 kit"
hero_caption: "One direction only: content is hosted free, discovery is earned, and checkout happens on Gumroad, where the card and the sales tax live."
tags: ["github-pages", "gumroad", "static-site", "digital-products", "seo", "creator-economy"]
---
This site is a Jekyll blog hosted on GitHub Pages, and the two kits it sells -- a $12 sticker pipeline and a $9 creator vault -- are listings on Gumroad. Between them, the fixed monthly bill is $0. No hosting invoice, no storefront subscription, no TLS certificate, no email tool. A direct card sale costs 12.9% plus 80 cents, and the rest of the stack is free because it is other people's infrastructure doing one job each.

That is the whole idea, and it only works if the two halves are arranged in one direction. This is the architecture: what lives in the repository, what GitHub Pages does for search and sharing, what Gumroad takes responsibility for, and where the reader turns into a buyer.

## Quick verdict

| Layer | What runs it | Fixed cost | What it does | The catch |
| --- | --- | --- | --- | --- |
| Content and page | GitHub Pages, Jekyll build | $0 | Serves every article as static HTML | 1 GB site, 100 GB a month soft, 10 builds an hour |
| Discovery | Search, social cards, Atom feed | $0 | Sends a stranger to the right article | Nothing is guaranteed; the plumbing has to be right |
| Storefront | Gumroad listing | $0 | Price, licence, checkout, file delivery | 12.9% + $0.80 on a direct sale; 30% on Discover |
| Tax and receipt | Gumroad, merchant of record | included | Collects and remits sales tax and VAT | Sales tax is Gumroad's to handle, not yours |
| Payout | Gumroad to bank | $0 | Pays out on your schedule | $100 minimum balance; PayPal payout costs 2% |
| Domain (optional) | Registrar | about $0.93 a month | A name you own | $11.17 a year; a github.io subdomain is $0 |

## The architecture in one direction

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/zero-cost-creator-stack-github-pages-gumroad-1.png' | relative_url }}" alt="Architecture diagram with six boxes: a source repository of posts, layouts, head include, hero and OG images; a GitHub Pages Jekyll build; discovery through search, social cards and Atom feed; an article with a kit call to action; Gumroad checkout as merchant of record with cover, delivery and fees; payout and UTM measurement. A cost strip shows $0 a month, 87.1% minus $0.80 kept, a $12 kit keeping $9.65, a $9 kit keeping $7.04 and 30% on Discover sales" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>Six stages, one direction.</strong> Content is built free, discovery is earned, and checkout happens on Gumroad, where the card and the sales tax live. A visitor can arrive anywhere; they should only ever have to walk left to right.</figcaption>
</figure>

Read the diagram as a rule: every stage has one owner. GitHub Pages owns the page. Search and social own the arrival. Gumroad owns the transaction. The article is the only place where the three meet, and it meets them with one link.

## Layer 1: the repository is the CMS

There is no database and no admin screen. An article is a Markdown file in `_posts/` with a short front matter block; a `git push` to `main` is the publish button.

```
_config.yml              site title, url, baseurl, permalink scheme
_layouts/post.html       hero, prose, tags, read-next, disclosure
_includes/head.html      title, description, canonical, OG, JSON-LD
_posts/YYYY-MM-DD-slug.md
assets/img/posts/hero-slug.png     1600 x 700
assets/img/og-slug.png             1200 x 630
assets/img/posts/slug-1.png        1600 x 1000 chart
assets/css/style.css     one stylesheet, light and dark
index.html               home grid and category filters
sitemap.xml  -  feed.xml  -  robots.txt  -  404.html
```

A post's front matter is the metadata every other stage reads:

```yaml
---
layout: post
title: "The Headline in Title Case"
description: "One sentence, 150 to 160 characters, that works as the search snippet."
date: 2027-01-21 10:00:00 +0900
categories: ["Tools"]
permalink: /my-post-slug/
image: /assets/img/og-my-post-slug.png
hero_image: /assets/img/posts/hero-my-post-slug.png
hero_alt: "What the hero shows, described"
tags: ["gumroad", "static-site"]
---
```

A project site such as this one lives at `firedcoke.github.io/Actilab.github.io/`, so `baseurl` is `/Actilab.github.io` and every internal path goes through Liquid's `relative_url` filter rather than a hardcoded leading slash. The build is GitHub's own Jekyll: no Actions workflow, no npm, no plugin outside the safe list (this site has none). The limits are published: a 1 GB site, a soft 100 GB a month of bandwidth, 10 builds an hour, and a 10-minute deployment timeout. A text-and-PNG blog will not approach any of them if images are compressed; a blog that commits a 4 MB PNG per post will.

Two consequences of the free tier matter for the rest of the architecture. A free account's Pages site must be built from a public repository, so the repository is public and no secret or customer file ever lives in it. And Pages serves static files only: there are no forms that post to themselves, no PHP and no server-side code. That is not a limitation to work around; it is the reason the checkout belongs on someone else's server.

I covered the custom-domain setup, including the DNS records and the HTTPS wait, in a separate step-by-step article.

## Layer 2: the SEO plumbing that costs nothing

An article on a default github.io URL ranks on the same things as an article on a custom domain. What a static site has to supply by hand is the metadata that crawlers and social scrapers read, and it all lives in one include file.

- **Canonical and title.** Each page sets one absolute canonical URL from `page.url`, one `<title>`, and a meta description taken from the front matter.
- **Open Graph and Twitter cards.** The `image:` field points at a 1200 x 630 PNG and the head include prints `og:image`, `og:image:width` and height, `og:type` (article for posts), plus `twitter:card` set to `summary_large_image`. A 1200 x 630 card is what makes a link on social look like an article instead of a bare URL.
- **Structured data.** Every post emits a `BlogPosting` JSON-LD block: headline, description, `datePublished`, author as an organization, the same 1200 x 630 image, the article section and the language.
- **A sitemap and a robots file.** `sitemap.xml` loops over pages and posts and prints `lastmod`; `robots.txt` allows everything and points at the sitemap.
- **An Atom feed.** `feed.xml` is generated from the same loop as the home page, so subscribers and feed readers see new posts without a third-party service.
- **Stable URLs.** The `permalink: /:title/` scheme gives every post a permanent slug, and the 404 page sends a lost visitor back to the index instead of a dead end.
- **Internal links.** Every article ends with four to six links to older articles on the same subject, and the layout adds two "Read next" cards. Internal links are the only ranking signal you control completely.

The pattern behind all of this is the one I use for writing: a note-to-post pipeline with five passes and a front matter generator. The head include only has to read fields the pipeline already filled.

## Layer 3: the storefront is Gumroad, not a cart on Pages

The line that is easiest to miss is in GitHub Pages' own usage limits: the service is not meant to run an online store or an e-commerce site, and it should not be used for sensitive transactions such as card numbers. A content site with links to a product is not that; a checkout built on Pages would be. So the transaction never happens on the blog.

Gumroad is the merchant of record. Since January 2025 it collects and remits sales tax and VAT worldwide, so the price on the listing is the price and the tax line is its problem. A listing carries the price, the file, the licence and the receipt email. Its two images follow Gumroad's published sizes: a cover of at least 1280 x 720 pixels, and an optional square thumbnail of at least 600 x 600 pixels, which is what shows in Discover, libraries and the profile page.

Two blocks on each listing do more work than the description. The first is an honest "what it does not do" paragraph: the sticker pipeline does not generate the art and does not submit to the stores for you; the creator vault includes no model weights. The second is the refund line: a digital download is not refundable once the link is used, and a file that will not download or will not run is fixed or refunded. Those two sentences, written before the first sale, are why the two kits produce almost no support mail.

## Layer 4: the funnel from an article to a checkout

The funnel has three steps, and only one of them is on the blog: visit, click, buy. Everything the architecture can do is to make the click obvious and to measure where it came from.

Put the call to action where the reader has just received the result. In this site's posts that means a kit link inside the body beside the method it describes, a bold callout paragraph at the very end with one or two products, and the source list above it. One product link per article audience is the rule; a post about sticker review sizes should not be selling the model library.

Measurement is a UTM link. Gumroad's link tracking records a unique click on a listing link that carries a query such as `?utm_source=actilab&utm_medium=article&utm_campaign=sticker-batch`, attributes a purchase made within seven days, and shows clicks, sales, revenue and conversion rate per link. If you sell from pages you host yourself, Gumroad also offers a one-line analytics snippet that counts views on the product page without loading its UI.

Here is the arithmetic with no guesses about your traffic. Every number is per 1,000 article visits, at a $12 kit that keeps $9.65:

| Click-through from the article | 5% of product visits buy | 8% buy | 10% buy |
| --- | --- | --- | --- |
| 2% (20 clicks) | 1.0 sale, $9.65 | 1.6 sales, $15.44 | 2.0 sales, $19.30 |
| 3% (30 clicks) | 1.5 sales, $14.48 | 2.4 sales, $23.16 | 3.0 sales, $28.95 |

The formula, not the table, is the useful part: `visits x click-through x conversion x net per sale`. A click-through between 2 and 3 percent and a product-page conversion between 5 and 10 percent are ordinary for a reader who came to solve the problem the kit solves. If a post gets 1,000 visits a month, the difference between the top-left and bottom-right cell is $19.30.

## What $0 actually costs per sale

The fixed cost is $0; the variable cost is not.

| Sale | Fees | You keep | Share kept |
| --- | --- | --- | --- |
| $9 kit, direct card sale | $1.96 | $7.04 | 78.2% |
| $12 kit, direct card sale | $2.35 | $9.65 | 80.4% |
| $12 kit, buyer found on Gumroad Discover | $3.60 (30% flat) | $8.40 | 70.0% |
| $12 kit, direct sale, PayPal payout | $2.35 plus 2% at payout | about $9.46 | 78.8% |
| $18 ActiLab Creator Complete Bundle, direct card sale | $3.12 | $14.88 | 82.7% |

The two kits are also sold together as the ActiLab Creator Complete Bundle at $18 instead of $21, and it is the best-paying line in the table: one checkout, one fixed 80 cents. The direct-sale rule is 10% plus $0.50 to Gumroad and 2.9% plus $0.30 to the card processor, which is the same as keeping 87.1% of the price minus 80 cents. Discover is flat 30% and includes processing; it is fair for a buyer you would never have found and expensive for one you sent there yourself. Once paid sales pass $20,000 in a calendar month, new direct sales drop to 5% plus $0.50; the $0.50 per-sale fee and Discover's 30% stay. Payouts have a $100 minimum balance, and a PayPal payout costs 2%. The full fee arithmetic across price points is in its own article.

## When $0 is the wrong price

A $0 fixed cost is a deliberate trade, not the best answer for everyone.

The default `github.io` address is the first thing you give up. It works for search and it costs nothing, but a custom domain is the difference between a reader remembering your name and remembering a URL with a repository in it; this site pays $11.17 a year, about $0.93 a month, for one. If you add a domain, an email address and a design tool, the honest fixed bill is $13.93 a month, which I wrote up separately.

Gumroad wants its 30% on Discover sales. That is the price of a stranger finding you on gumroad.com; if your articles do the finding, direct links at 12.9% plus 80 cents are the cheaper path.

There is also no email capture on a static site. The receipt email, the Subscribe/Follow on Gumroad and the Atom feed are the list you get without a third tool. If a weekly newsletter is the product, you will pay someone for it, and that is outside this $0 stack.

## Deploy checklist

1. Create the public repository, put `_config.yml` at the root with `url` and the correct `baseurl`, and push to `main`.
2. Turn on Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`; the first build should go green in a minute.
3. Put the metadata in one include: canonical, description, OG 1200 x 630, Twitter card, `BlogPosting` JSON-LD.
4. Add `sitemap.xml`, `feed.xml`, `robots.txt` and a 404 page, and make every internal link go through `relative_url`.
5. List each kit on Gumroad with a 1280 x 720 cover, a 600 x 600 thumbnail, the "what it does not do" line and a refund line.
6. Put one kit link in the article body and one callout at the end, both with a UTM tag, and check seven days later which link converted.

## Actionable Next Steps

1. Write the article that solves one problem completely, then link the kit that finishes the job in the last paragraph.
2. Keep the checkout off GitHub Pages: link out to Gumroad, which is the merchant of record and carries the tax.
3. Add one `include` for the head metadata so every new post is unfurlable and crawlable on the day it is pushed.
4. Tag every product link with `utm_source`, `utm_medium` and `utm_campaign`, and read clicks and conversion in Gumroad's link analytics after a week.
5. Price a $9 or $12 kit against the fee table, and remember that Discover takes 30% if the sale came from there.

Before you build:

- [Free Static Blog Setup with GitHub Pages + Custom Domain (Step-by-Step)]({{ '/free-static-blog-github-pages-custom-domain/' | relative_url }})
- [Setting Up a Lean Solo Creator Stack Under $20/Month]({{ '/lean-solo-creator-stack-under-20/' | relative_url }})
- [Selling Your First Digital Kit on Gumroad in 2026: What a $9, $12 and $18 Download Actually Nets You]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }})
- [24 drawings in, two store specs out: the sticker pipeline we actually use]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }})
- [One model library, two apps: the Obsidian vault that remembers every prompt]({{ '/creator-vault-shared-models-obsidian-prompts/' | relative_url }})
- [How to Price AI Image Commissions in 2026: Sticker Sets, Character Sheets and Batch Work]({{ '/price-ai-image-commissions-2026/' | relative_url }})
- [Turning Rough Notes into Publish-Ready Blog Posts: My Markdown Workflow]({{ '/rough-notes-to-blog-posts-markdown-workflow/' | relative_url }})

Rates and limits were read from the sources on 18 December 2026: Gumroad's help pages on fees, getting paid, affiliates and UTM link tracking, and its guide to cover and thumbnail image sizes; GitHub's Pages usage limits page, including the rule against running an e-commerce site on Pages; the repository's own README and configuration for the file layout. The funnel table is arithmetic from stated click-through and conversion rates, not a measured claim about this site's traffic.

<p class="callout"><strong>The two products in this architecture:</strong> the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> and the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> are the listings this site's funnel was built around, each with a cover, a thumbnail, the FAQ and the refund line described above. Both together are the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> (saves $3), one checkout in the same architecture.</p>
