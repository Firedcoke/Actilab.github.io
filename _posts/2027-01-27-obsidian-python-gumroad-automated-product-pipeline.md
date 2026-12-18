---
layout: post
title: "How to Run a $0/Month Automated Digital Product Pipeline (Obsidian + Python + Gumroad)"
description: "One Obsidian note as the manifest, two stdlib Python scripts as the gate, and 5 Gumroad API calls per release: a $0 fixed-cost pipeline from local build to shipped download."
date: 2027-01-27 10:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /obsidian-python-gumroad-automated-product-pipeline/
image: /assets/img/og-obsidian-python-gumroad-automated-product-pipeline.png
hero_image: /assets/img/posts/hero-obsidian-python-gumroad-automated-product-pipeline.png
hero_alt: "Three cards: one Obsidian product note as the source of truth, 8 gate checks in 0.040 seconds on a 35-file 99,035-byte test ZIP, and 5 HTTP calls to ship one release to Gumroad"
hero_caption: "One vault, two Python scripts and one API token: the build is deterministic, the gate exits 1 or 0, and Gumroad only sees a file after both pass."
tags: ["obsidian", "python", "gumroad", "automation", "digital-products", "pipeline", "bases", "api"]
---
A digital product is not finished when the art is finished. It is finished when one command can rebuild the download from the source files, a second can prove the ZIP is whole and clean, and a third can put it on the store without anyone retyping a version number into a form. Most solo sellers do that last part by hand: export a ZIP, rename it, drop it on the listing page, edit the description in another tab, and hope they remember which file went up last month. That is three places for the truth to drift and forty minutes of attention every release.

This pipeline removes the drift and keeps the fixed cost at $0. The source of truth is one Obsidian note per product. Two Python scripts, standard library only, read that note, build a deterministic ZIP with a SHA-256 manifest, and refuse to pass anything that fails eight checks. One small script then makes five HTTP calls to the Gumroad API v2 and records the release back in the note. Nothing runs on a server, and the only fee is the per-sale cut Gumroad takes when someone buys, the arithmetic in [Zero-Cost Creator Stack]({{ '/zero-cost-creator-stack-github-pages-gumroad/' | relative_url }}).

What changed in 2026 is that both halves finally have a documented machine interface. Obsidian shipped its own command line tool in 1.12 (February 2026) and a public 1.15.1 by November. Gumroad documented product create and update and a presigned multi-part upload flow in April 2026, and shipped an official CLI that reached v0.20261212.0 on 12 December 2026.

## Quick verdict

| Stage | Tool | Cost | What it does | What goes wrong without it |
| --- | --- | --- | --- | --- |
| Source of truth | one Obsidian note, `type: product` | $0 | version, price, files, status, Gumroad id | listing says 1.1 while the ZIP is 1.2 |
| Query | Obsidian CLI 1.12+ or a Python front-matter reader | $0 | shows the product board, reads properties | another copy-pasted checklist |
| Build | Python 3.10+ standard library | $0 | deterministic ZIP + sidecar manifest | rebuilt ZIP differs every time |
| Gate | Python, 8 checks, exit 1 or 0 | $0 | stops a broken or leaking ZIP | support mail, refund, exposed token |
| Ship | Gumroad API v2 or Gumroad CLI | $0 fixed | presign, upload, complete, attach, verify | manual upload and silent mismatch |
| Record | release line and SHA-256 back in the note | $0 | reproducibility | "which file did I send?" |

The design rule is one owner per fact. Obsidian owns the product definition and the history. Python owns the build and the gate. Gumroad owns the file, the checkout, the tax and the receipt. None of the three writes a fact it does not own.

## Step 1: one product note is the manifest

Every product is a Markdown note in the vault, for example `Products/pose-kit-demo/pose-kit-demo.md`. Its YAML front matter is the contract the scripts read:

