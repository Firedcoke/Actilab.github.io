---
layout: post
title: "Automated Daily Backup & Sync for Obsidian Without Paying Monthly Fees"
description: "Hourly git commits, a nightly verified mirror to an external SSD and a weekly encrypted push to a free cloud bucket. The three scripts, the cron lines, and a quarterly restore drill that found the failure nobody expects."
date: 2026-12-25 09:00:00 +0900
categories: ["Workflows"]
permalink: /automated-daily-backup-obsidian-free/
image: /assets/img/og-obsidian-backup-free.png
hero_image: /assets/img/posts/hero-backup.png
hero_caption: "One vault, three destinations, no subscription in the loop."
hero_alt: "A vault folder branching into a git repository, an external SSD and a cloud bucket with their schedules"
tags: ["obsidian", "backup", "git", "rsync", "automation"]
---
On 2026-11-30 I ran a restore drill and it failed. Not the backup: the restore. Two images in two notes pointed at an attachments folder I had excluded from the mirror a year earlier, and the notes opened perfectly without them, which is exactly the kind of failure that stays hidden until you need the file.

The backup had been running every night for fourteen months. I had read the log. I had never once opened the restored copy and looked at it.

This is the setup that came out of that afternoon: three copies, three intervals, no monthly fee, and a drill scheduled in the calendar.

## Three copies, three job descriptions

The rule I work to is the old 3-2-1: three copies, two kinds of media, one off site. The point is not redundancy for its own sake. The point is that no single event takes out two copies at once.

**The git repo** is the history. It lives on a remote host, it holds every version of every text file since 2025, and it is the copy I restore from when a note is deleted or corrupted. It costs nothing at my size and it earns its keep three or four times a year.

**The external SSD** is the copy that leaves the house and also the fast one. It holds the whole vault including images, mirrored every night, and it is what I would grab if the laptop died. It lives on a shelf, not on the desk, so a spilled coffee is one failure, not two.

**The encrypted cloud bucket** is the copy that survives the house. A free-tier bucket holds the compressed weekly archive with client-side encryption. Its job is the fire, the theft, the flood. It is slow and annoying to restore from, which is fine, because it is the copy I hope never to touch.

## The schedule

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/backup-schedule.png' | relative_url }}" alt="Three timeline lanes for hourly git commits, a nightly SSD mirror at 03:10 and a weekly encrypted cloud push at Sunday 04:00, above a matrix of failures and what each copy can restore" width="1600" height="980" loading="lazy" decoding="async">
  <figcaption><strong>One day, three intervals.</strong> The lanes share a 24-hour axis so the ordering is visible: the cloud push runs two hours after the mirror, so it uploads a copy that has already been verified locally. The matrix below is the part that matters: for each way it breaks, which copy has the answer.</figcaption>
</figure>

The intervals are chosen against failure types, not against paranoia:

- **Hourly for text.** A commit costs under a second on 4,000 notes, so the worst case for a text mistake is one hour. This is the interval that actually gets used.
- **Nightly for the whole vault.** Images, PDFs and the `.obsidian` config only change when I am working on them, and a full mirror takes about 40 seconds. Running it at 03:10 means it never overlaps with me.
- **Weekly for offsite.** Pushing 240 MB to a free bucket takes eleven minutes on my connection. Weekly is the frequency that keeps the restore time bearable and the bandwidth polite.

A note on the ordering: the cloud job reads from the SSD, not from the vault. That way it only ever uploads something that has already passed the mirror's checks.

## The scripts

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/backup-script.png' | relative_url }}" alt="A crontab with three entries, a dark log excerpt, and an annotated shell script that mirrors the vault with rsync and verifies a known file at the destination" width="1600" height="1000" loading="lazy" decoding="async">
  <figcaption><strong>The whole system in three jobs.</strong> The crontab is three lines and the mirror script is nineteen. The annotations are the two decisions that survived every rewrite: stop on the first error, and verify something known at the destination rather than trusting the exit code.</figcaption>
</figure>

The crontab:

```
0  *  *  *  *   ~/bin/vault-commit.sh
10 3  *  *  *   ~/bin/vault-mirror.sh
0  4  *  *  0   ~/bin/vault-cloud.sh
```

`MAILTO=""` is set, deliberately. A cron job that emails on failure on a laptop that is asleep half the time produces a mailbox full of noise, and noise is how you stop reading logs.

The mirror script is eighteen lines:

```bash
#!/usr/bin/env bash
set -euo pipefail

VAULT="$HOME/vault"
LOG="$HOME/logs/vault.log"
exec >> "$LOG" 2>&1
echo "== $(date -Is) mirror start"

rsync -a --delete \
  --exclude '.obsidian/workspace*' \
  --exclude '.trash/' \
  "$VAULT/" "/media/ssd/vault/"

test -f "/media/ssd/vault/10-notes/README.md" \
  || { echo "mirror incomplete"; exit 1; }
dest=$(df --output=avail /media/ssd | tail -1)
[ "$dest" -gt 2000000 ] || echo "warn: low space"
echo "== $(date -Is) mirror ok"
```

