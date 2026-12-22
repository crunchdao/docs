---
description: >-
  Predict, generate and steer the phenotype of liver cells under metabolic
  stress, from optical pooled screening images.
cover: ../../../.gitbook/assets/banner (4) (1).webp
coverY: 0
---

# Metabolic Liver Disease ML Competition

Organized by the [Eric and Wendy Schmidt Center](https://www.ericandwendyschmidtcenter.org/ml-competitions/metabolic-liver-disease-machine-learning-competition), the Diabetes Initiative, the Novo Nordisk Foundation Center for Genomic Mechanisms of Disease at the Broad Institute and Massachusetts General Hospital. Hosted by Crunch.

Metabolic liver disease starts when liver cells store too much fat. Over time, the fat damages the cells and can scar the liver. Treatment options are limited, and researchers know little about which genes protect liver cells from damage. These genes could lead to new drug targets. To find them, scientists at the Broad Institute grew human liver cells in the lab and imaged every cell under a microscope: in normal conditions, with extra fat, with low oxygen, or both. In some of these experiments, they also turned down one gene in each cell, to see what changes.

In this competition, you train machine learning models on these images. You first predict what the fat droplets and the mitochondria of a cell look like from other image channels of the same cell. Later tasks ask you to predict how they look when a gene is turned down, again from other images of the same cell, including for genes the model has never seen, to generate all image channels of cells, and to propose candidate genes to test in the lab. The top proposals will be tested in a new laboratory experiment.

You do not need a biology background to participate.

{% hint style="info" %}
**At a glance**

* The competition has **four Parts**, each with its own due dates, from December 2026 to July 2027.
* Each Part has **its own leaderboards**, refreshed every week, and its own prizes.
* You can submit **code** (a notebook or a script, re-run on the private test set at the end) or **predictions** (a file you computed yourself).
{% endhint %}

## Introduction

### The biology

[Hepatocytes](https://en.wikipedia.org/wiki/Hepatocyte) are the main cells of the liver. They make bile, process sugars, proteins and fats, clean the blood and produce blood proteins. In a healthy liver, they keep the body's energy in balance by controlling how fats (lipids) are made, moved and broken down.

Under long-term metabolic stress, hepatocytes store too much fat. The fat becomes toxic to the cell, injures it, and disrupts the liver. Fat build-up in the liver linked to metabolic risk factors, such as obesity or type 2 diabetes, is called [metabolic dysfunction-associated steatotic liver disease](https://en.wikipedia.org/wiki/Metabolic_dysfunction-associated_steatotic_liver_disease) (MASLD). Its severe, inflamed form, metabolic dysfunction-associated steatohepatitis (MASH), is a major health burden. Only two drugs are approved, and only for patients with moderate to advanced liver scarring.

Fat inside hepatocytes damages their [mitochondria](https://en.wikipedia.org/wiki/Mitochondrion), the power plants of the cell, and the tissue around them. Finding the genes that control how hepatocytes handle fat and stay healthy is an urgent unmet need.

### Why it matters

The genes and gene combinations that protect hepatocytes, or reduce their fat under stress, are still largely unknown. This competition asks two questions:

* Which genetic perturbations reduce fat accumulation, metabolic stress and cell injury in hepatocytes?
* Which genes or pathways keep hepatocytes healthy across conditions, such as normal culture and fatty acid exposure?

### The experiment

The experiment combines two techniques:

* **Turning genes down.** With [CRISPR interference](https://en.wikipedia.org/wiki/CRISPR_interference) (CRISPRi), a [guide RNA](https://en.wikipedia.org/wiki/Guide_RNA) turns down one gene: the cell makes much less of what the gene codes for, but usually not none at all. In a _pooled_ CRISPR screen, a pool of delivery vectors carrying many different guide RNAs turns down different genes in different cells at once[^1].
* **Imaging every cell.** The cells are imaged in [brightfield](https://en.wikipedia.org/wiki/Bright-field_microscopy), which shows their overall shape, and under a [fluorescence microscope](https://en.wikipedia.org/wiki/Fluorescence_microscope), which shows the cell structures labeled with four fluorescent dyes.

A pooled CRISPR screen that combines imaging (to see the effect of turning down a gene) and _in situ_ sequencing (to read which guide RNA each cell received) is called an _optical pooled screen_ (OPS).

In Part 1, no gene is turned down: the cells only differ by the environment they grow in. Gene perturbations start with Part 2.

Each dye lights up one part of the cell. The four dyes give four grayscale images of the same cells, called **channels**, on top of the brightfield image, which needs no dye:

<table><thead><tr><th width="221.32080078125">Stain</th><th>Shows</th></tr></thead><tbody><tr><td><a href="https://en.wikipedia.org/wiki/Hoechst_stain">Hoechst</a></td><td>DNA, so the <a href="https://en.wikipedia.org/wiki/Cell_nucleus">nucleus</a></td></tr><tr><td><a href="https://en.wikipedia.org/wiki/Phalloidin">Phalloidin</a> / <a href="https://en.wikipedia.org/wiki/Wheat_germ_agglutinin">WGA</a></td><td><a href="https://en.wikipedia.org/wiki/Actin">Actin</a> (the skeleton of the cell), its outer membrane, the <a href="https://en.wikipedia.org/wiki/Golgi_apparatus">Golgi apparatus</a></td></tr><tr><td><a href="https://en.wikipedia.org/wiki/BODIPY">BODIPY</a></td><td><a href="https://en.wikipedia.org/wiki/Lipid_droplet">Lipid droplets</a> (stored fat)</td></tr><tr><td>MitoTracker Red</td><td><a href="https://en.wikipedia.org/wiki/Mitochondrion">Mitochondria</a></td></tr></tbody></table>

<figure><img src="../../../.gitbook/assets/stains.png" alt="The four channels of the same field of view, separately and overlaid"><figcaption><p>The same cells in the four channels. They were exposed to free fatty acids: green lipid droplets fill them.</p></figcaption></figure>

The cells are grown in different environments, to see how they respond to stress: normal culture (**baseline**), extra [fatty acids](https://en.wikipedia.org/wiki/Fatty_acid) (**FFA**), **low oxygen** ([hypoxia](https://en.wikipedia.org/wiki/Hypoxia_\(medicine\))), or both. Each Part page lists its conditions.

### Why we cannot test everything in the lab

Each extra stain costs imaging time, and only a few dyes can be imaged together before their colors overlap. Every gene, condition and combination also multiplies the number of experiments. Models that predict what was not measured, and point to the experiments worth running, can close that gap.

### Crash course

Scientists of the Broad Institute present the competition in ten videos: an introduction, then three lectures on the biology, the technology and the data. [The full playlist is on YouTube.](https://www.youtube.com/playlist?list=PLKocS2ay-K3w)

{% embed url="https://www.youtube.com/playlist?list=PLKocS2ay-K3w" %}

* **Lecture 1, Biology**: [Part A](https://www.youtube.com/watch?v=JUdSkTOQX9M\&list=PLKocS2ay-K3w), [Part B](https://www.youtube.com/watch?v=Csdai5CRbhM\&list=PLKocS2ay-K3w), [Part C](https://www.youtube.com/watch?v=-dAjVs7cqXU\&list=PLKocS2ay-K3w)
* **Lecture 2, Tech**: [Part A](https://www.youtube.com/watch?v=m4US1gHodZs\&list=PLKocS2ay-K3w), [Part B](https://www.youtube.com/watch?v=wNxEdWHVFU0\&list=PLKocS2ay-K3w), [Part C](https://www.youtube.com/watch?v=ytI3pR8FEx8\&list=PLKocS2ay-K3w)
* **Lecture 3, Data**: [Part A](https://www.youtube.com/watch?v=kpc0xiZwr5E\&list=PLKocS2ay-K3w), [Part B](https://www.youtube.com/watch?v=Mp7VurndPfk\&list=PLKocS2ay-K3w), [Part C](https://www.youtube.com/watch?v=-C2Mci7yuks\&list=PLKocS2ay-K3w)

## The Challenge

<table><thead><tr><th width="81.73583984375">Part</th><th>Goal</th></tr></thead><tbody><tr><td><a href="crunch-1.md"><strong>Part 1</strong></a></td><td><strong>Predict held-out fluorescent channels.</strong> Predict the lipid and mitochondria channels of each cell from its two other channels and its brightfield image.</td></tr><tr><td><strong>Part 2</strong><br>(soon)</td><td><strong>Predict unseen genetic perturbations.</strong> Predict the same two channels for genetic perturbations never seen during training, in several conditions.</td></tr><tr><td><strong>Part 3</strong><br>(soon)</td><td><strong>Generate cells.</strong> Generate synthetic four-channel images of whole cells, given the targeted gene and the experimental condition.</td></tr><tr><td><strong>Part 4</strong><br>(soon)</td><td><strong>Propose protective perturbations.</strong> Propose single-gene perturbations expected to shift hepatocytes exposed to FFA, hypoxia or both toward the baseline phenotype. The top proposals will be <strong>tested experimentally</strong>.</td></tr></tbody></table>

You can join any Part on its own, without entering the previous ones. Models built for one Part are often a good starting point for the next.

## Timeline

Each Part has its own dates, and some of them overlap. The competition runs from December 21, 2026 to July 15, 2027.

| Part   | Start             | End           | Duration   |
| ------ | ----------------- | ------------- | ---------- |
| Part 1 | December 21, 2026 | March 1, 2027 | 2.5 months |
| Part 2 | March 1, 2027     | May 1, 2027   | 2 months   |
| Part 3 | April 1, 2027     | June 1, 2027  | 2 months   |
| Part 4 | April 13, 2027    | July 15, 2027 | 3 months   |

Leaderboards are refreshed every week, at a time given on each Part page.

<figure><img src="../../../.gitbook/assets/timeline (2).png" alt="The four Parts of the competition on a calendar, from December 2026 to July 2027, each followed by late submissions until July 15, 2027"><figcaption><p>The four Parts of the competition. After its submission deadline, each Part stays open for late submissions until the competition ends.</p></figcaption></figure>

After the submission deadline of a Part, you can keep submitting to it until the end of the competition, on July 15, 2027: **late submissions**. They let you keep improving your model and compare it with the others, for example while you work on the next Parts, but **no prize is awarded** for them.

## The Data

This section explains how the images were taken. Each Part page details its own data.

### Plates, wells and images

The cells grow in a [plate](https://en.wikipedia.org/wiki/Microplate): a tray of small identical cups called **wells**, in rows and columns. Each well is a separate mini dish holding thousands of cells, so a plate runs many small experiments side by side. All the cells of a well grow in the same condition: for example, every cell of one well is exposed to fatty acids, and every cell of the next one is not.

A well is named after its position: `r06c09` is the well in row 6, column 9. The microscope images each well as many tiles, which are stitched into one large image per channel.

<figure><img src="../../../.gitbook/assets/plate-well (1).png" alt="A plate, one of its wells with its cells, and a field of view inside the well"><figcaption><p>From a plate to one of its wells, then to a small field of view inside that well.</p></figcaption></figure>

## Evaluation

* Every Part has **its own leaderboards**, and prizes are awarded on each of them separately. Each Part page describes its leaderboards and how they are ranked.
* The **public leaderboard** is computed on a validation set and refreshed every week.
* The **private leaderboard** is computed once, on a separate test set, after the end of the Part. It decides the final ranking.
* Only scores better than the baseline are eligible for prizes. Each Part page says what its baseline is.
* Every submission must include a **method description**. The Schmidt Center reviews them. If yours does not really describe your method (placeholder text, for example), your submission may be disqualified.

## Prizes

The prize pool is **$50,000** (paid in the equivalent amount of USDC). Your final prize is the sum of your prizes on every leaderboard you rank on.

* **Part 1**: two leaderboards of $3,500 each ($7,000).
* **Parts 2 and 3**: three leaderboards of $3,500 each ($10,500 per Part).
* **Part 4**: a single leaderboard of $22,000.

| Rank                      | Parts 1, 2 and 3, per leaderboard | Part 4      |
| ------------------------- | --------------------------------- | ----------- |
| 1st                       | $1,225                            | $7,700      |
| 2nd                       | $700                              | $4,400      |
| 3rd                       | $420                              | $2,640      |
| 4th                       | $280                              | $1,760      |
| 5th                       | $210                              | $1,320      |
| 6th                       | $175                              | $1,100      |
| 7th                       | $175                              | $1,100      |
| 8th                       | $140                              | $880        |
| 9th                       | $105                              | $660        |
| 10th                      | $70                               | $440        |
| **Total per leaderboard** | **$3,500**                        | **$22,000** |

Each Part page describes its leaderboards.

## External Resources

You may use external resources, such as other imaging datasets, gene ontologies, or pretrained models and embeddings, public or unpublished, if you have the right to use them. Disclose each of them in your method description: cite the source of a public resource, and describe an unpublished one (what it is, where it comes from and how you used it), without having to publish it. A submission that uses a resource it does not disclose is not eligible for a prize (section 5.1 of the [competition rules](https://hub.crunchdao.com/competitions/broad-liver-1/rules)).

Open-source code must meet the license conditions of the [competition rules](https://hub.crunchdao.com/competitions/broad-liver-1/rules) (section 5.3).

You are not allowed to share or publish your code, methods or results before the Schmidt Center has published its research paper on the competition (section 5.8 of the [competition rules](https://hub.crunchdao.com/competitions/broad-liver-1/rules)).

When in doubt about a dataset or a model, ask on the [forum](https://forum.crunchdao.com/) or [Discord](https://discord.crunchdao.com/) before using it.

## References

* Huang DQ, Wong VWS, Rinella ME, et al. [Metabolic dysfunction-associated steatotic liver disease in adults](https://doi.org/10.1038/s41572-025-00599-1). _Nature Reviews Disease Primers_ 11, 14 (2025).
* Gluchowski NL, Becuwe M, Walther TC, Farese RV Jr. [Lipid droplets and liver disease: from basic biology to clinical implications](https://doi.org/10.1038/nrgastro.2017.32). _Nature Reviews Gastroenterology & Hepatology_ 14, 343–355 (2017).
* Zhou XD, Wong VWS, Zheng MH. [Resmetirom and GLP-1 agonists for MASH: complementary rather than exclusive](https://doi.org/10.1038/s44355-024-00004-w). _npj Gut and Liver_ 1, 4 (2024).
* Kudo T, Meireles AM, Moncada R, et al. [Multiplexed, image-based pooled screens in primary cells and tissues with PerturbView](https://doi.org/10.1038/s41587-024-02391-0). _Nature Biotechnology_ 43, 1091–1100 (2025).
* Laber S, Strobel S, Mercader JM, et al. [Discovering cellular programs of intrinsic and extrinsic drivers of metabolic traits using LipocyteProfiler](https://doi.org/10.1016/j.xgen.2023.100346). _Cell Genomics_ 3, 100346 (2023).

## Glossary

<table><thead><tr><th width="169.6981201171875">Term</th><th>Meaning</th></tr></thead><tbody><tr><td><strong>Hepatocyte</strong></td><td>The main cell type of the liver. The cells here are Hep3B, a human liver cell line.</td></tr><tr><td><strong>Plate, well</strong></td><td>A plate is a tray of small culture dishes, the wells. All the cells of a well grow in the same condition.</td></tr><tr><td><strong>Stain, channel</strong></td><td>A fluorescent dye that lights up one part of the cell. Each stain is imaged separately, giving one grayscale image per channel.</td></tr><tr><td><strong>Brightfield</strong></td><td>An image taken with ordinary light passing through the cells, without any dye. It shows their overall shape.</td></tr><tr><td><strong>Segmentation, mask</strong></td><td>Finding which pixels belong to which cell (or nucleus). A mask marks the pixels of one cell.</td></tr><tr><td><strong>Crop</strong></td><td>A small square image cut around one cell.</td></tr><tr><td><strong>Condition</strong></td><td>The environment of a well: baseline culture, <a data-footnote-ref href="#user-content-fn-2">free fatty acids (FFA)</a>, low oxygen (hypoxia), or both.</td></tr><tr><td><strong>Perturbation, CRISPRi</strong></td><td>Turning down one gene in a cell to see what changes. CRISPRi is the technique used here: it reduces how much the gene is expressed, without removing the gene.</td></tr><tr><td><strong>Guide RNA</strong></td><td>The molecule that tells CRISPRi which gene to turn down.</td></tr><tr><td><strong>Control (NC)</strong></td><td>Cells that receive a non-targeting guide: they go through the same process but no gene is turned down.</td></tr><tr><td><strong>Embedding</strong></td><td>A list of numbers that a model computes from an image, so that similar-looking images get similar lists.</td></tr><tr><td><strong>Micrometer (µm)</strong></td><td>A thousandth of a millimeter. One pixel of these images is 0.30 µm.</td></tr></tbody></table>

[^1]: Turning down a gene is called a _perturbation_. Some cells receive a non-targeting guide instead: nothing is turned down, and they serve as controls.

[^2]: _Free fatty acids_. Adding them to the culture overloads the cells with fat, like the liver cells of a person with MASLD.