```yaml
---
type: product
id: pose-kit-demo
title: Pose Kit Demo
version: 1.2.0
price: 12
currency: usd
status: ready
source: Products/pose-kit-demo/src
include: [README.md, LICENSE.txt, CHANGELOG.md, scripts, templates]
exclude: [__pycache__, "*.pyc", .DS_Store]
last_shipped_version: 1.1.0
last_shipped_sha256: 24f7c0856516254925fa8c130e524a527f92c1a31901848f4a71105d4b001910
gumroad_product_id: <product id from Gumroad>
gumroad_file_url: <canonical file url from /files/complete>
tags: [product]
---
```

Five of these properties do the heavy lifting. `version` is a plain `x.y.z` string and must be newer than `last_shipped_version` before the gate will pass. `status` moves through `idea`, `building`, `ready`, `shipped` and `retired`; only `ready` builds. `include` lists files, folders and globs that go into the ZIP; `exclude` removes caches and editor debris. `last_shipped_version` and `last_shipped_sha256` are written back after a release, so the note itself answers "what is on the store right now".

In Obsidian this note is also a card on a board. Properties became first-class in 1.11 (January 2026) and Bases, the built-in database view, reads them without a community plugin: add a table or the kanban view from 1.14 (October 2026), filter `type is product` and group by `status`. The daily driver stays inside Obsidian; the scripts only need the plain-text front matter.

If you want a machine-readable list of products, use the official Obsidian CLI. It arrived in 1.12.0 (early access 10 February 2026, public with 1.12.4 on 27 February) and became a native binary in 1.12.7:

```bash
obsidian base:query format=json                   # rows from the active .base file
obsidian properties file="pose-kit-demo" format=json
obsidian property:set file="pose-kit-demo" name=status value=shipped
```

One warning: the Obsidian CLI drives a running instance of the app and is not headless; if the app is closed, your first command launches it. That is why the build and gate read the vault folder directly with Python. The vault is Markdown files first, and a release script should run on a headless box or a cron job where no window can open.

## Step 2: build a deterministic ZIP with the standard library

The build script is deliberately boring. It parses the front matter, checks the properties, expands the include list against the source folder, removes excluded entries, then writes a ZIP in sorted order with a fixed timestamp and a fixed permission mode. Fixed timestamp matters: run the same build twice and the SHA-256 is identical, so "did anything change?" is a hash comparison instead of a file date.

```python
import fnmatch, hashlib, io, json, pathlib, zipfile

FIXED = (2020, 1, 1, 0, 0, 0)

def build(props, out_dir):
    src = pathlib.Path(props["source"])
    files = []
    for entry in props["include"]:
        target = src / entry
        found = list(src.glob(entry)) if any(c in entry for c in "*?[") else [target]
        for m in found:
            files.extend(p for p in (m.rglob("*") if m.is_dir() else [m]) if p.is_file())
    files = sorted({p.relative_to(src).as_posix(): p for p in files}.items())
    keep = [(rel, p) for rel, p in files
            if not any(fnmatch.fnmatch(rel, x) or fnmatch.fnmatch(p.name, x)
                       for x in props.get("exclude", []))]
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, "w", zipfile.ZIP_DEFLATED, compresslevel=9) as z:
        for rel, p in keep:
            info = zipfile.ZipInfo(rel, date_time=FIXED)
            info.external_attr = 0o644 << 16
            info.compress_type = zipfile.ZIP_DEFLATED
            z.writestr(info, p.read_bytes(), compresslevel=9)
    data = buf.getvalue()
    name = "%s-v%s" % (props["id"], props["version"])
    pathlib.Path(out_dir).mkdir(parents=True, exist_ok=True)
    (pathlib.Path(out_dir) / (name + ".zip")).write_bytes(data)
    manifest = {"id": props["id"], "version": props["version"], "zip": name + ".zip",
                "bytes": len(data), "sha256": hashlib.sha256(data).hexdigest(),
                "file_count": len(keep), "files": [rel for rel, _ in keep]}
    (pathlib.Path(out_dir) / (name + ".json")).write_text(json.dumps(manifest, indent=2))
    return manifest
```

Run against the demo product for this article, the build produced `pose-kit-demo-v1.2.0.zip` with 35 files and 99,035 bytes in 0.048 seconds on Python 3.12, and wrote a sidecar manifest with the SHA-256. Two runs produced the same hash. The script refuses to build at all if `status` is not `ready` or `review`, or if the version equals `last_shipped_version`, which is the first guard against re-uploading the file that is already on sale. (The note as written above has `last_shipped_sha256` equal to a real hash of this demo build; your own note starts empty.)

