---
description: >-
  Predict the lipid and mitochondria channels of every liver cell from its
  nucleus and actin/membrane channels and its brightfield image.
cover: ../../../.gitbook/assets/banner (4) (1).webp
coverY: 0
---

# Crunch 1 – Predicting held-out fluorescent channels

## Overview

Only a few fluorescent stains can be imaged together before their colors overlap, and every extra channel adds imaging time and cost. If some channels could be predicted from the others, they could be freed for new stains in future screens: more information for the same cost.

In this Part, the four fluorescent channels and a brightfield image were taken everywhere, but we **hide the lipid (BODIPY) and mitochondria (MitoTracker) channels** of the cells in the validation and test regions. For each of these cells, you predict the two hidden channels from its **nucleus (Hoechst)** and **actin/membrane (Phalloidin/WGA)** channels, its **brightfield** image[^1], and its **condition**.

## Problem Statement

For every cell to predict, you receive a crop of its three observed images, and you predict a crop of its two hidden channels:

| Image                  | Shows                        | Role        |
| ---------------------- | ---------------------------- | ----------- |
| Hoechst                | DNA (nucleus)                | **Input**   |
| Phalloidin / WGA       | Actin, outer membrane, Golgi | **Input**   |
| Brightfield (no stain) | Overall shape of the cell    | **Input**   |
| BODIPY                 | Lipid droplets               | **Predict** |
| MitoTracker Red        | Mitochondria                 | **Predict** |

