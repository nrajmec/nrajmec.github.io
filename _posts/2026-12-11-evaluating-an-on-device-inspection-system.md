---
layout: post
title: "Measuring before building: an on-device visual inspection system"
date: 2026-12-11
updated: 2026-12-22
description: How I approached a local-only quality inspection project by deciding how to evaluate it first, and what a first test with real parts showed.
---

I have been building a visual quality-inspection system that runs entirely on the device: no cloud, no API calls. A camera looks at a part, the system learns what a good part looks like, and it flags parts that look wrong. This post is a high-level account of how I approached it, with a focus on evaluation, because that is where most of my decisions came from.

## The starting point

I began from a small on-device assistant that remembers objects using a local vector store. The inspection idea reuses that spirit (small models, local memory, no network) and applies it to a harder, higher-stakes problem. I kept it as a **separate application**, so the original project keeps working exactly as before.

The pipeline has a simple shape:

<div style="text-align:center;margin:1.5em 0"><svg viewBox="0 0 700 115" width="100%" style="max-width:700px" role="img" font-family="sans-serif" font-size="14"><defs><marker id="a" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#3b6ea8"/></marker></defs><rect x="10" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="57.5" y="57.0" text-anchor="middle" fill="#fff">Capture</text><line x1="105" y1="52" x2="122" y2="52" stroke="#3b6ea8" stroke-width="2" marker-end="url(#a)"/><rect x="123" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="170.5" y="57.0" text-anchor="middle" fill="#fff">Trigger</text><line x1="218" y1="52" x2="235" y2="52" stroke="#3b6ea8" stroke-width="2" marker-end="url(#a)"/><rect x="236" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="283.5" y="57.0" text-anchor="middle" fill="#fff">Localise</text><line x1="331" y1="52" x2="348" y2="52" stroke="#3b6ea8" stroke-width="2" marker-end="url(#a)"/><rect x="349" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="396.5" y="57.0" text-anchor="middle" fill="#fff">Score</text><line x1="444" y1="52" x2="461" y2="52" stroke="#3b6ea8" stroke-width="2" marker-end="url(#a)"/><rect x="462" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="509.5" y="57.0" text-anchor="middle" fill="#fff">Decide</text><line x1="557" y1="52" x2="574" y2="52" stroke="#3b6ea8" stroke-width="2" marker-end="url(#a)"/><rect x="575" y="30" width="95" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="622.5" y="57.0" text-anchor="middle" fill="#fff">Remember</text><text x="350" y="104" text-anchor="middle" fill="#5b6b82" font-size="12">everything runs on the device: no cloud, no network</text></svg></div>

## Constraints that shaped everything

- **Learn from good parts only.** On a real line, defect examples are rare, varied and unknown in advance.
- **Fully local and real time.** Data stays on the device, and a verdict has to arrive fast enough to be useful.
- **Small hardware first.** The target path is a laptop, then a Raspberry Pi, then an industrial-grade box such as an NVIDIA Jetson Orin watching a factory floor.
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

- A patch-level method built on a self-supervised vision model, comparing each region of an image with a memory of good parts, gave the best accuracy (about 0.85 AUROC on average with 100 good images). Other patch-level methods came close, and lighter embedding methods were the fastest.
- Even the best approach let a large share of bad parts through when I insisted on rejecting no good ones. On unaligned whole-image photos, accuracy alone was not enough.

That second finding changed the design. If a scorer cannot be perfect, the system should **say when it is unsure**.

## Step 3: design around uncertainty

Instead of a pass/fail switch, the station gives three outcomes: **pass**, **review** and **fail**. The thresholds are set from labelled examples, and parts in the middle go to a person. Each answer from that person (defect, actually good, ignore) feeds back into the system, so it gets better with use. Every verdict records which configuration produced it, so a result can always be traced and reproduced.

<div style="text-align:center;margin:1.5em 0"><svg viewBox="0 0 700 120" width="100%" style="max-width:700px" role="img" font-family="sans-serif" font-size="14"><rect x="20" y="30" width="200" height="50" fill="#2e7d4f"/><text x="120" y="60" text-anchor="middle" fill="#fff">PASS</text><rect x="220" y="30" width="260" height="50" fill="#b8860b"/><text x="350" y="60" text-anchor="middle" fill="#fff">REVIEW (a person decides)</text><rect x="480" y="30" width="200" height="50" fill="#a33a3a"/><text x="580" y="60" text-anchor="middle" fill="#fff">FAIL</text><text x="20" y="108" fill="#5b6b82" font-size="12">looks like good parts</text><text x="680" y="108" text-anchor="end" fill="#5b6b82" font-size="12">looks unlike good parts</text><text x="350" y="20" text-anchor="middle" fill="#5b6b82" font-size="12">anomaly score, set from labelled examples</text></svg></div>