## Step 3: the gate is eight checks and an exit code

The build proves the ZIP exists. The gate proves it is safe to ship. It prints one PASS or FAIL line per check and exits 1 if any check fails, so a shell chain (`build && check && ship`) stops without a special flag. These are the eight checks in the script:

| # | Check | What it looks for | Why it exists |
| --- | --- | --- | --- |
| 1 | props | required properties present, `status: ready`, price a positive integer, currency usd, version x.y.z | an empty property becomes a broken listing |
| 2 | version | note version newer than last shipped and equal to the ZIP filename | the skin of every accidental rollback |
| 3 | manifest | sidecar JSON exists, id and version match the note, file count is a number | the manifest is the receipt the checksum hangs on |
| 4 | zip | `zipfile.testzip()` returns None, no absolute paths, no `..`, no `__MACOSX`, `.DS_Store` or `__pycache__` | a hidden `.DS_Store` looks unprofessional; `..` is a path hazard |
| 5 | contents | every ZIP member is inside the include list, nothing matches exclude, count equals the manifest | catches a stale file left in the source folder |
| 6 | secrets | text members scanned for Gumroad tokens, GitHub tokens, `sk-` keys, private key headers | one pasted token in a README is an account loss |
| 7 | size | ZIP at most 50 MB, no single member over 20 MB | a download that fails is a refund request |
| 8 | checksum | SHA-256 of the ZIP equals the manifest, byte length equals the manifest | the file changed after it was built or while moving |

A negative test is the whole point. Adding a line with `access_token=abcdef1234567890abcdef` to the demo README and rebuilding produced `FAIL  secrets  hits=['README.md:gumroad token']` and exit code 1, with the other seven checks passing. On the clean demo build, all eight passed in 0.040 seconds. Those timings are from one desktop running Python 3.12 on 19 December 2026; they will not be faster on a laptop from 2019, but they will still be under a tenth of a second for a product of this size.

The gate is also the right place to enforce house style that the store does not enforce. If you write product documentation in the vault, you can reject non-ASCII punctuation in listing text, line endings other than `\n`, or a forbidden license file name. It is your build, not a compliance department; add a ninth check when a real mistake happens and never remove one without a reason.

## Step 4: ship in five HTTP calls

Gumroad's API v2 is plain form-encoded REST with a token as the `access_token` parameter. You get a personal token in Settings, Advanced, by creating an application and pressing Generate access token; it does not expire until revoked. An application created in the dashboard is granted the full public scope set (including `edit_products`, `view_sales` and `edit_sales`) with no scope picker, so treat the token like the account password and keep it in an environment variable such as `GUMROAD_ACCESS_TOKEN`, never in the vault or the repo.

For a release, the script makes exactly five calls:

1. `POST /v2/files/presign` with `filename` and `file_size`. The response returns `upload_id`, `key`, a canonical `file_url` and one presigned URL per 100 MB part (up to 20 GB; each part URL expires after 900 seconds).
2. `PUT` the bytes of each part to its presigned URL and capture the `ETag` header.
3. `POST /v2/files/complete` with `upload_id`, `key` and the part numbers and ETags; the response returns the canonical `file_url`. Do not retry this call: the `upload_id` works once, and if the response is lost you start a fresh upload. A failed upload is cancelled with `POST /v2/files/abort`; repeat it while `status` is `accepted` and stop at `already_gone`.
4. `PUT /v2/products/:id` with `files[][url]` set to the canonical `file_url`. This is a full replacement: any existing file omitted from a `files` array is deleted, so sending only the new URL replaces the old download, which is what a one-file product wants. Save the canonical `file_url` in your note; `GET /v2/products/:id` returns a time-limited signed URL and cannot recover it.
5. `GET /v2/products/:id` to verify the listing's file size equals the ZIP you built.

