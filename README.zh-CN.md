<div align="center">

# Dyno-Net
### 基于动态特征提取的胃肠道息肉检测模型

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL%203.0-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-1.8.0%2B-red.svg)]()
[![Conference](https://img.shields.io/badge/Paper-AISTATS%202026-2b9348.svg)](https://proceedings.mlr.press/v300/song26b.html)

[English](README.md) | [简体中文](README.zh-CN.md)

</div>

<br>

> **摘要：** 胃肠道息肉往往是结直肠癌的早期病变。为了满足临床上对于实时、高精度检测的迫切需求，我们提出了 **Dyno-Net**——一个融合了多尺度动态融合（**DynoFPN**）、自适应卷积（**DynoConv**）和边界优化（**RefineDet LSCSBD**）的动态特征提取模型框架。

本项目为 AISTATS 2026 论文 **"Dyno-Net: A Dynamic Feature Extraction Model for Gastrointestinal Polyp Detection"** 的官方 PyTorch 实现代码。

---

## 核心创新与优势

针对现有主流模型在处理复杂形态息肉及组织对比度低等问题上的局限性，**Dyno-Net** 引入了三大核心模块，大幅提升了检测的鲁棒性与定位精度：

*   **增强型多尺度融合 (DynoFPN):** 动态加权跨尺度特征，更好地表征浅层纹理和深层语义的互补特性。
*   **自适应卷积 (DynoConv):** 自适应地将卷积采样与局部轮廓对齐，攻克了小息肉、扁平以及小叶状息肉难以被特征捕获的问题。
*   **自适应边界优化 (RefineDet LSCSBD):** 通过对边界概率分布进行建模并补偿统计偏差，显著提高了边界框的定位精度。

### 模型性能对比提升
| 核心指标 | 基线模型 (Baseline) | **Dyno-Net (本项目)** | 增益 |
| :--- | :---: | :---: | :---: |
| **平均交并比 (mIoU)** | 0.68 | **0.81** | `+ 0.13` |
| **微小/不规则息肉检测率** | 基准 | **+17.8%** | `+ 17.8%` |
| **特征融合效率** | 基准 | **+23.5%** | `+ 23.5%` |

*数据来自[正式论文摘要](https://proceedings.mlr.press/v300/song26b.html)，本仓库文档未进行独立复测。*

---

## 模型架构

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

上图依据仓库中的 [模型 YAML](Dyno-Net/ultralytics/cfg/models/11/yolo11-Dyno-Net.yaml) 绘制，为实现的概念示意图，并非论文原图或逐层张量结构图。实际结构以 YAML 为准：主干包含 `C3k2_DynoConv`，颈部进行金字塔上下文提取及动态特征融合，最终通过 `Detect_LSCSBD` 对 P3–P5 特征进行检测。

## 环境安装

克隆仓库后，进入实际实现所在的二级目录：

```bash
git clone https://github.com/ZiYan416/Dyno-Net.git
cd Dyno-Net/Dyno-Net
conda create -n dynonet python=3.10
conda activate dynonet
python -m pip install -e .
```

如需 GPU 训练，请安装适配硬件和 CUDA 环境的 PyTorch。应使用本仓库的可编辑安装版本，而非仅安装上游 Ultralytics，否则可能缺失 Dyno-Net 自定义模块。

## 数据集准备

使用获得授权的息肉检测数据集，按 YOLO 目标检测格式组织，每张图像应具备对应的边界框标签文件。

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

修改实现目录下的 [`polyp.yaml`](Dyno-Net/polyp.yaml)。仓库当前配置包含特定 Windows 机器的绝对路径，需要替换为自己的数据集位置，例如：

```yaml
path: /absolute/path/to/dataset/polyp
train: images/train
val: images/val
test: images/test
nc: 1
names: ['polyp']
```

本文档不提供数据集、原始划分或预训练实验权重；进行可复现对比时应记录数据集版本和划分。

## 快速开始

### 模型训练

仓库的 [训练脚本](Dyno-Net/train.py) 使用固定参数，未提供命令行参数解析。在 Windows 下配置好数据集后，从实现目录运行：

```bash
python train.py
```

Linux 或 macOS 可将以下跨平台示例保存为实现目录中的独立 Python 文件后运行，并根据硬件调整设备及批大小。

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

| 参数 | 仓库训练配置 |
| :--- | :--- |
| 输入尺寸 | 640 |
| 训练轮数 | 200 |
| 批大小 | 16 |
| 优化器 | SGD |
| 初始学习率 | 0.01 |
| 学习率调度 | 余弦调度 |
| AMP | 开启 |
| 输出目录 | `runs/train/exp`（或自动递增的实验目录） |

### 验证与评估

训练后通过本地 Ultralytics Python API 评估，而不是调用不存在的顶层 `val.py`。将下面示例保存于实现目录，按实际输出修改权重文件路径。

```python
from ultralytics import YOLO

if __name__ == "__main__":
    model = YOLO("runs/train/exp/weights/best.pt")
    metrics = model.val(data="polyp.yaml", split="test", imgsz=640, batch=16, device=0)
    print(metrics.results_dict)
```

验证器将输出标准目标检测指标，包括 Precision、Recall 和 mAP。论文中的 mIoU 及其他专项分析指标需要对应原始评估流程，不能将上述命令视为这些指标的复现。

### 复现说明

上述说明依据已提交的训练脚本与模型配置整理，并非对论文实验的重新运行。精确复现论文仍需要明确原始数据划分、软件版本、随机种子、模型权重以及专项评估方法。与论文对比前应记录实际运行配置和结果。

---

## 引用声明

[正式论文（PMLR）](https://proceedings.mlr.press/v300/song26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v300/main/assets/song26b/song26b.pdf)

如果本项目对您的研究有所帮助，欢迎引用：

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

## 开源协议与致谢

*   **开源协议:** 本项目基于 [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) 框架构建。根据 YOLO 的要求及相关开源精神，本项目同样采用 **[GNU AGPL-3.0 License](LICENSE)** 协议发布。
*   **致谢:** 为了达到优异性能和可拓展性，本框架底层基于优秀的 [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) 代码库打造，我们向所有的开发者和开源社区致敬。
