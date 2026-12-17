---
layout: page
title: About ActiLab
kicker: The studio behind the notes
description: ActiLab is the English blog of ACTIVICTORY, a one-person design and e-commerce studio that ships local-AI image work, sticker sets and small automation tools.
permalink: /about/
---
ActiLab is the English-language notebook of **ACTIVICTORY**, a one-person design and e-commerce studio. I am the one person: I draw the characters, run the models, write the scripts, upload the files and read the rejection notices. There is no editorial team, no research department and nobody else to blame when a tutorial is wrong.

## Why this site exists

I have been running a Korean-language blog since the days when "AI image generation" meant waiting nine minutes for a 512×512 picture and pretending it was good. That blog grew past 100,000 visits because of one habit: I write down what I actually did, including the settings, the file paths and the parts that broke.

When people started asking the same questions in English — which local tool to install, how to keep a character consistent across 24 stickers, why the transparent background came out with a white halo — answering in Korean stopped helping. So the notes moved here.

## What gets tested before it gets published

Every article on ActiLab is built around work that was finished, not work that was imagined:

- **Image generation** happens locally on an RTX 5060 Ti with 16 GB of VRAM, on Windows, using ComfyUI and InvokeAI with the same checkpoints side by side.
- **Sticker and asset pipelines** are scripted in Python. A set of 24 stickers is generated, cut out, resized to platform specs, validated pixel by pixel and packaged as a ZIP before it is uploaded — and several of those sets are now on sale in the LINE Creators Market.
- **Tools** get a trial period of at least a week. If a utility only works on the day it is installed, it does not get an article.

If a claim on this site has not been run on my own machine, it is marked as second-hand. Numbers are given as ranges because that is what a real machine produces: a 12 GB card does not behave like a 12 GB card on a busy day.

## What this site is not

It is not a news feed. It is not a place to read the same ten "best AI tools" listicles with different stock photos. It is not sponsored content — no company pays for a recommendation, and the few links that do earn a commission are labelled as such in the article and in the [disclosure]({{ '/privacy-policy/' | relative_url }}#affiliate).

## The commercial side, stated plainly

ACTIVICTORY is a registered business, running since 2018, working in design and e-commerce. Income comes from selling digital goods (sticker sets, templates, workflow files) and from ordinary advertising and affiliate links on this site. This blog is the part where I write down the method; the shop is the part where someone can buy the finished result. Both are the same person's work.

## Get in touch

Corrections are genuinely welcome, especially about model behaviour that changes between versions. The fastest route is email: **wingzz@naver.com**. You can also find me on GitHub as [@Firedcoke](https://github.com/Firedcoke), where the scripts behind these articles usually end up.

*Read the [privacy policy]({{ '/privacy-policy/' | relative_url }}) or browse the [articles]({{ '/' | relative_url }}#posts).*
