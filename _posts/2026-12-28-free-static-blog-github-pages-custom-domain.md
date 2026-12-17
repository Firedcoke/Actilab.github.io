---
layout: post
title: "Free Static Blog Setup with GitHub Pages + Custom Domain (Step-by-Step)"
description: "A Jekyll blog on GitHub Pages with your own domain costs one domain renewal a year and nothing else. The whole build, including the DNS records, the HTTPS wait and the five mistakes that cost me an afternoon."
date: 2026-12-28 10:00:00 +0900
categories: ["Tools"]
permalink: /free-static-blog-github-pages-custom-domain/
image: /assets/img/og-gh-pages-domain.png
hero_image: /assets/img/posts/hero-gh-pages-domain.png
hero_alt: "A terminal window with a git push, a DNS record card and a browser address bar showing a custom domain on a padlock"
hero_caption: "Three things have to agree before the padlock appears: the repository, the DNS records, and the certificate."
tags: ["github-pages", "jekyll", "dns", "custom-domain", "static-site"]
---
This site runs on GitHub Pages with a domain that costs $11.17 a year. That is the entire hosting bill: no monthly server, no CDN invoice, no plugin licence. The trade is that you give up a database, server-side code, and the right to be careless about file sizes.

I have set this up four times now, twice for other people, and every time the same three things went wrong in the same order: the URL got doubled by `baseurl`, the DNS records were added in the wrong sequence, and the HTTPS padlock arrived an hour after I started checking for it. This is the version of the instructions that includes those hours.

## What it actually costs

| Line | Cost | Notes |
| --- | --- | --- |
| Domain, .com | $11.17 a year | Cloudflare Registrar sells at the registry price, renewal included |
| TLS certificate | $0 | Issued and renewed by GitHub through Let's Encrypt |
| Hosting | $0 | Public repository, free account |
| Bandwidth and CDN | $0 | Served through GitHub's own edge |
| Total | About $0.93 a month | Plus whatever your time is worth, once |

Cheaper registrars exist on the first year and then charge $20 to $22 on renewal. Read the renewal column, not the promotion, because that is the number you will pay every year from now on.

## The limits nobody puts on the sales page

Before you commit, these are the real constraints of Pages, all of them documented and all of them things people discover at the worst moment:

- **1 GB repository**, and a soft limit of 100 GB of traffic a month. A blog with compressed images will not come close. A blog that commits a 4 MB PNG per post will.
- **10 builds per hour.** Fine for a human, a problem for a script that pushes in a loop.
- **Whitelisted plugins only.** GitHub builds the site for you with its own Jekyll, so any plugin outside the safe list either fails the build or gets silently ignored. Custom Ruby code does not run at all.
- **Public repository on a free account.** Private Pages needs GitHub Pro.
- **No server.** No forms that post to themselves, no PHP, no scheduled jobs beyond the rebuild that a commit triggers.

If any of those is a dealbreaker, the same Jekyll site deploys to Cloudflare Pages or Netlify for free with fewer restrictions. The domain steps below stay the same.

## Step 1: decide what kind of site this is

Two shapes, and the choice changes every path you write afterwards.

**A user site** is named exactly `<username>.github.io`. It is served at the root of your GitHub domain, so `baseurl` stays empty. Use this if the blog is the main thing.

**A project site** is any other repository name and is served under `/<repo>/`. That prefix is your `baseurl`, and every internal link has to include it or the CSS will 404 on the first click.

I run both kinds, and the difference in practice is one line of configuration and about twenty broken links if you get it wrong.

## Step 2: the files that have to exist

A minimal Jekyll site is six paths:

```
_config.yml
index.html
_posts/2026-12-28-first-post.md
_layouts/post.html
_layouts/default.html
assets/css/style.css
```

The `_config.yml` for a project site looks like this:

```yaml
title: My Blog
description: One sentence that will end up in the search result.
url: https://example.com
baseurl: ""            # "/repo-name" for a project site
permalink: /:title/
markdown: kramdown
```

Two habits that save pain later. Keep `url` as the canonical domain with no trailing slash, and never hardcode an absolute link in a post. Use the filter instead:

```liquid
<a href="{{ '/about/' | relative_url }}">About</a>
```

`relative_url` prepends the `baseurl` for you. If you write `/about/` by hand and later move the site to a root domain, every internal link breaks at once and quietly. You find out from a reader, three weeks later.

## Step 3: turn the thing on

Push to `main`, then open **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save. The first build takes about a minute. If nothing happens, look at the **Actions** tab: the `pages build and deployment` workflow tells you the actual error, which is usually a YAML problem on line 3 of a post.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gh-pages-setup-flow.png' | relative_url }}" alt="Six numbered steps from creating the repository to the HTTPS padlock, with the expected waiting time under each step and a marked long wait between the DNS records and the certificate" width="1600" height="940" loading="lazy" decoding="async">
  <figcaption><strong>Six steps, two of them mostly waiting.</strong> The repository and the settings take minutes. The DNS records propagate on someone else's schedule, and the certificate is only issued after GitHub can already see those records, which is why the order matters.</figcaption>
</figure>

## Step 4: the domain, in the right order

This is where people lose the afternoon, and almost always by doing it backwards.

**4a. Add the domain in GitHub first.** Settings → Pages → Custom domain, type `example.com`, save. GitHub writes a `CNAME` file at the root of your branch containing the domain. Doing this first is not cosmetic: if you point DNS at GitHub while the domain is unclaimed in any account, someone else can claim it and serve content on your subdomain.

**4b. Then create the DNS records at your registrar.** For an apex domain, four A records and four AAAA records, all with the same host (`@`):

