# ActiLab

**Practical Guides on Local AI, Creator Workflows & Digital Tools** — the English
blog of ACTIVICTORY, published at <https://firedcoke.github.io/>.

Built as a plain Jekyll site so GitHub Pages builds it natively: push to `main`
and the site is rebuilt. No GitHub Actions workflow, no npm, no plugin outside
the GitHub Pages whitelist (in fact, no plugin at all).

## Structure

```
_config.yml            site title, url, permalink scheme, post defaults
_layouts/              default.html · post.html · page.html
_includes/             head.html (SEO/OG/JSON-LD) · header.html · footer.html
assets/css/style.css   one stylesheet, light + dark, mobile first
index.html             home: hero, category filters, post grid
about.md               who runs this site
privacy-policy.md      cookies, AdSense/Analytics, affiliate disclosure
contact.md             how to reach a human
404.html               not-found page
robots.txt             crawl rules + sitemap pointer
sitemap.xml            generated from site.html_pages + site.posts
feed.xml               Atom feed generated from site.posts
_posts/                one Markdown file per article
```

## Adding a post (the whole workflow)

Create `_posts/YYYY-MM-DD-slug.md`:

```yaml
---
title: "Your Headline in Title Case"
description: "One sentence that works as the meta description (150–160 chars)."
date: 2026-12-20 09:00:00 +0900
categories: ["Local AI", "Tools"]
tags: ["comfyui", "vram"]
---
```

Then `git push`. The post appears on the home page, in `feed.xml` and in
`sitemap.xml` automatically. Categories used by the home page filter are
`Local AI`, `Workflows`, `Tools` — reuse those names so the filter keeps working.

Front matter switches:

- `sitemap: false` — keep a page out of `sitemap.xml`
- `layout: page` — for non-article pages

## Local preview (optional)

```bash
gem install jekyll bundler
bundle exec jekyll serve   # http://127.0.0.1:4000
```

Not required: Pages builds the same files server-side.
