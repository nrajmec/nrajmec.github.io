---
layout: post
title: "Measuring before building: an on-device visual inspection system"
date: 2026-12-11
updated: 2026-12-23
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

### The washer test in pictures

Here is what the station saw. Each pair is the camera crop and the heat map, with the score and the label I gave the part afterwards. Red on the heat map is where the system thinks the part differs most from what it learned.

<img src="{{ '/assets/img/washer-gallery.jpg' | relative_url }}" alt="Three good washers and three defective washers (notch, bent, scratch) with heat maps and scores" style="width:100%;max-width:800px">

And as a short clip of all 26 parts in the order I tested them (good, bent, scratched, notched, one double-defect):

<video controls muted playsinline preload="metadata" style="width:100%;max-width:800px"><source src="{{ '/assets/video/washer-test.mp4' | relative_url }}" type="video/mp4"></video>

Scored after the fact against my own labels (11 good, 13 defective), the ranking quality is high: **AUROC about 0.96 to 0.98**, with good parts scoring 0.16 to 0.33 and defects 0.24 to 0.55. A threshold of 0.33 would have given precision 1.00, recall 0.85 and F1 0.92 on these parts. The caveat matters more than the number: that threshold was chosen after seeing the scores, on only 24 parts, so this is encouraging, not proof. The Kaggle runs below use a proper protocol.

What I have not done yet is a blind test, where the true answer is hidden until the end and the system is scored on parts it has never seen. These results come from a small, informal run with limits set from only a few labelled parts, so I treat them as direction, not as a measured result.

## Step 6: stress-test it on public datasets with ground truth

The washer test is small and mine. To check the system is reliable beyond my desk, I ran it on four small Kaggle datasets that have ground-truth labels, chosen to be as different from each other as possible. I kept them small on purpose, because everything here runs on an ordinary CPU laptop.

| Dataset | Why I picked it |
|---|---|
| **Magnetic tile surface defects** (5 defect types) | A fine, uniform texture with subtle defects such as cracks and blowholes. |
| **Casting product** (pump impeller, OK vs defective) | One discrete part, shot top-down like the washers. The closest match to a real line. |
| **NEU steel surface** (6 defect types) | No "good" class at all, so it tests whether the system can tell defect *types* apart from a few examples. |
| **Brain MRI** (normal vs tumour) | Medical imaging, which I had only said I *expected* to work. A research check of the method, not a diagnostic tool. |

**Protocol.** The system learns from N good photos only (N = 5, 10 or 25) and never sees a defect. The reject threshold comes from 20 *separate* good photos (their 95th percentile), never from the test set. The test set is balanced, 100 good and 100 defective, so accuracy has a 50% chance baseline. Each setting ran with two random seeds, and the table shows the mean. Latency is the scoring time per image on this CPU-only laptop.

| Dataset | Good photos learned | AUROC | Precision | Recall | F1 | Accuracy | Time per image |
|---|---|---|---|---|---|---|---|
| Magnetic tile | 5 | 0.83 | 0.86 | 0.58 | 0.68 | 0.74 | 270 ms |
| | 25 | 0.85 | 0.89 | 0.57 | 0.68 | 0.75 | 284 ms |
| Casting | 5 | 0.85 | 0.79 | 0.63 | 0.70 | 0.73 | 258 ms |
| | 25 | 0.93 | 0.92 | 0.57 | 0.67 | 0.75 | 273 ms |
| Brain MRI | 5 | 0.71 | 0.86 | 0.08 | 0.13 | 0.52 | 251 ms |
| | 25 | 0.90 | 0.87 | 0.24 | 0.36 | 0.60 | 283 ms |

What this says, plainly:

- **Ranking is good, decisions are cautious.** AUROC of 0.85 to 0.93 on the two industrial sets means defects usually score higher than good parts. But with a threshold set from only a few good photos, the system rejects only what is clearly off. Precision is high (about 0.9 at 25 photos): when it rejects, it is usually right. Recall is about 0.57: it still lets close to half the defects through. On a real line that is the "escapes" number I said matters most, and it is not good enough yet. A looser threshold trades false alarms for fewer escapes, and the review band exists for exactly that.
- **More good photos helped, with diminishing returns.** Casting improved from 0.85 to 0.93 AUROC between 5 and 25 photos. Magnetic tile barely moved (0.83 to 0.85), which fits its defects being very small against a busy texture.
- **Subtle defects are the weak spot.** On the tiles, recall by type at 25 photos was 0.68 for fray, 0.60 for break, 0.55 for blowhole, 0.52 for uneven and 0.50 for crack.
- **Medical imaging: not yet.** AUROC reached 0.90 at 25 normal scans, and the heat map often lands right on the tumour (see below). But recall was only 0.24: at a threshold that does not flag normal scans, three quarters of tumours were missed. I would not call that reliable, and it confirms that "learn normal, flag different" alone is not enough for medicine. Normal brain scans vary a lot between patients and scanners, and 25 examples cannot cover that. This is a method check, not a clinical claim.
- **Speed is fine for a station.** About 260 to 290 ms per image on a CPU-only laptop, with no GPU, so a few parts per second.

### What the system saw

Each gallery shows, for one run at 25 good photos, defects it caught, defects it missed, false alarms, and good parts it passed. Red on the heat map marks where the part differs most from the good examples.

**Magnetic tile.** The large frays and blowholes light up clearly. The missed ones are faint cracks and breaks.

<img src="{{ '/assets/img/magnetic_tile-gallery.jpg' | relative_url }}" alt="Magnetic tile: defects caught and missed, false alarms, good tiles passed" style="width:100%;max-width:840px">