## Step 4: test it as a workflow, not just a model

A model score is not a product. I built a single-camera station and tested the whole loop on public data: enrol good parts, calibrate, then run an **exit test** on parts the system had never seen, reporting escapes, false rejects, how many parts needed review, and time per part. On one circuit-board subset, the pipeline worked end to end, with a few escapes and one false reject, but most parts were sent for review. That is a truthful result for this kind of image, and it tells me what to improve next: a fixed camera, steady lighting and a tight region of interest.

<div style="text-align:center;margin:1.5em 0"><svg viewBox="0 0 700 150" width="100%" style="max-width:700px" role="img" font-family="sans-serif" font-size="14"><defs><marker id="b" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="#3b6ea8"/></marker></defs><rect x="10" y="40" width="120" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="70.0" y="67.0" text-anchor="middle" fill="#fff">Enrol good parts</text><rect x="170" y="40" width="120" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="230.0" y="67.0" text-anchor="middle" fill="#fff">Calibrate</text><rect x="330" y="40" width="120" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="390.0" y="67.0" text-anchor="middle" fill="#fff">Inspect</text><rect x="490" y="40" width="200" height="44" rx="8" fill="#1f3a5f" stroke="#3b6ea8"/><text x="590.0" y="67.0" text-anchor="middle" fill="#fff">Review doubtful parts</text><line x1="130" y1="62" x2="168" y2="62" stroke="#3b6ea8" stroke-width="2" marker-end="url(#b)"/><line x1="290" y1="62" x2="328" y2="62" stroke="#3b6ea8" stroke-width="2" marker-end="url(#b)"/><line x1="450" y1="62" x2="488" y2="62" stroke="#3b6ea8" stroke-width="2" marker-end="url(#b)"/><path d="M590,84 C590,125 70,125 70,88" fill="none" stroke="#3b6ea8" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#b)"/><text x="330" y="144" text-anchor="middle" fill="#5b6b82" font-size="12">each answer teaches the system</text></svg></div>

## Step 5: try it on real parts

Public benchmarks only go so far, so I tested the station on a few real parts for quality inspection. It used an ordinary camera and the local network, with no connection to any cloud AI model: the memory of what a good part looks like stays on the device. I also reworked the screen into a short guided sequence, because the first version confused me, and I wrote it.

Teaching it was quick. It learned what good looks like from a handful of good parts, with no defect examples and no training run. A wrong call could be corrected on the spot, and the correction was used straight away. If the part changes, the memory can be wiped and taught again from scratch. In this first test it worked as a concept for a new kind of inspection business case: a system that adapts quickly to a new part and keeps its data on site.

What I saw on roughly twenty parts, some good and some with bends and scratches:

- **Clear cases were clear.** Good parts that passed sat well inside the acceptable range. Most defective parts landed well inside the rejection range, so the system separated them with room to spare.
- **One good part was rejected.** It looked normal to me but was slightly off in lighting and position, and the system rejected it. I told the system it was good, and it learned from that.
- **One defect barely failed.** A bent part landed only just inside the rejection range, and a good part sat closer to rejection than it did. So the two ranges overlap in a narrow band, and moving the line cannot fix both cases. This is the uncomfortable number I expected from the benchmark work, now seen on real parts.
- **The picture matters as much as the model.** The heat map showed the system reacting to the background around the part, not only the part. A tighter region and more varied good examples are the first fixes to try.

What I have not done yet is a blind test, where the true answer is hidden until the end and the system is scored on parts it has never seen. These results come from a small, informal run with limits set from only a few labelled parts, so I treat them as direction, not as a measured result.

## What I learned

1. **Evaluation design is part of the design.** Choosing "escapes at zero false rejects" early kept me from being impressed by a flattering average.
2. **Report the uncomfortable number.** The review rate told me more about readiness than accuracy did.
3. **Keep experiments cheap and isolated.** Per-experiment isolation and offloading training saved days.
4. **Protect what already works.** A parallel application, plus checks that the original code is unchanged, made it safe to move fast.

## What comes next

1. A blind test on real parts, with a tighter region and more good examples, reporting escapes and false rejects the same way as before.
2. A lab test with a conveyor belt, using a Raspberry Pi.
3. Porting to an industrial-grade system such as an NVIDIA Jetson Orin, with several cameras, for monitoring a factory floor towards Industry 4.0.

I will measure each step the same way before claiming anything. Because the system learns from a few good examples and needs no cloud model, I also expect it can extend beyond factory parts to other kinds of imaging, such as medical imaging. That is an expectation only, and I will not claim it until it is tested.