For a first-time product the order differs slightly: create it as a draft with `POST /v2/products` (`native_type=digital`, `name`, `price` in cents, `draft=true`), run the five calls as an update, then publish with `PUT /v2/products/:id/enable`. Covers and the square thumbnail are separate endpoints (`/covers`, `/thumbnail`). Gumroad saves a product as a draft with a `warning` if publishing is blocked, for example an unconfirmed email or no payout method; connecting that payout method in the dashboard is the one step a script cannot finish alone.

Rate limits are generous for a release script and tight for a catalogue build. Gumroad throttles `PUT` and `PATCH` on `/v2/products/:id` at 30 requests a minute per IP and separately per token, backing off to 150 requests over 9 hours for the per-IP rule. `POST /v2/products` allows 10 a minute per IP, backing off to 50 over 9 hours, and the account cap of 10 or 100 product creations a day is the real limit.

If you would rather not write HTTP at all, the official Gumroad CLI collapses the four upload steps into one command and prints the canonical URL:

```bash
gumroad auth login                       # OAuth device flow, or set GUMROAD_ACCESS_TOKEN
gumroad files upload ./dist/pose-kit-demo-v1.2.0.zip --json --no-input
gumroad products update <product_id> --file ./dist/pose-kit-demo-v1.2.0.zip --json --no-input
```

The CLI reached v0.20261212.0 on 12 December 2026 and installs with Homebrew (`brew install antiwork/cli/gumroad`), the shell installer, Go, or a Windows ZIP. One caution from its documentation: `gumroad products update --file` appends a new file embed to the product's Content page and leaves prior embeds intact, so it adds a download rather than overwriting the existing one. The old file-surgery flags (`--replace-files`, `--keep-file`, `--remove-file`) were removed from the CLI in June 2026; for a one-file product whose download must be replaced, use the API's `PUT /v2/products/:id` with a `files` array (a full replacement, call 4 above) or restructure the page with `gumroad products content get/set`.

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/obsidian-python-gumroad-automated-product-pipeline-1.png' | relative_url }}" alt="Six-box pipeline diagram: one Obsidian product note, a Python build producing a deterministic ZIP and SHA-256 manifest, an 8-check gate, Gumroad files presign to PUT part to complete, product attach with a full files replacement, and verify plus record. A cost strip shows $0 a month, 5 HTTP calls per release, 8 gate checks, 30 PUT requests a minute per IP, 150 requests per 9 hours and 10 product creates a minute" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>From one note to five calls.</strong> The note is the manifest, the build is deterministic, the gate exits 1 or 0, and Gumroad sees three calls to upload a file and two to attach and verify it. The release line and hash go back into the same note.</figcaption>
</figure>

## Step 5: record the release in the note

The last step is the one most pipelines skip and the first one you want after a bad week. After a verified release, append a line to the note body and update two properties:

```markdown
## Releases

- 2026-12-19  v1.2.0  pose-kit-demo-v1.2.0.zip  99,035 bytes  sha256 24f7c085...10d4b
```

Then set `last_shipped_version: 1.2.0` and `last_shipped_sha256` to the manifest hash. That one habit turns "I think the store has last week's file" into a fact you can check. The note is plain Markdown, so `git diff` in the vault shows every release, and the next build refuses to reuse the same version.

That is also where the Obsidian CLI is at its best: `obsidian property:set` can update status after a release from a terminal, and `obsidian base:query` can list every product in `ready` state for a Monday review. Keep the CLI for the human side and the Python scripts on files for the unattended side.

## What $0 does not buy

**A scheduler.** The operating system has one: Task Scheduler on Windows, a systemd user timer or cron on Linux and macOS. A nightly `build && check` costs nothing; `ship --apply` should stay manual or run only after the gate's exit code is checked, because publishing is a promise to customers.

**A secrets manager.** The Gumroad token is a full-account credential: keep it in one environment variable or your OS keychain, never in a synced vault or the product source folder (check 6 of the gate exists for that). If it leaks, revoke the application in Gumroad's advanced settings; pressing Generate access token again does not rotate an existing token.

**A publishing API that skips the dashboard once.** Gumroad will not publish for an account with no payout method or an unconfirmed email; the API returns a draft with a warning. That is a one-time human step, not a monthly cost.