```
A      @    185.199.108.153
A      @    185.199.109.153
A      @    185.199.110.153
A      @    185.199.111.153

AAAA   @    2606:50c0:8000::153
AAAA   @    2606:50c0:8001::153
AAAA   @    2606:50c0:8002::153
AAAA   @    2606:50c0:8003::153
```

And one CNAME for `www`, pointing at the default Pages domain, **without** the repository name:

```
CNAME  www  yourname.github.io
```

Delete whatever parking record the registrar created for you. Do not use a wildcard `*` record; it turns the whole subdomain tree into a takeover surface even with the domain verified.

**4c. Verify before you wait.** On macOS or Linux, `dig example.com +noall +answer -t A` should print those four addresses. On Windows there is no `dig`, so use PowerShell:

```powershell
Resolve-DnsName example.com -Type A
```

If you see the registrar's parking IPs, you are not waiting on propagation, you are waiting on a record you have not saved yet.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gh-pages-dns-records.png' | relative_url }}" alt="Two record cards side by side: the apex domain with four A records and four AAAA records, and the www subdomain with a single CNAME, plus the commands that verify each one" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>The whole DNS configuration, on one card.</strong> Four addresses for the bare domain because GitHub's edge answers on all four; one CNAME for www because that name is allowed to be an alias. Nothing else is needed, and anything else you add is risk.</figcaption>
</figure>

Propagation is usually five to thirty minutes through a normal registrar and up to 24 hours in the worst case. If you put Cloudflare in front of the domain, set those records to **DNS only** while you set this up; a proxied record hides the real target and can stop the certificate from being issued.

## Step 5: HTTPS, and the wait that makes people give up

Once GitHub sees the records resolving to it, it requests a certificate. That can take minutes and can take a day. The **Enforce HTTPS** checkbox stays greyed out until the certificate exists.

Three things to know:

- Do not toggle the custom domain on and off repeatedly while you wait. Each change restarts the process.
- If it has been more than 24 hours with correct DNS, remove the custom domain, save, re-add it, and wait again. That is the documented reset, and in my experience it works on the second attempt more often than not.
- After the padlock appears, mix one `http://` image into a post and the browser will call the page "not fully secure" while the certificate is perfectly fine. Search your source for `http://` and replace it.

## Step 6: pick one canonical name and stay there

GitHub redirects between the apex and `www` automatically once both are configured, in the direction of whichever you entered in Settings. Pick one, use it in `url:`, and let the other 301. If both serve the full page, you have duplicate content and two sets of analytics.

## Five mistakes, in the order I made them

**The doubled URL.** `baseurl: "/blog"` plus a hardcoded link to `/blog/about/` produces `/blog/blog/about/`. Symptom: stylesheet loads from one path, links from another, and the site looks broken only when you click. Fix: `relative_url` everywhere, and `baseurl` only in `_config.yml`.

**The future-dated post that never appeared.** Jekyll does not publish posts dated in the future. A post dated tomorrow builds tomorrow, not now. For a scheduled publishing queue, that is a feature; when you are testing it is a mystery. Add `future: true` locally, and remember GitHub still builds with your config.

**The CNAME that disappeared.** Building locally and pushing the `_site` folder without the generated `CNAME` file removes the custom domain, and GitHub falls back to `username.github.io`. Keep the file in the repository root and commit it.

**The case-sensitive filename.** Windows does not care that the image is `Hero.PNG` and the post asks for `hero.png`. The Linux build does, and the image 404s only in production. Lowercase every asset name before you commit.

**The underscores.** Folders and files that begin with `_` or `.` are excluded from the build unless Jekyll is the one processing them. If you need to serve a folder with an underscore in its name, add an empty `.nojekyll` file at the root and build the site yourself.

## Previewing before you push

If you have Ruby, this is all you need:

```bash
bundle exec jekyll serve --livereload --drafts
```

If you do not, and installing Ruby on Windows for a blog feels unreasonable, a small Python renderer that reads the same front matter and layouts gets you 95% of the way. That is what I use on the machine where I write: it converts the Markdown, substitutes the include files and lays out the post template, so broken Liquid shows up before a commit instead of in a red X on GitHub.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/gh-pages-file-to-url.png' | relative_url }}" alt="A repository tree on the left mapped to the URLs it produces on the right, showing how the baseurl prefix and the permalink setting shape each address" width="1600" height="900" loading="lazy" decoding="async">
  <figcaption><strong>What each file becomes.</strong> The permalink setting decides the post address, the baseurl sits in front of every internal asset path, and the CNAME file is what tells GitHub which domain to answer for. Three rules, one afternoon.</figcaption>
</figure>

## The checklist

- [ ] Domain registered, renewal price checked, not just the first year
- [ ] Repository created, `_config.yml` has `url` and the correct `baseurl`
- [ ] Pages enabled on `main`, first build green in the Actions tab
- [ ] Custom domain added in GitHub **before** touching DNS
- [ ] Four A records and four AAAA records on the apex, one CNAME for www
- [ ] Parking records deleted, no wildcard record
- [ ] `dig` or `Resolve-DnsName` shows the GitHub addresses
- [ ] Certificate issued, Enforce HTTPS on, no `http://` assets left
- [ ] One canonical hostname, the other 301s to it
- [ ] Every internal link uses `relative_url`
- [ ] Asset filenames lowercase, images compressed
- [ ] A 404 page that actually exists, because default ones are ugly

The whole thing is twenty minutes of work and one renewal a year. What you get for it is a site that cannot be taken down by a billing failure, does not need a plugin update at 2 a.m., and loads as static HTML from an edge cache. For a one-person blog that is the right trade, and it leaves the budget for the things that actually earn: a domain, an email address, and a tool that saves an hour a week.

