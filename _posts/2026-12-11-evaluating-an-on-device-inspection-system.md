---
layout: post
title: "Measuring before building: an on-device visual inspection system"
date: 2026-12-11
description: How I approached a local-only quality inspection project by deciding how to evaluate it first.
---

I have been building a visual quality-inspection system that runs entirely on the device: no cloud, no API calls. A camera looks at a part, the system learns what a good part looks like, and it flags parts that look wrong. This post is a high-level account of how I approached it, with a focus on evaluation, because that is where most of my decisions came from.

## The starting point

I began from a small on-device assistant that remembers objects using a local vector store. The inspection idea reuses that spirit (small models, local memory, no network) and applies it to a harder, higher-stakes problem. I kept it as a **separate application**, so the original project keeps working exactly as before.

## Constraints that shaped everything

- **Learn from good parts only.** On a real line, defect examples are rare, varied and unknown in advance.
- **Fully local and real time.** Data stays on the device, and a verdict has to arrive fast enough to be useful.
- **Small hardware first.** The target path is a laptop, then a Raspberry Pi, then a multi-camera industrial box.
- **Honest about errors.** A bad part that passes is worse than a good part sent to a person.

## Step 1: decide how to judge success

Before choosing a model, I wrote down how I would compare options:

- **Ranking quality (AUROC):** do bad parts score higher than good ones, regardless of threshold?
- **Escapes at zero false rejects:** if I never reject a good part, how many bad parts slip through? This is the number that matters on a line.
- **Cost:** time per image, memory, and training time, since these decide what fits on small hardware.
- **No leakage:** training, calibration and test images never overlap.
- **Public data:** I used a public benchmark dataset so the results can be checked and compared.

## Step 2: compare approaches on equal terms

I benchmarked six scoring approaches, from a fast image-embedding comparison to patch-level and neural methods, across four product types and several training-set sizes. Each experiment ran in isolation with a memory guard, so one crash could not corrupt the rest. Heavy training ran on a free cloud GPU, which kept my own machine stable.

Two things stood out:

- A patch-level method built on a self-supervised vision model gave the best accuracy (about 0.85 AUROC on average with 100 good images), while the embedding-comparison method was the fastest and a reasonable first filter.
- Even the best approach let a large share of bad parts through when I insisted on rejecting no good ones. On unaligned whole-image photos, accuracy alone was not enough.

That second finding changed the design. If a scorer cannot be perfect, the system should **say when it is unsure**.

## Step 3: design around uncertainty

Instead of a pass/fail switch, the station gives three outcomes: **pass**, **review** and **fail**. The thresholds are set from labelled examples, and parts in the middle go to a person. Each answer from that person (defect, actually good, ignore) feeds back into the system, so it gets better with use. Every verdict records which configuration produced it, so a result can always be traced and reproduced.

## Step 4: test it as a workflow, not just a model

A model score is not a product. I built a single-camera station and tested the whole loop on public data: enrol good parts, calibrate, then run an **exit test** on parts the system had never seen, reporting escapes, false rejects, how many parts needed review, and time per part. On one circuit-board subset, the pipeline worked end to end, with a few escapes and one false reject, but most parts were sent for review. That is a truthful result for this kind of image, and it tells me what to improve next: a fixed camera, steady lighting and a tight region of interest.

## What I learned

1. **Evaluation design is part of the design.** Choosing "escapes at zero false rejects" early kept me from being impressed by a flattering average.
2. **Report the uncomfortable number.** The review rate told me more about readiness than accuracy did.
3. **Keep experiments cheap and isolated.** Per-experiment isolation and offloading training saved days.
4. **Protect what already works.** A parallel application, plus checks that the original code is unchanged, made it safe to move fast.

## What comes next

A test with real parts and a real camera, then the Raspberry Pi, then several cameras. I will measure each step the same way before claiming anything.

*This is an overview; the implementation is kept in a private repository.*
