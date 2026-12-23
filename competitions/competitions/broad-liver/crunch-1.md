---
description: >-
  Predict the lipid and mitochondria channels of every liver cell from its
  nucleus and actin/membrane channels and its brightfield image.
cover: ../../../.gitbook/assets/banner (4) (1).webp
coverY: 0
---

# Crunch 1 – Predicting held-out fluorescent channels

## Overview

Only a few fluorescent stains can be imaged together before their spectra overlap, and every extra channel adds imaging time and cost. If some channels could be predicted from the others, they could be freed for new stains in future screens: more information for the same cost.

In this Part, the four fluorescent channels and a brightfield image were taken everywhere, but we **held out the lipid (BODIPY) and mitochondria (MitoTracker) channels** of the cells in the validation and test regions. For each of these cells, you predict the two held-out channels from its **nucleus (Hoechst)** and **actin/membrane (Phalloidin/WGA)** channels, its **brightfield** image[^1], and its **condition**.

## Problem Statement

For every cell to predict, you receive a crop of its three observed channels, and you predict a crop of its two held-out channels:

| Image                  | Shows                        | Role        |
| ---------------------- | ---------------------------- | ----------- |
| Hoechst                | DNA (nucleus)                | **Input**   |
| Phalloidin / WGA       | Actin, outer membrane, Golgi | **Input**   |
| Brightfield (no stain) | Overall shape of the cell    | **Input**   |
| BODIPY                 | Lipid droplets               | **Predict** |
| MitoTracker Red        | Mitochondria                 | **Predict** |