Three things in there are worth copying:

**`set -euo pipefail`.** Without it, a failed `cd` or an unset variable lets the script continue and mirror the wrong thing. This is the single line that turns a script into a backup.

**The `test -f` check.** rsync returns zero for a surprising number of partial transfers. Checking that a known file exists at the destination is crude and it has caught two failures in fourteen months, both of them an unmounted drive.

**`--delete` with git behind it.** The mirror really mirrors, so a deletion on the laptop propagates to the SSD. That is what you want from a mirror, and it is only safe because the repo holds the history. A mirror without version history is a second place to lose the same file.

The commit script is shorter: `git add -A`, `git commit -m "auto $(date +%F-%H%M)"` with `|| true` so an empty commit is not an error, then `push`. Two additions worth making: `git config gc.auto 0` and a monthly `git gc --auto` if the repo passes 500 MB, and a `.gitignore` that excludes `.obsidian/workspace.json`, which churns on every focus change and doubles the commit count.

## The phone is the part that breaks

The desktop side is easy. The phone is where a backup system meets reality, because a phone edits files while the laptop is asleep, and two devices editing one note is how you get a file called `backup-plan (conflicted copy 2026-11-04).md`.

My setup: Syncthing between the phone and the laptop for `10-notes` and `00-inbox` only, never the whole vault. It syncs when both are on the same network, so most of the time there is no conflict at all. The two conflicts I have had were both my own doing, writing the same note on both devices within an hour.

The rule that ended them: **capture on the phone, edit on the laptop.** The inbox is for quick notes; anything longer waits until I am at a keyboard. It sounds restrictive and it has cost me nothing.

## The drill is the backup

<figure class="figure-wide">
  <img src="{{ '/assets/img/posts/restore-drill.png' | relative_url }}" alt="A six step restore drill table with times and results, one failure marked as fixed, and a scorecard with total time and worst case loss" width="1600" height="880" loading="lazy" decoding="async">
  <figcaption><strong>Eighteen minutes, once a quarter.</strong> Six steps in the same order every time, timed, on a machine that is not the one with the vault on it. Step 3 is the one that found the excluded attachments folder; the drill was not testing the backup so much as testing the instructions for using it.</figcaption>
</figure>

The drill, as it runs now:

1. Clone the repo into `/tmp` on a different machine. This proves the offsite copy is complete.
2. Open the clone, count the notes. 1,842 of 1,842.
3. Open twenty random notes and check that images and links resolve. This is where it failed.
4. Restore a file deleted nine days ago from git history.
5. Mount the SSD snapshot and open three notes from it.
6. Pull two files from the bucket and decrypt them.

Total time on 2026-11-30: eighteen minutes. One failure, two files repaired, and one change to the exclude list. That is a good result, and it only looks good because the drill ran before the emergency.

What the failure taught me: the exclude list is the most dangerous file in the system. Every entry in it is a decision to not back something up, made once, that never expires. Mine now has four entries, each with a comment saying why, and the drill checks a note that uses an attachment from each excluded path.

```
.obsidian/workspace*   # cursor position, churns constantly
.trash/                # the app's own bin, not a backup target
.DS_Store              # macOS metadata
node_modules/          # a build folder that leaked into the vault once
```

## What this costs

An external SSD, which I already owned. A free remote git repository, which is 240 MB after two years of commits. A free cloud bucket with 15 GB, of which the encrypted weekly archive uses 1.1 GB. And about two hours a year on the drill and the log.

The trade against Obsidian Sync at $4 a month is not really about money: Sync gives you version history and a conflict-free multi-device experience that this setup approximates but does not equal. What this does give you is a copy that does not depend on any vendor's account staying in good standing, and a restore path you have tested yourself.

## Set it up in twenty minutes

1. `git init` in the vault, add the `.gitignore`, commit, push to a private repo.
2. Write the commit script, put it on the hourly cron, wait an hour, check the log.
3. Point the mirror at an external drive, run it once by hand, then open three notes from the copy.
4. Add the cloud job last, with `rclone crypt`. If the bucket is not encrypted, it is not offsite, it is public.
5. Put the drill in the calendar for the last Sunday of February, May, August and November.

The backup that matters is not the one that runs. It is the one you have watched put a deleted note back. Everything above is just scaffolding around that twenty-minute test.

<p class="callout"><strong>The backup habit, already wired into a vault:</strong> the <a href="https://wingzz.gumroad.com/l/creator-vault">Local AI &amp; Obsidian Creator Vault ($9)</a> includes the daily backup snippet, the vault template it protects, the eight prompt fields and the two scripts that keep one model library shared between ComfyUI and InvokeAI. It does not include a sync service or any models, so the restore drill is still yours to run. Add the <a href="https://wingzz.gumroad.com/l/sticker-pipeline">AI Sticker &amp; Emoticon Production Pipeline ($12)</a> for the sticker build scripts, or take both as the <a href="https://wingzz.gumroad.com/l/creator-complete-bundle">ActiLab Creator Complete Bundle for $18</a>.</p>
