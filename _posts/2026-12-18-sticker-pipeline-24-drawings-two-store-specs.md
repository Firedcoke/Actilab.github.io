---
layout: post
title: "24 drawings in, two store specs out: the sticker pipeline we actually use"
description: "How our AI sticker and emoticon production pipeline turns 24 drawings into LINE and OGQ-ready files without hand-editing — background cuts that keep a white body white, de-halo for dark themes, animated APNG from a single still, and a validator that fails the build instead of the review."
date: 2026-12-18 12:00:00 +0900
categories: ["Workflows", "Tools"]
permalink: /sticker-pipeline-24-drawings-two-store-specs/
image: /assets/img/og-kit-sticker-pipeline.png
hero_image: /assets/img/posts/hero-kit-sticker-pipeline.png
hero_alt: "Kit 01 cover banner: eight finished rabbit stickers on a transparency checkerboard beside the headline 24 drawings in, two store specs out"
hero_caption: "Kit 01 in one frame: eight of the 24 poses on a checkerboard, with the pipeline stages beside them."
tags: ["stickers", "kits", "pipeline", "line", "ogq", "apng"]
---

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;" src="{{ '/assets/videos/actilab-sticker-pipeline-intro.mp4' | relative_url }}"></video>

Every sticker set looks finished long before it is. The drawings are done, the poses are cute — and then the store specs arrive. Exact sizes. Transparent borders. A white character that must stay white after the background cut. A glow around the edges that only shows up on a dark theme, after review.

We hit all of that building our own sets, so we turned the fixes into a pipeline. This post is what it does and why each step exists.

## The background cut that keeps a white body white

The usual failure: flood-fill from the border eats into a white character, or leaves a dirty halo where the background used to be. The pipeline uses border flood fill plus edge un-premultiply, so the character stays whole and the edge stays clean on both light and dark themes.

## Exact sizes, both stores

One run produces LINE size (370 × 320) and Naver OGQ size (740 × 640), plus the 240 × 240 store card and the 96 × 74 tab icon. No resizing by hand, no "close enough" exports.

<video controls playsinline preload="metadata" style="width:100%;border-radius:12px;" src="{{ '/assets/videos/actilab-sticker-24-demo.mp4' | relative_url }}"></video>

Here is all 24 finished stickers from Kit 01's demo set in one clip:

## Animated APNG from a single still

Twelve motions, ten frames, built from one drawing — with disposal handling and shared-palette size control so the files stay inside store limits. On our test set, animated stickers landed at 276–423 KB per file.

## A validator that fails the build, not the review

`validate.py` checks dimensions, transparent border, margin, interior integrity, file size, frame count, duplicate frames and flat-ZIP structure before you upload. On a 24-pose set: 50 files checked, 0 failures. Catching a bad file locally takes seconds; catching it in review takes days.

## What you need

Python 3.10+ with Pillow and numpy. No GPU, no API key, no account. Bring your own artwork — the kit ships the pipeline, not the drawings. It also includes the 12-Principle Prompt Pack: the generation-side decisions, each with the prompt block to paste, plus a demo character so you can run the whole thing today.

**Kit 01 — AI Sticker & Emoticon Production Pipeline, $12 one-time:** <https://wingzz.gumroad.com/l/sticker-pipeline>

Working with local AI models instead? Kit 02 keeps one shared model library for ComfyUI and InvokeAI, with an Obsidian vault for prompts and failures: <https://wingzz.gumroad.com/l/creator-vault> ($9)