The cells are Hep3B, a human liver cell line. They grow on two plates, one in normal oxygen (**normoxia**) and one in low oxygen (**hypoxia**), and on each plate at three levels of [**free fatty acids** (FFA)](#user-content-fn-2)[^2]: none (**baseline**), a low dose and a high dose. That makes six conditions. Each well holds a single condition, and the condition of every cell is given. No gene is turned down in this Part.

The data holds **740,828 cells** from 108 wells (54 per plate).

Your predictions are compared to the real cells on two leaderboards:

1. **Pixels**: are the predicted intensities right?
2. **Embeddings**: does each predicted cell look like the real one, to a vision model and to biological measurements of its lipid droplets and mitochondria?

Each leaderboard is ranked on one combined score.

## Timeline

* **Start**: December 21, 2026, 16:00 UTC
* **Leaderboard refresh**: every week, TBD
* **Submission deadline**: March 1, 2027, 16:00 UTC
* **Selection deadline**: TBD
* **Final evaluation on the test cells**: TBD

<figure><img src="../../../.gitbook/assets/timeline-part-1.png" alt="Part 1 on a calendar: start on December 21, 2026, submission deadline on March 1, 2027, final evaluation after it, late submissions until July 15, 2027"><figcaption><p>The dates of Part 1. After the submission deadline, Part 1 stays open for late submissions until the competition ends.</p></figcaption></figure>

After the submission deadline of Part 1, you can keep submitting until the end of the competition, on July 15, 2027: **late submissions**. They let you keep improving your model and compare it with the others, for example while you work on the next Parts, but **no prize is awarded** for them.

## Dataset

### Cells and crops

Software finds every cell and its nucleus in the well images: [this is called ](#user-content-fn-3)[^3]segmentation[^3] ([see Wikipedia](https://en.wikipedia.org/wiki/Image_segmentation)). Each cell is then a **crop of 256 × 256 pixels, 76** [**µm**](#user-content-fn-4)[^4] **wide, centered on the cell**. A crop holds:

* the channels and the brightfield image, as raw intensity counts[^5], padded with zeros past the edge of the well image;
* the **cell mask**: the pixels of this cell, without its neighbors;
* the **nucleus mask**: the pixels of its nucleus.

Some cells are left out of the data:

* cells larger than their crop (more than 5% of the cell falls outside it);
* cells whose nucleus does not fit entirely in their crop;
* cells more than 2.7 mm from the center of the well image.

<figure><img src="../../../.gitbook/assets/image (174).png" alt="The four channels, the masks and a composite of one FFA cell"><figcaption><p>One training cell exposed to free fatty acids; the dashed line is its cell mask. Hoechst and Phalloidin/WGA are given for every cell; the two channels to predict are hidden for the cells to infer. The brightfield image is not shown.</p></figcaption></figure>

### Training, validation and test regions

Each well is divided into three kinds of regions. Validation and test regions are full-height columns of the well, each holding many cells; the rest of the well is training. About 20% of the cells are in the validation and test regions.

* **Training**: all channels are released.
* **Validation**: the channels to predict are hidden. Validation cells make the **public leaderboard** during the competition.
* **Test**: the channels to predict are hidden. Test cells make the **private leaderboard**, which decides the final ranking.

<figure><img src="../../../.gitbook/assets/image (175).png" alt="The regions of one well: training, a validation column and a test column, with every cell at its center and the cells left out in gray"><figcaption><p>The regions of one well, with every cell at its center. The gray cells are left out, most of them beyond the dashed circle.</p></figcaption></figure>

A cell belongs to the region its center falls in, so the crop of a training cell near a column can overlap a hidden region. There, the hidden channels are set to **0**, and a `visible` mask tells you which pixels are released.

### Dataset sizes

The data comes in three sizes. The directories and files are the same in all of them: only the number of wells files and cells changes.

<table><thead><tr><th width="140.09423828125">Size</th><th>Colab Small</th><th>Colab Large (default)</th><th>Local Large</th></tr></thead><tbody><tr><td>Wells files</td><td>1: 6 wells, one per condition</td><td>18: all 108 wells</td><td>18: all 108 wells</td></tr><tr><td>Training cells</td><td>33,102</td><td>587,702</td><td>587,702</td></tr><tr><td>Cells to infer</td><td>The validation cells of these 6 wells: 2,656</td><td>All the validation cells: 78,504</td><td>All the validation <strong>and test</strong> cells: 153,126</td></tr><tr><td>Download</td><td>~6 GB</td><td>~110 GB</td><td>~110 GB</td></tr><tr><td>Use it to</td><td>Get started in a notebook</td><td>Develop a code submission</td><td>Submit predictions computed on your own machine</td></tr></tbody></table>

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

The images are not cut into crops in advance: crops overlap, so whole wells take much less space. Each wells file is a [BigTIFF](https://en.wikipedia.org/wiki/TIFF#BigTIFF) holding three images per well:

<table><thead><tr><th width="121.5849609375">Image</th><th width="160.4149169921875">Type</th><th>Content</th></tr></thead><tbody><tr><td><code>image</code></td><td>uint16 [H, W, 5]</td><td>Hoechst, Phalloidin/WGA, brightfield, BODIPY, MitoTracker</td></tr><tr><td><code>labels</code></td><td>[H, W, 2]</td><td>the number of the cell at each pixel, then the number of its nucleus (0 for none)</td></tr><tr><td><code>visible</code></td><td>uint8 [H, W]</td><td>1 where BODIPY and MitoTracker are released</td></tr></tbody></table>

* BODIPY and MitoTracker are 0 outside the training regions, and every pixel far from all the cells is 0.
* In `cells.csv`, `file` is the wells file of the cell, `y` and `x` the position of its center in the well image, in pixels, and `label` its number in `labels`.

Rows of the `.npy` files in `embeddings/` follow the order of `cells.csv`. Open them with `numpy.load(path, mmap_mode="r")` to read them without loading them in memory.

{% hint style="info" %}
You rarely need these files directly. `crunch_tools.load_data()` returns the same datasets that your `train()` and `infer()` functions receive (see [Interface](crunch-1.md#interface)).
{% endhint %}

### Precomputed embeddings

For every cell, we release the [DINOv2](https://github.com/facebookresearch/dinov2) embeddings computed by the scoring code: of the four fluorescent channels for the training cells, and of Hoechst and Phalloidin/WGA for the cells to predict. We also release the [handcrafted features](crunch-1.md#handcrafted-features) of the training cells (`train/features.parquet`). The quickstarter contains the DINOv2 code of the scorer, so you can embed your own predicted crops exactly like the scorer does, and the code that measures the handcrafted features.

## Scoring

**Only the cell counts.** Before anything is measured, every pixel **outside the cell mask** is set to 0, in your predicted crop and in the real one alike. Those pixels never change your score, and you can leave them at 0.

<figure><img src="../../../.gitbook/assets/image (176).png" alt="A predicted crop, the cell mask, and the crop that is saved and scored: only the pixels inside the cell"><figcaption><p>What happens to a predicted crop: only the pixels inside the cell mask are saved and scored. Here, a real crop stands in for a prediction.</p></figcaption></figure>

Every score is computed for each cell and each predicted channel, then averaged over the cells and over the two channels. _Higher is better._

### Pixel leaderboard

Three measures compare your predicted pixels with the real ones, inside the cell, with intensities divided by 65,535: the [mean absolute error](https://en.wikipedia.org/wiki/Mean_absolute_error) (MAE), the [root mean squared error](https://en.wikipedia.org/wiki/Root_mean_square_deviation) (RMSE) and the [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) (cos). Each becomes a part score from -1 to 1: **1 for an exact prediction**, and **0 for a trivial one**, a cell filled with a single value:

$$
S_\text{MAE} = 1 - \frac{\text{MAE}}{\text{MAE}_\text{median}} \qquad
S_\text{RMSE} = 1 - \frac{\text{RMSE}}{\text{RMSE}_\text{mean}} \qquad
S_\text{cos} = \frac{\cos - \cos_\text{const}}{1 - \cos_\text{const}}
$$

* The reference errors $$\text{MAE}_{\text{median}}$$ and $$\text{RMSE}_{\text{mean}}$$ are those of filling the cell with the median, or the mean, intensity of this channel over the training cells.
* The reference cosine $$\cos_{\text{const}}$$ is the cosine of the real cell with any constant image.
* A prediction worse than the trivial one scores below 0, down to -1 (twice the error of the trivial one): each part score is clipped to \[-1, 1].
* A cell whose real crop is flat inside its mask has no $$S_\text{cos}$$, as any constant image is then exact: its pixel score is the mean of the other two.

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

Before embedding, each crop is prepared the same way:

1. every pixel outside the cell mask is set to 0;
2. the intensities are scaled to \[0, 1] with fixed limits (`intensity_limits.json`);
3. the image is resized to 224 × 224 pixels and normalized like the images DINOv2 was trained on.

The average embedding $$\mu$$ of the training cells is subtracted first, so that predicting an average cell scores 0:

$$
S_\text{DINOv2} = \frac{1}{N} \sum_{i=1}^{N} \cos\left(\hat{e}_i - \mu,\; e_i - \mu\right)
$$

where $$\hat{e}_i$$ and $$e_i$$ are the embeddings of the predicted and real crops of cell $$i$$.

#### Handcrafted features

Biologists describe lipid droplets and mitochondria with measurements: how many droplets a cell holds and how large they are, how much of the cell the mitochondria cover, whether they are long or fragmented, how branched they are. The scoring code measures **23 of them** on each cell: 9 on BODIPY and 14 on MitoTracker. It finds the droplets and the mitochondria with [ilastik](https://www.ilastik.org/) pixel classifiers trained by the EWSC at Broad.

Each feature is standardized, so that every feature counts equally: a logarithm first for the skewed ones, then its median over reference cells is subtracted and the result divided by its spread, and clipped to \[-8, 8]. A missing feature counts as the median. $$S_\text{features}$$ is then the cosine between the features of your predicted cell and those of the real cell, for each channel.

#### You submit the embeddings and the features

Your submission includes the DINOv2 embeddings and the handcrafted features of your predicted cells (see [Output](crunch-1.md#output)). You can compute them from your predicted crops, or predict them directly with a dedicated model.

The quickstarter does the first: it computes the embeddings of its predicted crops with the scorer's DINOv2 code, and measures their features with the EWSC's code and classifiers, exactly as they were measured on the real cells. This only needs your predicted BODIPY and MitoTracker, and the cell and nucleus masks.

{% hint style="info" %}
The code that measures the features is in the quickstarter. It needs two packages that are not on PyPI, `vigra` and `fastfilters`. They are already available in the cloud; on Linux, Colab or Kaggle, install our builds (on Windows, use [WSL](https://learn.microsoft.com/en-us/windows/wsl/about)):

`pip install --no-deps --index-url https://wheels.crunchdao.com/simple vigra==1.12.3 fastfilters==0.3.post5`
{% endhint %}

### Public and private leaderboards

* During the competition, submissions are scored on the **validation** cells, and the public leaderboards are refreshed every week. If you submitted predictions, only the validation cells of your file are scored.
* After the submission deadline, the **test** cells are scored once: code submissions are re-run on them, and for prediction submissions the test cells of the file are scored. The private leaderboards decide the final ranking.
* **Only the submission you select is evaluated on the test cells**, whatever its type. Select it before the selection deadline.

## Submission

There are two ways to submit. Both need a [method description](crunch-1.md#method-description).

<table><thead><tr><th width="171.396240234375">Method</th><th>Code</th><th>Predictions</th></tr></thead><tbody><tr><td>You submit</td><td>A notebook or a script with <code>train()</code> and <code>infer()</code></td><td>The three prediction files, computed on your own machine</td></tr><tr><td>Validation cells</td><td>Predicted by your code, in the cloud</td><td>Included in your file</td></tr><tr><td>Test cells</td><td>Predicted by your code, re-run in the cloud after the deadline</td><td>Included in your file from the start</td></tr><tr><td>Data to download</td><td><code>default</code> (or <code>small</code> to start)</td><td><code>large</code></td></tr><tr><td>Expected Size</td><td>~4 GB</td><td>~7.5 GB</td></tr></tbody></table>

Either way, the prediction files must not exceed **12 GiB** in total.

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
* **Only the pixels inside the cell mask are kept**: every pixel outside it is set to 0. `PredictionWriter` does it for you.
* The TIFF itself must not be compressed: gzip already does it.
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
A feature can be `NaN` if you cannot predict it (it then [counts as the median](crunch-1.md#handcrafted-features)), but never infinite.
{% endhint %}

### Option 1: Code

#### Interface

{% code title="Python Notebook Cell" %}
```python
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

We highly suggest this approach because of the following features:

* `prediction_writer.write()` saves each cell to disk immediately, so memory use stays flat however many cells there are. It sets the pixels outside the cell to 0, and writes the [three files](crunch-1.md#output) once `infer()` returns.
* Write **every cell exactly once**: writing a cell twice, or a cell that is not in the dataset, raises an error at once, and a missing cell raises an error at the end.
* `image`, `embedding` and `features` can be NumPy arrays or PyTorch tensors, also on the GPU.

The objects look like this:

```python
class Cell(Protocol):
    cell_id: str
    condition: int               # 0-2 = normoxia baseline, low FFA, high FFA; 3-5 = the same in hypoxia
    inputs: numpy.ndarray        # float32 [3, 256, 256]: Hoechst, Phalloidin/WGA, brightfield, in counts / 65535
    cell_mask: numpy.ndarray     # bool [256, 256]
    nucleus_mask: numpy.ndarray  # bool [256, 256]


class TrainingCell(Cell, Protocol):
    target: numpy.ndarray        # float32 [2, 256, 256]: BODIPY, MitoTracker, in counts / 65535 (0 where not released)
    visible: numpy.ndarray       # bool [256, 256]: pixels where `target` is released


CellType = TypeVar("CellType", bound=Cell, covariant=True)


class CellDataset(Protocol[CellType]):
    metadata: pandas.DataFrame                # the rows of cells.csv, in dataset order
    cell_ids: list[str]
    embeddings: Mapping[str, numpy.ndarray]   # channel name -> float32 [N, 384], in dataset order
    features: pandas.DataFrame                # training cells only: [N, 23], indexed by cell_id

    def __len__(self) -> int: ...
    def __iter__(self) -> Iterator[CellType]: ...
    def __getitem__(self, key: int | str) -> CellType: ...  # by position or by cell_id
    def cell_mask(self, key: int | str) -> numpy.ndarray: ...  # the cell mask alone, faster than the whole cell


class PredictionWriter(Protocol):
    def write(self, cell_id: str, image: numpy.ndarray, embedding: numpy.ndarray, features: numpy.ndarray) -> None:
        """
        - `image`: [2, 256, 256], BODIPY then MitoTracker, either float in counts / 65535 (like `target`) or uint16 counts.
        - `embedding`: [2, 384], or a dict {"BODIPY": [384], "MitoTracker": [384]}.
        - `features`: [23] in the order of `dataset.features.columns`, or a dict {feature name: value}.
        """
```

The cells are cut from the wells files only when you ask for them, so a dataset takes almost no memory. The training cells have embeddings of the four fluorescent channels; the cells to infer, of Hoechst and Phalloidin/WGA only.

A dataset can be indexed by position, so it plugs straight into a PyTorch `DataLoader`. Batches come out as the same objects, with stacked arrays:

```python
loader = torch.utils.data.DataLoader(dataset, batch_size=64, shuffle=True, num_workers=4)

for batch in loader:
    batch.inputs  # torch.Tensor [64, 3, 256, 256]
```

The quickstarter's `infer()` predicts the cells by batches, and measures their features in several processes.

#### Pre-trained models and DINOv2

You can train on your own machine and submit the weights with your code: upload them in the `resources/` directory with your notebook, and make `train()` do nothing.

To use the DINOv2 model of the scorer, add a `dino_directory_path` parameter to `train()` or `infer()`:

```python
def infer(
    dataset: CellDataset[Cell],
    prediction_writer: PredictionWriter,
    model_directory_path: str,
    dino_directory_path: str,
) -> None:
    dino = transformers.AutoModel.from_pretrained(dino_directory_path)
    ...
```

In the same way, `feature_models_directory_path` is the path of the two classifiers that measure the handcrafted features.

#### Local testing

`crunch_tools.test()` runs your `train()` and `infer()` on your machine, exactly like the cloud does, and saves the [three files](crunch-1.md#output) in `prediction/`.

The cells to infer have no released target, so to score your model locally, set `LOCAL_TEST_PERCENT` to keep part of the training cells aside:

```python
LOCAL_TEST_PERCENT = 0.1  # 10% of the training cells, only used by crunch_tools.test()
```

* In each well, the training cells of a band at the top of the image, holding that share of the well's training cells, are kept aside.
* `train()` does not see them, and their target pixels are hidden in the crops of their neighbors too, so nothing leaks.
* `infer()` predicts them instead of the cells to infer.
* With 0, or without the variable, `infer()` predicts the cells to infer, as in the cloud.

The quickstarter then scores these predictions on both leaderboards, and compares them with a simple baseline. It contains the code of every metric, written out in full, so you can read it, debug with it, or adapt it.

### Option 2: Predictions

Download the `large` dataset, predict **every cell to infer** (validation and test), and upload the three prediction files with your method description. Only the validation cells are scored during the competition, and the test cells after the deadline.

To write the three files yourself:

```python
import gzip
import io
import tarfile

import pandas
import pyarrow.parquet
import tifffile

# the images, 0 outside each cell
with tarfile.open("prediction_images.tar", "w") as tar:
    for cell_id, image in my_images:  # image: uint16 [2, 256, 256]
        buffer = io.BytesIO()
        tifffile.imwrite(buffer, image)  # uncompressed TIFF, the default

        # mtime=0: the same image always gives the same bytes (gzip stores the current time otherwise)
        data = gzip.compress(buffer.getvalue(), mtime=0)

        info = tarfile.TarInfo(f"{cell_id}.tif.gz")
        info.size = len(data)
        tar.addfile(info, io.BytesIO(data))

# the embeddings: my_embeddings is float32 [N, 768], BODIPY then MitoTracker, in the order of cell_ids
columns = [f"{channel}_{index}" for channel in ("BODIPY", "MitoTracker") for index in range(384)]
embedding = pandas.DataFrame(my_embeddings, columns=columns)
embedding.insert(0, "cell_id", cell_ids)
embedding.to_parquet("prediction_embedding.parquet", index=False)

# the features: my_features is [N, 23], in the order of the columns of train/features.parquet
feature_names = pyarrow.parquet.read_schema("data/train/features.parquet").names[1:]  # reads only the header, after cell_id
features = pandas.DataFrame(my_features, columns=feature_names)
features.insert(0, "cell_id", cell_ids)
features.to_parquet("prediction_features.parquet", index=False)
```

Once extracted, each image can be read back with `tifffile.imread(gzip.open(path, "rb"))`.

Put the three files and your [`Method description.md`](crunch-1.md#method-description) in the `prediction/` directory of your project, then send them:

```bash
crunch push-prediction
```

Every file of the directory is sent, up to 12 GiB in total. The files are checked on your machine before the upload, then on the platform against the validation and test cells. Only the validation cells are scored during the competition.

### Method description

Every submission must include a `Method description.md` file with three sections. Write at least five sentences in each:

1. **Method Description**: how your model works, and how you derive the predictions from it.
2. **Rationale**: why you chose this approach.
3. **Data and Resources Used**: the datasets, pretrained models and other resources you used.

Notebook users write it in a Markdown cell of the notebook, as shown at the end of the quickstarter. For a prediction submission, it is a file in the `prediction/` directory, next to the three prediction files. It must be provided with the submission: changing it later means submitting again. The EWSC at Broad reviews every method description at the end of the competition.

## Methodology Suggestions

* **Image-to-image networks**: [U-Nets](https://en.wikipedia.org/wiki/U-Net) and their variants are a strong start. Try deeper networks, attention, or more context around each cell.
* **Losses beyond MSE**: a mean squared error blurs fine structures such as lipid droplets and mitochondria. Perceptual, adversarial or embedding-based losses can keep them sharp.
* **Use the condition**: fatty acids, for example, change how much fat the cells store. Feed the condition to your model.
* **Generative models**: diffusion models or GANs can produce realistic textures instead of blurry averages.
* **Pretrained encoders**: DINOv2 or other vision models, fine-tuned or frozen, as feature extractors.
* **Outside data and models**: allowed if they are public and cited (see [External Resources](./#external-resources)).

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

A training cell near a validation or test region has part of its crop inside that region, where the hidden channels are not released. Those pixels are set to 0 and marked `False` in `visible`. Leave them out of your loss.

</details>

<details>

<summary>Does my score depend on the pixels outside the cell?</summary>

No. Every pixel outside the cell mask is set to 0 before any score is computed, in your crop and in the real one alike. You can leave them at 0.

</details>

<details>

<summary>Can I use external data and pretrained models?</summary>

Yes, if they are publicly available, you have the right to use them, and you cite them in your method description (see [External Resources](./#external-resources)).

</details>

[^1]: An image taken with ordinary light passing through the cells, without any dye. It shows their overall shape.

[^2]: Adding fatty acids to the culture overloads the cells with fat, like the liver cells of a person with metabolic liver disease

[^3]: Done by deep learning models: <a href="https://github.com/MouseLand/cellpose" target="_blank">Cellpose</a> for the cells and <a href="https://github.com/stardist/stardist" target="_blank">StarDist</a> for the nuclei.

[^4]: A micrometer (µm) is a thousandth of a millimeter. One pixel of these images is 0.30 µm.

[^5]: Whole numbers from 0 to 65,535 (`uint16`): how much light the camera received at each pixel.
