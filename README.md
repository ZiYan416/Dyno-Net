<div align="center">

#  Dyno-Net
### A Dynamic Feature Extraction Model for Gastrointestinal Polyp Detection

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL%203.0-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-1.8.0%2B-red.svg)]()
[![Conference](https://img.shields.io/badge/Paper-AISTATS%202026-2b9348.svg)](https://proceedings.mlr.press/v300/song26b.html)

[English](README.md) | [简体中文](README.zh-CN.md)

</div>

<br>

> **Abstract:** Gastrointestinal polyps are precursors to colorectal cancer, underscoring the need for accurate early detection. We propose **Dyno-Net**, a dynamic feature extraction framework integrating multi-scale fusion (**DynoFPN**), adaptive convolution (**DynoConv**), and boundary refinement (**RefineDet LSCSBD**).

This repository contains the official PyTorch implementation of the AISTATS 2026 paper: *Dyno-Net: A Dynamic Feature Extraction Model for Gastrointestinal Polyp Detection*.

---

##  Key Contributions & Highlights

Gastrointestinal polyp detection is challenging due to complex morphologies, diverse types, and low tissue contrast. **Dyno-Net** addresses these issues through three novel components:

*   **Enhanced Multi-Scale Fusion (DynoFPN):** Dynamically weights cross-scale features to strengthen the complementary representation of shallow textures and deep semantics.
*   **Adaptive Convolution (DynoConv):** Adaptively aligns convolutional sampling with local contours, specifically targeting hard-to-detect variations.
*   **Adaptive Boundary Refinement (RefineDet LSCSBD):** Models boundary probability distributions and compensates for statistical bias to significantly enhance bounding-box precision.

###  Performance Gains over Baseline
| Metric | Baseline | **Dyno-Net (Ours)** | Improvement |
| :--- | :---: | :---: | :---: |
| **Mean IoU (mIoU)** | 0.68 | **0.81** | `+ 0.13` |
| **Small/Atypical Polyp Detection** | Base | **+17.8%** | `+ 17.8%` |
| **Feature Fusion Efficiency** | Base | **+23.5%** | `+ 23.5%` |

*Figures reported in the [published paper's abstract](https://proceedings.mlr.press/v300/song26b.html), not independently reproduced here.*

---

## Model Architecture

```mermaid
flowchart TD
    I[Input image] --> B[YOLO11 backbone with C3k2_DynoConv]
    B --> P3[P3 feature]
    B --> P4[P4 feature]
    B --> P5[P5 feature]
    P3 --> C[PyramidContextExtraction]
    P4 --> C
    P5 --> C
    C --> F[Multi-scale context outputs]
    P3 --> N[Dynamic feature fusion]
    P4 --> N
    P5 --> N
    F --> N
    N --> O[P3 / P4 / P5 detection features]
    O --> H[Detect_LSCSBD]
    H --> D[Polyp detections]
```

This is a conceptual diagram of the implementation in the [model YAML](Dyno-Net/ultralytics/cfg/models/11/yolo11-Dyno-Net.yaml), not a reproduction of the paper figure or a layer-by-layer tensor graph. The YAML is the authoritative implementation reference: it uses `C3k2_DynoConv` in the backbone, pyramid context extraction and dynamic fusion in the neck, and `Detect_LSCSBD` for the P3–P5 outputs.

## Installation

Clone the repository and enter the nested implementation directory:

```bash
git clone https://github.com/ZiYan416/Dyno-Net.git
cd Dyno-Net/Dyno-Net
conda create -n dynonet python=3.10
conda activate dynonet
python -m pip install -e .
```

Install a PyTorch build compatible with your hardware and CUDA environment if GPU training is required. Use the local editable Ultralytics implementation; installing only upstream Ultralytics does not provide the custom Dyno-Net modules.

## Dataset Preparation

Prepare your own authorized polyp detection dataset in YOLO object detection format. Each image needs a corresponding bounding-box annotation file in the labels directory.

```text
dataset/
└── polyp/
    ├── images/
    │   ├── train/
    │   ├── val/
    │   └── test/
    └── labels/
        ├── train/
        ├── val/
        └── test/
```

Edit [`polyp.yaml`](Dyno-Net/polyp.yaml) in the implementation directory. The committed file contains machine-specific Windows paths; replace them with your own dataset location, for example:

```yaml
path: /absolute/path/to/dataset/polyp
train: images/train
val: images/val
test: images/test
nc: 1
names: ['polyp']
```

Datasets, split definitions and pretrained experiment checkpoints are not supplied by this README. Record dataset versions and splits for reproducible comparisons.

## Quick Start

### Training

The repository's [training script](Dyno-Net/train.py) uses fixed parameters rather than a command-line argument parser. From the implementation directory on Windows, after configuring the dataset:

```bash
python train.py
```

For a portable example on Linux or macOS, save the following as a separate Python script in the implementation directory and run it with Python. Adjust the device and batch size to your hardware.

```python
from ultralytics import YOLO

if __name__ == "__main__":
    model = YOLO("ultralytics/cfg/models/11/yolo11-Dyno-Net.yaml")
    model.train(
        data="polyp.yaml",
        imgsz=640,
        epochs=200,
        batch=16,
        workers=0,
        device=0,
        optimizer="SGD",
        close_mosaic=10,
        single_cls=False,
        cache=False,
        cos_lr=True,
        lr0=0.01,
        amp=True,
        project="runs/train",
        name="exp",
    )
```

| Setting | Repository training configuration |
| :--- | :--- |
| Image size | 640 |
| Epochs | 200 |
| Batch size | 16 |
| Optimizer | SGD |
| Initial learning rate | 0.01 |
| Schedule | Cosine learning rate |
| AMP | Enabled |
| Output | `runs/train/exp` (or an incremented run directory) |

### Evaluation

After training, use the local Ultralytics Python API rather than a nonexistent top-level `val.py` script. Save the example below in the implementation directory; replace the checkpoint path with the actual run output.

```python
from ultralytics import YOLO

if __name__ == "__main__":
    model = YOLO("runs/train/exp/weights/best.pt")
    metrics = model.val(data="polyp.yaml", split="test", imgsz=640, batch=16, device=0)
    print(metrics.results_dict)
```

This reports standard detection metrics from the validator, including precision, recall and mAP. The paper's mIoU and other specialized analysis metrics require their original evaluation protocols; they are not claimed to be reproduced by this command.

### Reproducibility notes

These instructions reflect the checked-in training script and model configuration, not a fresh reproduction of the published experiments. To reproduce the paper exactly, additional artifacts such as the original dataset splits, software versions, random seeds, checkpoints, and specialized evaluation procedures must be established. Record the run configuration and results before comparing against the paper.

---

## Citation

[Official paper (PMLR)](https://proceedings.mlr.press/v300/song26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v300/main/assets/song26b/song26b.pdf)

If this work is useful in your research, please cite:

```bibtex
@InProceedings{pmlr-v300-song26b,
  title = {Dyno-Net: A Dynamic Feature Extraction Model for Gastrointestinal Polyp Detection},
  author = {Song, Zijie and Wan, Jingjing and Meng, Xianchun and Hua, Qingye and Zhu, Wenjie and Chen, Bolun and Shao, Wei},
  booktitle = {Proceedings of The 29th International Conference on Artificial Intelligence and Statistics},
  pages = {208--216},
  year = {2026},
  editor = {Khan, Emtiyaz and Li, Yingzhen and Solin, Arno and Ramdas, Aaditya},
  volume = {300},
  series = {Proceedings of Machine Learning Research},
  month = {02--05 May},
  publisher = {PMLR},
  pdf = {https://raw.githubusercontent.com/mlresearch/v300/main/assets/song26b/song26b.pdf},
  url = {https://proceedings.mlr.press/v300/song26b.html}
}
```

##  License & Acknowledgments

*   **License:** This project is licensed under the **[GNU AGPL-3.0 License](LICENSE)**. This is in accordance with the license requirements of the Ultralytics YOLO framework upon which this project is built.
*   **Acknowledgments:** Our framework is proudly built on top of the excellent [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) repository. We thank the developers and the open-source community for their foundational work.
