# BraTS 2020 Brain Tumor Segmentation

Comparison of three deep-learning models for brain tumor segmentation on multimodal MRI (BraTS 2020): an Attention U-Net, an Attention U-Net with EfficientNet-B3 encoder, and a 3D AIR-UNet ensemble.

Target regions: **WT** (whole tumor), **TC** (tumor core), **ET** (enhancing tumor).

## Models

| Model | Framework | Input | Folder |
|---|---|---|---|
| Attention U-Net | PyTorch | 2D slices | [`models/attention_unet`](models/attention_unet) |
| Attention U-Net + EfficientNet-B3 | TensorFlow/Keras | 2D slices | [`models/attention_efficientnetb3`](models/attention_efficientnetb3) |
| 3D AIR-UNet (full-volume + patch ensemble) | PyTorch | 3D volumes, 128³ | [`models/air_unet_3d`](models/air_unet_3d) |

## Results

All numbers are on held-out test splits. Splits, preprocessing and resolution differ between models, so compare with care.

Test Dice by tumor region:

| Model | WT | TC | ET |
|---|---|---|---|
| Attention U-Net + EfficientNet-B3 (2D) | 0.910 | 0.889 | 0.857 |
| 3D AIR-UNet ensemble (main + patch) | 0.902 | 0.844 | 0.834 |

**Attention U-Net + EfficientNet-B3**, 2D slices:

| Region | Dice | IoU | Precision | Recall |
|---|---|---|---|---|
| WT | 0.910 | 0.835 | 0.949 | 0.874 |
| TC | 0.889 | 0.801 | 0.952 | 0.834 |
| ET | 0.857 | 0.750 | 0.873 | 0.842 |
| Mean | 0.886 | 0.795 | 0.925 | 0.850 |

**3D AIR-UNet ensemble**, computed on volumes resized to 128³ (HD95 in voxels):

| Region | Dice | Precision | Sensitivity | Specificity | HD95 |
|---|---|---|---|---|---|
| WT | 0.902 | 0.924 | 0.881 | 0.999 | 3.00 |
| TC | 0.844 | 0.881 | 0.811 | 1.000 | 2.88 |
| ET | 0.834 | 0.777 | 0.901 | 1.000 | 14.26 |

The main full-volume model alone reaches WT 0.902 / TC 0.843 / ET 0.833 test Dice.

**Attention U-Net**, 2D slices, reported per label class rather than per region: overall Dice 0.642 (NCR/NET 0.586, edema 0.672, ET 0.667). The best checkpoint is from epoch 27, with validation Dice 0.716.

Per-model plots and qualitative predictions are in each model's `results/` folder and notebook outputs.

![EfficientNet-B3 predictions](models/attention_efficientnetb3/results/sample_predictions.png)

## Repository layout

```
.
├── models/
│   ├── attention_unet/              # notebook + results/
│   ├── attention_efficientnetb3/    # notebook + results/ + architecture diagram
│   └── air_unet_3d/                 # data exploration, main, patch, ensemble notebooks
├── requirements.txt
└── LICENSE
```

## Setup

```bash
pip install -r requirements.txt
```

Install the PyTorch build matching your CUDA version from pytorch.org.

## Data

[BraTS 2020](https://www.med.upenn.edu/cbica/brats2020/) via the Kaggle dataset `awsaf49/brats20-dataset-training-validation`. The 2D notebooks were run on Kaggle and default to Kaggle paths; to run elsewhere set `BRATS_DATA_DIR` (folder containing `MICCAI_BraTS2020_TrainingData` cases) and optionally `BRATS_OUTPUT_DIR` before starting Jupyter. The 3D AIR-UNet notebooks download it with `kagglehub` (needs Kaggle API credentials). Data is not included in this repo.

## Pretrained weights

Weights are attached to the [GitHub Releases](../../releases) page, not stored in git. Download and place them at:

- `models/attention_unet/results/best_attention_unet.pth`
- `models/air_unet_3d/checkpoints/*.pt`

## Running

Open a notebook and run all cells. For the 3D AIR-UNet, follow the run order in [`models/air_unet_3d/README.md`](models/air_unet_3d/README.md).

## License

MIT, see [LICENSE](LICENSE). BraTS data is subject to its own terms of use.