<video controls muted playsinline preload="metadata" style="width:100%;max-width:800px"><source src="{{ '/assets/video/magnetic_tile.mp4' | relative_url }}" type="video/mp4"></video>

**Casting.** The part is easy to see, and the system learned its normal appearance quickly.

<img src="{{ '/assets/img/casting-gallery.jpg' | relative_url }}" alt="Casting product: defects caught and missed, false alarms, good parts passed" style="width:100%;max-width:840px">

<video controls muted playsinline preload="metadata" style="width:100%;max-width:800px"><source src="{{ '/assets/video/casting.mp4' | relative_url }}" type="video/mp4"></video>

**Brain MRI** (normal scans are shown as "good"). In the cases it caught, the heat map sits on the tumour. In the missed ones, it often highlighted the right area but scored just under the threshold. The false alarms were unusual views of normal brains.

<img src="{{ '/assets/img/brain_mri-gallery.jpg' | relative_url }}" alt="Brain MRI: tumours caught and missed, false alarms, normal scans passed" style="width:100%;max-width:840px">

<video controls muted playsinline preload="metadata" style="width:100%;max-width:800px"><source src="{{ '/assets/video/brain_mri.mp4' | relative_url }}" type="video/mp4"></video>

## Step 7: what if you show it a few examples of each class?

Learning only from good parts is the safest start, but on the field a person can often show the system a few examples of *each* thing they care about. So I tested that too: a handful of labelled examples per class, and every new image is assigned to the nearest class.

**Where it works: visibly different classes.** On NEU steel (six defect types), showing **one** example per class gave 81% accuracy, **three** gave 91%, and **ten** gave **97%**, with macro precision, recall and F1 all about 0.97. At ten examples, every defect type scored an F1 of at least 0.94 (rolled-in scale 1.00, patches 0.99). It took about 185 ms per image. I also compared the robot's CLIP embedding with a DINOv2 embedding: DINOv2 was clearly better at every size (91% against 78% at three examples per class).

<video controls muted playsinline preload="metadata" style="width:100%;max-width:800px"><source src="{{ '/assets/video/neu.mp4' | relative_url }}" type="video/mp4"></video>

**Where it does not: tiny local defects.** Good versus defective with a few examples of each, using the same whole-image comparison, reached only 59% on tiles and 69% on castings at ten examples per class, and 71% on brain MRI (up from 58% at one example, but far from clinical). A whole-image embedding cannot see a hairline crack. The patch-level memory from Step 6 is better at that.

The lesson I take from this is that no single method fits every task. Coarse, visible categories (a defect *type*, ripe or damaged, big or small) suit a few labelled examples. Small local defects suit patch-level memory of good parts. A practical system should choose, or combine, the right tool for each task.

## Step 8: teach it by voice

The last piece answers a limit I kept running into: "good or bad" is only one kind of question. A fruit grader wants *ripe*, *damaged*, *big*, *small*. So I added a separate mode where you show something and say what it is: "this is ripe and big". Speech recognition runs on the device; the sentence is parsed into labels; and the photo is stored in the same local vector memory with those labels. There is no training run, because teaching is one insert.

Two details matter. First, labels come from whatever words I use, and similar words are folded into one, so "ripe" and "ripened" end up as the same label instead of splitting the memory. Second, when a new item looks like nothing that was taught, it says "I don't know this one" rather than guessing.

To check it before trusting it, I taught it NEU steel defects with six different ways of phrasing the sentence, then tested on parts it had not seen (and on casting photos, which it should not recognise). Speech recognition was not part of this run; the sentences were fed in as text.

| Examples taught per class | Accuracy on unseen steel images | Foreign images correctly called unknown |
|---|---|---|
| 1 | 66% | 30 of 30 |
| 3 | 86% | 30 of 30 |
| 10 | 96% | 30 of 30 |

Teaching one example took about 0.4 to 1 second, and recognising one image about 190 ms. The limits are the ones from Step 7: it suits visibly different categories, not hairline defects, and a misheard word becomes its own label, so the page shows what it heard after every teach and lets me delete the example.

## What I learned

1. **Evaluation design is part of the design.** Choosing "escapes at zero false rejects" early kept me from being impressed by a flattering average.
2. **Report the uncomfortable number.** The review rate told me more about readiness than accuracy did.
3. **Keep experiments cheap and isolated.** Per-experiment isolation and offloading training saved days.
4. **Test on data you did not collect.** My own washers looked good (AUROC about 0.97). Public datasets with labels showed the honest picture: strong ranking, cautious recall, and a clear weakness on subtle and medical images.
5. **Protect what already works.** A parallel application, plus checks that the original code is unchanged, made it safe to move fast.

## What comes next

1. A blind test on real parts, with a tighter region and more good examples, reporting escapes and false rejects the same way as before.
2. **Test teach-by-voice on a real task with a real microphone.** Step 8 is built and measured on steel defects with text standing in for speech. Next is a fruit-style test with a person speaking and several attributes at once (ripe, big). The idea is close to what industrial "few-shot" platforms promise: describe the task and show two or three images to get a working inspector, then re-teach it in minutes when the product changes.
3. Choosing the right method per task automatically (patch memory for small defects, few-shot classes for coarse categories), and setting thresholds so fewer defects escape.
4. A lab test with a conveyor belt, using a Raspberry Pi.
5. Porting to an industrial-grade system such as an NVIDIA Jetson Orin, with several cameras, for monitoring a factory floor towards Industry 4.0.

I will measure each step the same way before claiming anything. I had expected the approach might extend to other kinds of imaging, such as medical imaging. Step 6 tested that on brain MRI: the ranking was reasonable and the heat maps often found the tumour, but most tumours still passed at a safe threshold, so it is not reliable, and nothing here is a clinical claim.