**A storefront, SEO or tax advice.** The static site architecture, fee table and funnel are separate articles ([Zero-Cost Creator Stack]({{ '/zero-cost-creator-stack-github-pages-gumroad/' | relative_url }}), [Selling Your First Digital Kit on Gumroad in 2026]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }})). This pipeline starts where those end: the finished file and the listing data.

**An excuse not to test the download.** After the first real release, buy your own product with a 100 percent offer code, download the file, unzip it and run its README. Five HTTP calls prove the size; only a download proves the product.

## Actionable Next Steps

1. Create `Products/<id>/<id>.md` with the properties above and put the build sources in `<id>/src`. Set `status: building` until the gate passes.
2. Save the two scripts, `build_product.py` and `check_product.py`, in the vault's `scripts` folder. Run the demo build and confirm the hash is the same on two consecutive runs.
3. Write the gate list in the order in the table; add the secret scan before your first release, because a token in a README is the failure that cannot be undone by a refund.
4. Store the Gumroad token in `GUMROAD_ACCESS_TOKEN`, keep the shipping script in dry-run by default, and only pass `--apply` after `check_product.py` exits 0.
5. After each release, write the version, byte count and SHA-256 into the note and update `last_shipped_version`. Next month's version bump depends on it.

Before you start:

- [Zero-Cost Creator Stack: GitHub Pages + Gumroad Digital Storefront Architecture]({{ '/zero-cost-creator-stack-github-pages-gumroad/' | relative_url }})
- [Obsidian Prompt & Failure Tracking Workflow to Cut Local AI Re-runs]({{ '/obsidian-prompt-failure-tracking-reruns/' | relative_url }})
- [Selling Your First Digital Kit on Gumroad in 2026: What a $9, $12 and $18 Download Actually Nets You]({{ '/gumroad-digital-kit-pricing-2026/' | relative_url }})
- [24 drawings in, two store specs out: the sticker pipeline we actually use]({{ '/sticker-pipeline-24-drawings-two-store-specs/' | relative_url }})
- [One model library, two apps: the Obsidian vault that remembers every prompt]({{ '/creator-vault-shared-models-obsidian-prompts/' | relative_url }})
- [Minimalist Obsidian Vault Setup for Solo Creators (No Plugin Bloat)]({{ '/minimalist-obsidian-vault-solo-creators/' | relative_url }})
- [Automated Daily Backup & Sync for Obsidian Without Paying Monthly Fees]({{ '/automated-daily-backup-obsidian-free/' | relative_url }})
- [Turning Rough Notes into Publish-Ready Blog Posts: My Markdown Workflow]({{ '/rough-notes-to-blog-posts-markdown-workflow/' | relative_url }})

Obsidian facts (1.11 January 2026; 1.12 CLI February 2026, public 1.12.4 on 27 February, native binary from 1.12.7; 1.14 kanban on 5 October 2026; 1.15 public on 2 November 2026; 1.15.1 public on 12 November 2026; 1.16.1 early access on 9 December 2026) come from the Obsidian changelog and Sebastien Dubois's Obsidian CLI guide (updated October 2026). Gumroad API facts (product create and update, the presigned upload with 100 MB parts, 20 GB maximum and 900-second URLs, one-shot complete, abort states, `files` full replacement, enable and disable, cover and thumbnail endpoints, the warning on blocked publish) come from gumroad.com/api read on 19 December 2026 and the antiwork/gumroad commits of April 2026. Rate limits: the April 2026 rate-limiting commit and GumKit's analysis of the deployed throttles (27 July 2026). Token behaviour and scopes: Gumroad help article 280 and GumKit's token guide (June 2026). Gumroad CLI: antiwork/gumroad-cli and its skill file at v0.20261212.0 (12 December 2026). The 35-file, 99,035-byte demo build ran on 19 December 2026 on one desktop with Python 3.12; a second run gave the same SHA-256 and the token negative test failed the gate.

<p class="callout"><strong>The vault and the product this pipeline was built around:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault, $9</a> is the vault structure and note templates the product notes extend; the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline, $12</a> is the worked example of a kit built, gated and shipped this way; the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle, $18</a> packages both (saves $3).</p>