The cells are Hep3B, a human liver cell line. They grow on two plates, one in normal oxygen (**normoxia**) and one in low oxygen (**hypoxia**), and on each plate at three levels of [**free fatty acids** (FFA)](#user-content-fn-2)[^2]: none (**baseline**), a low dose and a high dose. That makes six conditions. Each well holds a single condition, and the condition of every cell is given. No gene is turned down in this Part.

The data holds **721,869 cells** from 108 wells (54 per plate).

Your predictions are compared to the real cells on two leaderboards:

1. **Pixels**: are the predicted intensities right?
2. **Embeddings**: does each predicted cell look like the real one, to a vision model and to biological measurements of its lipid droplets and mitochondria?

Each leaderboard is ranked on one combined score.

## Timeline

* **Start**: December 21, 2026, 16:00 UTC
* **Leaderboard refresh**: every Monday at 16:00 UTC, the first on December 28, 2026
* **Submission deadline**: March 1, 2027, 16:00 UTC
* **Selection deadline**: March 3, 2027, 16:00 UTC
* **Final evaluation on the test cells**: around March 17, 2027

<figure><img src="../../../.gitbook/assets/timeline-part-1 (2).png" alt="Part 1 on a calendar: start on December 21, 2026, submission deadline on March 1, 2027, final evaluation around March 17, 2027, late submissions until July 15, 2027"><figcaption><p>The dates of Part 1. After the submission deadline, Part 1 stays open for late submissions until the competition ends.</p></figcaption></figure>

After the submission deadline of Part 1, you can keep submitting until the end of the competition, on July 15, 2027: **late submissions**. They let you keep improving your model and compare it with the others, for example while you work on the next Parts, but **no prize is awarded** for them.

## Dataset

### Cells and crops

The wells were imaged with a Phenix spinning-disk confocal microscope (20× objective, NA 1.0). Every channel is a **single focal plane**, not a projection of several planes. The fields of view were then stitched into one image per well with [ASHLAR](https://github.com/labsyspharm/ashlar) v1.20.0, aligned on the Hoechst channel, with a flat-field correction and no background subtraction.

Software finds every cell and its nucleus in the well images: this is called segmentation[^3]. Each cell is then a **crop of 256 × 256 pixels, 76** [**µm**](#user-content-fn-4)[^4] **wide, centered on the cell**. A crop holds:

* the channels and the brightfield image, as raw intensity counts[^5], padded with zeros past the edge of the well image;
* the **cell mask**: the pixels of this cell, without its neighbors;
* the **nucleus mask**: the pixels of the cell that belong to a nucleus.

Some cells are left out of the data:

* cells larger than their crop (more than 5% of the cell falls outside it);
* cells whose nucleus does not fit entirely in their crop;
* cells more than 2.7 mm from the center of the well image;
* cells that cross the border between the training region and a validation or test column (see below).

<figure><img src="../../../.gitbook/assets/cell-crop.png" alt="The four channels, the masks and a composite of one FFA cell"><figcaption><p>One training cell exposed to free fatty acids; the dashed line is its cell mask. Hoechst and Phalloidin/WGA are given for every cell; the two channels to predict are hidden for the cells to infer. The brightfield image is not shown.</p></figcaption></figure>

### Training, validation and test regions

Each well is divided into three kinds of regions. Validation and test regions are full-height columns of the well, each holding many cells; the rest of the well is training. About 20% of the cells are in the validation and test regions.

* **Training**: all channels are released.
* **Validation**: the channels to predict are hidden. Validation cells make the **public leaderboard** during the competition.
* **Test**: the channels to predict are hidden. Test cells make the **private leaderboard**, which decides the final ranking.

<figure><img src="../../../.gitbook/assets/regions (1).png" alt="The regions of one well: training, a validation column and a test column, with every cell at its center and the cells left out in gray"><figcaption><p>The regions of one well, with every cell at its center. The gray cells are left out, most of them beyond the dashed circle.</p></figcaption></figure>

Cells that cross the border between two regions were removed, so every cell lies entirely in one region. The crop of a training cell near a column can still overlap a hidden region: the hidden channels are set to **0** there, and on every pixel of a cell to predict. A `visible` mask tells you which pixels are released. The training cell itself is always fully released. The removed cells were erased from the images too: all their channels are 0 and `visible` is `False`, so they can leave a black patch in the crop of a neighbor.

### Dataset sizes

The data comes in three sizes. The directories and files are the same in all of them: only the number of wells files and cells changes.

<table><thead><tr><th width="140">Size</th><th>Colab Small</th><th>Colab Large</th><th>Local Large</th></tr></thead><tbody><tr><td>Name in the commands</td><td><code>small</code></td><td><code>default</code></td><td><code>large</code></td></tr><tr><td>Wells files</td><td>1: 6 wells, one per condition</td><td>18: all 108 wells</td><td>18: all 108 wells</td></tr><tr><td>Training cells</td><td>32,710</td><td>578,262</td><td>578,262</td></tr><tr><td>Cells to infer</td><td>The validation cells of these 6 wells: 2,457</td><td>All the validation cells: 73,608</td><td>All the validation <strong>and test</strong> cells: 143,607</td></tr><tr><td>Download</td><td>~6 GB</td><td>~110 GB</td><td>~110 GB</td></tr><tr><td>Use it to</td><td>Get started in a notebook</td><td>Develop a code submission</td><td>Submit predictions computed on your own machine</td></tr></tbody></table>

### Files

```bash
data/
├── wells/                   # the images, 6 whole wells per file
│   ├── wells-00.tif
│   └── ...
├── train/                   # the training cells
│   ├── cells.csv            # one row per cell: cell_id, plate, well, label, y, x, condition, file
│   ├── embeddings/          # float32 [N, 384]  DINOv2 embedding of each fluorescent channel, one file per channel
│   └── features.parquet     # cell_id and the 23 handcrafted features of each cell
├── infer/                   # the cells to predict
│   ├── cells.csv            # same columns
│   └── embeddings/          # the embeddings of Hoechst and Phalloidin/WGA only
├── dinov2-small/            # the DINOv2 model
├── feature-models/          # the two classifiers that find the lipid droplets and the mitochondria
└── intensity_limits.json    # the fixed intensity limits of the embedding metric
```

The images are not cut into crops in advance: crops overlap, so whole wells take much less space.

{% hint style="info" %}
You rarely need these files directly. `crunch_tools.load_data()` returns the same datasets that your `train()` and `infer()` functions receive (see [Interface](crunch-1.md#interface)). To read them yourself, see [Advanced](crunch-1.md#reading-the-data-yourself).
{% endhint %}

### Precomputed embeddings

For every cell, we release the [DINOv2](https://github.com/facebookresearch/dinov2) embeddings computed by the scoring code: of the four fluorescent channels for the training cells, and of Hoechst and Phalloidin/WGA for the cells to predict. We also release the [handcrafted features](crunch-1.md#handcrafted-features) of the training cells (`train/features.parquet`). You can compute both on your own predicted crops, exactly like the scorer, with the [competition's package](crunch-1.md#python-package).

## Scoring

**Only the cell counts.** Before anything is measured, every pixel **outside the cell mask** is set to 0, in your predicted crop and in the real one alike. Those pixels never change your score, and you can leave them at 0.

<figure><img src="../../../.gitbook/assets/cell-mask-rule.png" alt="A predicted crop, the cell mask, and the crop that is saved and scored: only the pixels inside the cell"><figcaption><p>What happens to a predicted crop: only the pixels inside the cell mask are saved and scored. Here, a real crop stands in for a prediction.</p></figcaption></figure>

Every score is computed for each cell and each predicted channel, then averaged over the cells and over the two channels. _Higher is better._ The code of every metric is [public](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/scoring.py).

### Pixel leaderboard

Three measures compare your predicted pixels with the real ones, inside the cell, with intensities divided by 65,535: the [mean absolute error](https://en.wikipedia.org/wiki/Mean_absolute_error) (MAE), the [root mean squared error](https://en.wikipedia.org/wiki/Root_mean_square_deviation) (RMSE) and the [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) (cos). Each becomes a part score from -1 to 1: **1 for an exact prediction**, and **0 for a trivial one**, a cell filled with a single well-chosen value:

$$
S_\text{MAE} = 1 - \frac{\text{MAE}}{\text{MAE}_\text{median}} \qquad
S_\text{RMSE} = 1 - \frac{\text{RMSE}}{\text{RMSE}_\text{mean}} \qquad
S_\text{cos} = \frac{\cos - \cos_\text{const}}{1 - \cos_\text{const}}
$$

* The reference errors $$\text{MAE}_{\text{median}}$$ and $$\text{RMSE}_{\text{mean}}$$ are those of filling the cell with the median, or the mean, intensity of this channel over the training cells.
* The reference cosine $$\cos_{\text{const}}$$ is the cosine of the real cell with any constant image, except 0 everywhere.
* A prediction worse than the trivial one scores below 0, down to -1 (twice the error of the trivial one): each part score is clipped to \[-1, 1].
* A cell whose real crop is flat inside its mask has no $$S_\text{cos}$$, as any constant image is then exact: it is left out of the average of $$S_\text{cos}$$.

The pixel score is their mean:

$$
S_\text{pixel} = \frac{S_\text{MAE} + S_\text{RMSE} + S_\text{cos}}{3}
$$

### Embedding leaderboard

This leaderboard asks whether your predicted cell looks like the real one, in two ways: to a vision model (DINOv2), and to measurements that biologists use (the handcrafted features). Its score is the mean of both:

$$
S_\text{embedding} = \frac{S_\text{DINOv2} + S_\text{features}}{2}
$$

#### DINOv2

An [embedding](https://en.wikipedia.org/wiki/Embedding_\(machine_learning\)) is a list of numbers that a vision model computes from an image: cells that look alike to the model get similar embeddings. We use DINOv2, a model trained on millions of images, to compare how your predicted cells look with how the real ones look.

DINOv2 is a [vision transformer](https://en.wikipedia.org/wiki/Vision_transformer). It cuts the image into small patches of 14 × 14 pixels and turns each patch into a list of numbers, called a _token_. It also adds one extra token that belongs to no patch: the **CLS token** (for "classification"). Layer after layer, the CLS token gathers information from all the patches, so at the end it summarizes the whole image. Its final value, 384 numbers, is the embedding.

Before embedding, each crop is prepared in the same way:

1. every pixel outside the cell mask is set to 0;
2. the intensities are scaled to \[0, 1] with fixed limits (`intensity_limits.json`);
3. the image is resized to 224 × 224 pixels and normalized like the images DINOv2 was trained on.

The average embedding $$\mu$$ of the training cells is subtracted first, so that predicting an average cell scores 0:

$$
S_\text{DINOv2} = \frac{1}{N} \sum_{i=1}^{N} \cos\left(\hat{e}_i - \mu,\; e_i - \mu\right)
$$

where $$\hat{e}_i$$ and $$e_i$$ are the embeddings of the predicted and real crops of cell $$i$$.

#### Handcrafted features

Biologists describe lipid droplets and mitochondria with measurements: how many droplets a cell holds and how large they are, how much of the cell the mitochondria cover, whether they are long or fragmented, how branched they are. The scoring code measures **23 of them** on each cell: 9 on BODIPY and 14 on MitoTracker. It finds the droplets and the mitochondria with [ilastik](https://www.ilastik.org/) pixel classifiers trained by the Eric and Wendy Schmidt Center at the Broad Institute.

Each feature is standardized, so that every feature counts equally: a logarithm first for the skewed ones, then its median over reference cells is subtracted and the result divided by its spread, and clipped to \[-8, 8]. $$S_\text{features}$$ is then the cosine between the features of your predicted cell and those of the real cell, for each channel. A few real cells have no measurable feature in a channel: they are left out of this average.

A missing feature (`NaN`) counts as the median, except for the 6 features marked with 0 in the table below. There, it means that no droplet was found, so it counts as 0.

<details>

<summary>The 23 features</summary>

The cytoplasm is the cell without its nucleus. Droplets and mitochondria are those found by the classifiers; _bright_ is a BODIPY intensity above a fixed threshold.

| Feature                                         | What it measures                                                                                       | If missing |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------- |
| **BODIPY**                                      |                                                                                                        |            |
| `Unmix_BODIPY_Cyto_Mean`                        | Mean intensity in the cytoplasm, in counts                                                             | median     |
| `Unmix_LD_AreaFractionCyto`                     | Share of the cytoplasm covered by droplets                                                             | 0          |
| `Thr_BODIPY_BrightAreaFrac_Cyto`                | Share of the cytoplasm that is bright                                                                  | median     |
| `Thr_LD_MeanArea_um2`                           | Mean area of the bright spots, in µm²                                                                  | 0          |
| `LD_Area_um2_p90`                               | Area of the large droplets (90th percentile), in µm²                                                   | 0          |
| `Unmix_LD_LargeAreaFraction`                    | Share of the droplet area that is in large droplets (over about 4 µm²)                                 | 0          |
| `LD_CountPer100um2Cyto`                         | Number of droplets per 100 µm² of cytoplasm                                                            | median     |
| `Thr_LD_Count`                                  | Number of bright spots                                                                                 | 0          |
| `NucLipid_AreaFrac`                             | Share of the nucleus that is bright                                                                    | 0          |
| **MitoTracker**                                 |                                                                                                        |            |
| `Cytoplasm_MitoTracker_Intensity_MeanIntensity` | Mean intensity in the cytoplasm, in counts / 65,535                                                    | median     |
| `Mito_CV_cyto`                                  | How uneven the intensity is in the cytoplasm (standard deviation / mean)                               | median     |
| `Cytoplasm_MitoTracker_Granularity_1` to `_4`   | Texture: how much of the signal is in structures of each size, from the finest (1) to the coarsest (4) | median     |
| `Cell_MitoTracker_Intensity_MassDisplacement`   | Distance between the center of the signal and the center of the cell, in pixels                        | median     |
| `v2_Mito_AreaFractionCyto`                      | Share of the cytoplasm covered by mitochondria                                                         | median     |
| `v2_Mito_FragmentCountPer100um2Cyto`            | Number of separate fragments per 100 µm² of cytoplasm                                                  | median     |
| `v2_Mito_FragmentArea_um2_mean`                 | Mean area of a fragment, in µm²                                                                        | median     |
| `v2_Mito_LargestFragmentShare`                  | Share of the mitochondria area that is in the largest fragment                                         | median     |
| `v2_Mito_SkeletonLengthPerFragment_um`          | Mean length of a fragment, along its center lines, in µm                                               | median     |
| `v2_Mito_BranchPerFragment`                     | Mean number of branch points of a fragment                                                             | median     |
| `v2_Mito_Elongation_mean`                       | How elongated the fragments are (length / width)                                                       | median     |

</details>

#### You submit the embeddings and the features

Your submission includes the DINOv2 embeddings and the handcrafted features of your predicted cells (see [Output](crunch-1.md#output)). You can compute them from your predicted crops, or predict them directly with a dedicated model.

The U-Net quickstarter does the first, with the [competition's package](crunch-1.md#python-package). This only needs your predicted BODIPY and MitoTracker, and the cell and nucleus masks.

### Public and private leaderboards

* During the competition, submissions are scored on the **validation** cells, and the public leaderboards are refreshed every week: your scores appear at the next refresh, not when your run ends. If you submitted predictions, only the validation cells of your file are scored.
* After the submission deadline, the **test** cells are scored once: code submissions are re-run on them, and for prediction submissions the test cells of the file are scored. The private leaderboards decide the final ranking.
* **Only the run you select is evaluated on the test cells**, whether it comes from code or from predictions ([why a run, and not a submission?](https://docs.crunchdao.com/competitions/participate#why-a-run-and-not-a-submission)). One run counts for both leaderboards. [Select it](https://docs.crunchdao.com/competitions/participate#select) before the selection deadline; if you do not, your last successful run is used.
* Selecting a run does not change the public leaderboards: they show your best scores, not those of the run you selected.
* On each leaderboard, only scores better than the baseline are eligible for a prize. The baseline is given by the U-Net quickstarter, with its default parameters. You can win a prize on both leaderboards.

## Python package

[`crunch-broad-liver-1`](https://github.com/crunchdao/crunch-broad-liver-1) is a small Python package with the code that is the same for everyone. Using it is optional, and the quickstarters already do.

| To                                                                 | Use                                                                                                                                                                   |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compute the DINOv2 embeddings of your predictions                  | [`DinoEmbedder`](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/embedding.py)                                                     |
| Measure their handcrafted features, with the Schmidt Center's code | [`FeatureExtractor`](https://github.com/crunchdao/crunch-broad-liver-1/tree/master/crunch_broad_liver_1/feature_extraction), or `FeatureExtractorPool` for many cells |
| Write the three prediction files                                   | [`PredictionFilesWriter`](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/_prediction.py)                                          |
| Score your predictions on training cells                           | [`LocalScorer`](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/scoring.py)                                                        |
| Type your functions                                                | [`Cell`, `TrainingCell`, `CellDataset`, `PredictionWriter`](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/_interface.py)         |

```bash
pip install crunch-broad-liver-1
```

{% hint style="info" %}
Measuring the handcrafted features needs two more packages that are not on PyPI. [Install them](https://github.com/crunchdao/crunch-broad-liver-1#install) with pip on Linux, Colab and Kaggle, or with conda on Mac and Windows. Everything else works without them.
{% endhint %}

## Submission

There are two ways to submit. Both need a [method description](crunch-1.md#method-description).

<table><thead><tr><th width="171">Method</th><th>Code</th><th>Predictions</th></tr></thead><tbody><tr><td>You submit</td><td>A notebook or a script with <code>train()</code> and <code>infer()</code></td><td>The three prediction files, computed on your own machine</td></tr><tr><td>Validation cells</td><td>Predicted by your code, in the cloud</td><td>Included in your file</td></tr><tr><td>Test cells</td><td>Predicted by your code, re-run in the cloud after the deadline</td><td>Included in your file from the start</td></tr><tr><td>Data to download</td><td><code>small</code> is enough: the cloud has the full data. <code>default</code> to train on your own machine</td><td><code>large</code></td></tr><tr><td>Expected Size</td><td>~4 GB</td><td>~7.5 GB</td></tr></tbody></table>

Either way, the prediction files must not exceed **12 GiB** in total. This replaces the [general limit](https://docs.crunchdao.com/competitions/participate/resources-limit) of 5 GB.

You can make at most **5 submissions per day** (UTC days) and at most **10 successful submissions per week**. A week is the time between two leaderboard refreshes, from Monday 16:00 UTC to the next Monday 16:00 UTC. Failed submissions do not count toward the weekly limit; once you reach it, you can submit again the next week.

New to the platform? [The documentation](https://docs.crunchdao.com/competitions/participate) explains every step: registering, setting up a notebook or a script, testing, submitting and running in the cloud. Start from the [page of the competition](https://hub.crunchdao.com/competitions/broad-liver-1), where you also accept the [rules](https://hub.crunchdao.com/competitions/broad-liver-1/rules).

### Output

Both ways produce the same three files:

#### `prediction_images.tar`

A [TAR](https://en.wikipedia.org/wiki/Tar_\(computing\)) archive with one [gzip](https://en.wikipedia.org/wiki/Gzip)-compressed [TIFF](https://en.wikipedia.org/wiki/TIFF) image per cell, one for each of your predicted crops.

```
prediction_images.tar
├── <cell_id>.tif.gz     # uint16 [2, 256, 256]: BODIPY, then MitoTracker
├── <cell_id>.tif.gz
├── ...
└── <cell_id>.tif.gz     # one file per cell to infer
```

* Each crop is centered like the input crops, in raw intensity counts.
* **Only the pixels inside the cell mask are kept**: every pixel outside it is set to 0.
* The TIFF itself must not be compressed: gzip already does it.
* The archive has no directories: the name of a file is only `<cell_id>.tif.gz`.
* The theoretical maximum size of a `.tif.gz` file is about 263 KB; files over 288 KiB are refused. With only the cell kept, most files are much smaller.

#### `prediction_embedding.parquet`

DINOv2 embeddings of your predicted crops.

The columns must be:

* `cell_id`: each cell to infer appears exactly once
* `BODIPY_0` to `BODIPY_383` and `MitoTracker_0` to `MitoTracker_383`: the 384 numbers of each embedding (float32)

{% hint style="info" %}
Embeddings must be finite numbers.
{% endhint %}

#### `prediction_features.parquet`

Handcrafted features of your predicted crops.

The columns must be:

* `cell_id`: each cell to infer appears exactly once
* the 23 features, named like the columns of `train/features.parquet` (float64)

{% hint style="info" %}
A feature can be `NaN` if you cannot predict it (it then [counts as the median, or as 0](crunch-1.md#handcrafted-features)), but never infinite.
{% endhint %}

### Option 1: Code

#### Interface

{% code title="Python Notebook Cell" %}
```python
from crunch_broad_liver_1 import Cell, CellDataset, PredictionWriter, TrainingCell


def train(
    dataset: CellDataset[TrainingCell],
    model_directory_path: str,
) -> None:
    # fit your model on the training cells, then save it in `model_directory_path`
    ...


def infer(
    dataset: CellDataset[Cell],
    prediction_writer: PredictionWriter,
    model_directory_path: str,
) -> None:
    # load your model from `model_directory_path`
    model = ...

    for cell in dataset:
        image = model.predict(cell.inputs, cell.condition)  # [2, 256, 256]
        embedding = ...  # [2, 384]: the DINOv2 embeddings of your predicted BODIPY and MitoTracker
        features = ...  # [23]: the handcrafted features of your prediction

        prediction_writer.write(cell.cell_id, image, embedding, features)
```
{% endcode %}

Good to know:

* `prediction_writer.write()` saves each cell to disk immediately, so memory use stays flat however many cells there are. It sets the pixels outside the cell to 0, and writes the [three files](crunch-1.md#output) once `infer()` returns.
* Write **every cell exactly once**: writing a cell twice, or a cell that is not in the dataset, raises an error at once. A missing cell is reported at the end: the files are written without it, and the platform refuses them.
* `image` is either in counts / 65,535 (decimal numbers, like `target`) or in raw counts (`uint16`).
* NumPy arrays and PyTorch tensors both work.

Each `cell` holds:

<table><thead><tr><th width="160">Attribute</th><th>Content</th></tr></thead><tbody><tr><td><code>cell_id</code></td><td>its name, for example <code>normoxia-r01c02-6</code></td></tr><tr><td><code>condition</code></td><td>0 to 2: normoxia with no, low or high FFA; 3 to 5: the same in hypoxia</td></tr><tr><td><code>inputs</code></td><td>float32 [3, 256, 256]: Hoechst, Phalloidin/WGA and brightfield, in counts / 65,535</td></tr><tr><td><code>cell_mask</code>,<br><code>nucleus_mask</code></td><td>bool [256, 256]: the pixels of the cell, and those of them that belong to a nucleus</td></tr><tr><td><code>target</code></td><td>training cells only, float32 [2, 256, 256]: BODIPY and MitoTracker, in counts / 65,535, 0 where not released</td></tr><tr><td><code>visible</code></td><td>training cells only, bool [256, 256]: the pixels where <code>target</code> is released</td></tr></tbody></table>

A `dataset` also gives the rows of `cells.csv` (`dataset.metadata`), the [embeddings and the features](crunch-1.md#precomputed-embeddings) (`dataset.embeddings["Hoechst"]`, `dataset.features`), and one cell by its name (`dataset["normoxia-r01c02-6"]`). Everything is described in [`_interface.py`](https://github.com/crunchdao/crunch-broad-liver-1/blob/master/crunch_broad_liver_1/_interface.py).

The cells are cut from the wells files only when you ask for them, so a dataset takes almost no memory.

A dataset can be indexed by position, so it plugs straight into a PyTorch `DataLoader`. Batches come out as the same objects, with stacked arrays:

```python
loader = torch.utils.data.DataLoader(dataset, batch_size=64, shuffle=True, num_workers=4)

for batch in loader:
    batch.inputs  # torch.Tensor [64, 3, 256, 256]
```

The workers (`num_workers`) only work on Linux (the cloud, Colab and Kaggle included).

#### Pretrained models

You can train on your own machine and submit the weights with your code: upload them in the `resources/` directory with your notebook, and make `train()` do nothing. Your functions receive this directory as `model_directory_path`.

If these weights come from the `small` data, they are likely not good enough. Keep `train()` able to train instead, and set **Force first train?** to _Yes_ when you create the run: the cloud then trains your model again on the full data before `infer()`.

#### Embeddings and features

To embed and measure your predictions, `infer()` needs the DINOv2 model and the two classifiers of the features. Add these two parameters, and the platform gives you their paths:

```python
import crunch_broad_liver_1  # [feature-extraction]
from crunch_broad_liver_1 import Cell, CellDataset, PredictionWriter
from crunch_broad_liver_1.embedding import DinoEmbedder
from crunch_broad_liver_1.feature_extraction import FeatureExtractorPool


def infer(
    dataset: CellDataset[Cell],
    prediction_writer: PredictionWriter,
    model_directory_path: str,
    dino_directory_path: str,
    feature_models_directory_path: str,
) -> None:
    # the pool only measures the features: start it before loading a model on the GPU
    with FeatureExtractorPool(feature_models_directory_path) as feature_extractor:
        # used here, not by the processes of the pool
        embedder = DinoEmbedder(dino_directory_path, device="cuda")

        images = ...  # uint16 [N, 2, 256, 256]: the predicted BODIPY and MitoTracker of N cells, in raw counts
        cell_masks = ...  # bool [N, 256, 256]: their `cell.cell_mask`
        nucleus_masks = ...  # bool [N, 256, 256]: their `cell.nucleus_mask`
        embeddings = embedder.embed_targets(images, cell_masks)  # [N, 2, 384]
        features = feature_extractor.measure(images, cell_masks, nucleus_masks)  # [N, 23]
```

The comment `# [feature-extraction]` is important, don't remove it: it tells the platform to install what measures the features.

#### Local testing

`crunch_tools.test()` runs your `train()` and `infer()` on your machine, exactly like the cloud does (in a script: `crunch test`), and saves the [three files](crunch-1.md#output) in `prediction/`.

The cells to infer have no released target, so to score your model locally, set `LOCAL_TEST_PERCENT` to keep part of the training cells aside:

```python
LOCAL_TEST_PERCENT = 0.1  # 10% of the training cells, only used by crunch_tools.test()
```

* In each well, the training cells of a band at the top of the image, holding that share of the well's training cells, are kept aside.
* `train()` does not see them, and their target pixels are hidden in the crops of their neighbors too, so nothing leaks.
* `infer()` predicts them instead of the cells to infer.
* With 0, or without the variable, `infer()` predicts the cells to infer, as in the cloud.

`LocalScorer` then [scores these predictions](https://github.com/crunchdao/crunch-broad-liver-1#score-it-locally) with the metrics of both leaderboards. The quickstarters show how.

### Option 2: Predictions

Get the setup command on the [page of the competition](https://hub.crunchdao.com/competitions/broad-liver-1), with the size _Local Large_: it creates your project and downloads the `large` dataset (the other sizes do not have the test cells, and their predictions are refused). Then predict **every cell to infer** (validation and test), and upload the three prediction files with your method description. Only the validation cells are scored during the competition, and the test cells after the deadline.

`PredictionFilesWriter` writes the three files. It works like the `prediction_writer` of `infer()`, with the same checks:

```python
import crunch
from crunch_broad_liver_1 import PredictionFilesWriter

crunch_tools = crunch.load_notebook(__name__)  # works in a script too!

train_dataset, infer_dataset = crunch_tools.load_data()

with PredictionFilesWriter("prediction", infer_dataset) as prediction_writer:
    for cell in infer_dataset:
        ...  # predict the cell, as in infer()
        prediction_writer.write(cell.cell_id, image, embedding, features)
```

If you already have `train()` and `infer()`, `crunch_tools.test()` writes the same files for you, with `LOCAL_TEST_PERCENT = 0`. Every local test writes to `prediction/` again: once your files are ready, do not run another test before you send them.

You can also [write them without the package](https://github.com/crunchdao/crunch-broad-liver-1#want-to-do-it-manually), as long as they follow the [format](crunch-1.md#output).

Add your [`Method description.md`](crunch-1.md#method-description) to the `prediction/` directory of your project, next to the three files, then send them:

```bash
crunch push-prediction
```

Leave only these four files in the directory: any other file is refused. The platform then checks them against the validation and test cells.

### Method description

Every submission must include a `Method description.md` file with three sections. Use exactly these titles (`# Method Description`, for example), and write at least five sentences in each:

1. **Method Description**: how your model works, and how you derive the predictions from it.
2. **Rationale**: why you chose this approach.
3. **Data and Resources Used**: the datasets, pretrained models and other resources you used.

Notebook users write it in a Markdown cell of the notebook, as shown at the end of each quickstarter. In a script submission, the file is next to `main.py`. For a prediction submission, it is a file in the `prediction/` directory, next to the three prediction files. It must be provided with the submission: changing it later means submitting again. The Schmidt Center reviews every method description at the end of the competition.

## Methodology Suggestions

* **Image-to-image networks**: [U-Nets](https://en.wikipedia.org/wiki/U-Net) and their variants are a strong start. Try deeper networks or add attention.
* **Losses beyond MSE**: a mean squared error blurs fine structures such as lipid droplets and mitochondria. Perceptual, adversarial or embedding-based losses can keep them sharp.
* **Use the condition**: fatty acids, for example, change how much fat the cells store. Feed the condition to your model.
* **Generative models**: diffusion models or GANs can produce realistic textures instead of blurry averages.
* **Pretrained encoders**: DINOv2 or other vision models, fine-tuned or frozen, as feature extractors.
* **Outside data and models**: allowed if they are disclosed in your method description (see [External Resources](./#external-resources)).

## Advanced

You do not need this section to take part.

### Reading the data yourself

For example, to use larger crops. `dataset.wells_directory` is where the wells files are, also in the cloud. Each file is a [BigTIFF](https://en.wikipedia.org/wiki/TIFF#BigTIFF) holding three images per well:

<table><thead><tr><th width="121">Image</th><th width="160">Type</th><th>Content</th></tr></thead><tbody><tr><td><code>image</code></td><td>uint16 [H, W, 5]</td><td>Hoechst, Phalloidin/WGA, brightfield, BODIPY, MitoTracker</td></tr><tr><td><code>labels</code></td><td>uint32 [H, W, 2]</td><td>the number of the cell at each pixel, then the number of its nucleus (0 for none)</td></tr><tr><td><code>visible</code></td><td>uint8 [H, W]</td><td>1 where BODIPY and MitoTracker are released</td></tr></tbody></table>

* BODIPY and MitoTracker are 0 outside the training regions and on the cells to predict, and every pixel far from all the cells is 0.
* The description of each image says which one it is: `{"plate": "normoxia", "well": "r01c02", "kind": "image"}`.
* In `cells.csv`, `file` is the wells file of the cell, `y` and `x` the position of its center in the well image, in pixels, and `label` its number in `labels`.
* Reading them with `tifffile` needs the `imagecodecs` package. The [competition's package](crunch-1.md#python-package) installs it.
* Rows of the `.npy` files in `embeddings/` follow the order of `cells.csv`.

The U-Net quickstarter cuts a crop from a wells file by hand. A few things to know:

* Your prediction must stay 256 × 256.
* With `DataLoader` workers, open the file in each worker.
* `LOCAL_TEST_PERCENT` only hides the pixels that `dataset` gives you: in the files, the targets of the cells kept aside are still visible.

### Predicting the features directly

Keep the predicted features at 0 or above: a negative value can count as missing. Only `Cytoplasm_MitoTracker_Granularity_1` can really be negative.

### Using scripts

* Code submission: write `crunch-broad-liver-1[feature-extraction]` in `requirements.txt`. The comment after the import only works in notebooks.
* On Mac and Windows, create a `FeatureExtractorPool` under `if __name__ == "__main__":`.

## FAQ

<details>

<summary>Do I need to enter Part 1 to join the next Parts?</summary>

No. Every Part can be joined on its own. Models built here are a good starting point for Part 2, which predicts the same channels for unseen genetic perturbations.

</details>

<details>

<summary>Can I submit both code and predictions?</summary>

Yes, as separate submissions. Only the one you select is evaluated on the test cells.

</details>

<details>

<summary>Why do training targets contain zeros?</summary>

A training cell near a validation or test region has part of its crop inside that region, or over a cell to predict, where the hidden channels are not released. Those pixels are set to 0 and marked `False` in `visible`. So are the pixels of the cells removed at the border of a region, in all their channels. Leave them out of your loss.

</details>

<details>

<summary>Does my score depend on the pixels outside the cell?</summary>

No. Every pixel outside the cell mask is set to 0 before any score is computed, in your crop and in the real one alike. You can leave them at 0.

</details>

<details>

<summary>Can I use external data and pretrained models?</summary>

Yes, if you have the right to use them. However, you have to disclose them in your method description (see [External Resources](./#external-resources)).

</details>

[^1]: An image taken with ordinary light passing through the cells, without any dye. It shows their overall shape.

[^2]: Adding fatty acids to the culture overloads the cells with fat, like the liver cells of a person with metabolic liver disease.

[^3]: Done by deep learning models: <a href="https://github.com/MouseLand/cellpose" target="_blank">Cellpose</a> for the cells and <a href="https://github.com/stardist/stardist" target="_blank">StarDist</a> for the nuclei. See <a href="https://en.wikipedia.org/wiki/Image_segmentation" target="_blank">image segmentation</a> on Wikipedia.

[^4]: A micrometer (µm) is a thousandth of a millimeter. One pixel of these images is 0.30 µm.

[^5]: Whole numbers from 0 to 65,535 (`uint16`): how much light the camera received at each pixel.
