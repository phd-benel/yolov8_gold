# YOLOv8-Gold: Broken Glass Insulator Detection for UAV Power Line Inspection

**An improved YOLOv8-based object detection model for automated detection of broken glass insulators in UAV-based power line inspection, using the Gold-YOLO Gather-and-Distribute mechanism for enhanced feature fusion and small-defect detection.**

\<p align="center">   \<a href="[https://doi.org/10.1007/978-3-031-54318-0_27](https://doi.org/10.1007/978-3-031-54318-0_27)">     \<img src="[https://img.shields.io/badge/Paper-Springer%20AI2SD%202023-blue](https://img.shields.io/badge/Paper-Springer%20AI2SD%202023-blue)" alt="Springer Paper">   \</a>   \<img src="[https://img.shields.io/badge/Framework-YOLOv8-orange](https://img.shields.io/badge/Framework-YOLOv8-orange)" alt="YOLOv8">   \<img src="[https://img.shields.io/badge/Architecture-Gold--YOLO-gold](https://img.shields.io/badge/Architecture-Gold--YOLO-gold)" alt="Gold-YOLO">   \<img src="[https://img.shields.io/badge/Task-Defect%20Detection-green](https://img.shields.io/badge/Task-Defect%20Detection-green)" alt="Defect Detection">   \<img src="[https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey](https://img.shields.io/badge/Application-UAV%20Inspection-lightgrey)" alt="UAV Inspection">   \<a href="[https://github.com/phd-benel/VPMBGI](https://github.com/phd-benel/VPMBGI)">     \<img src="[https://img.shields.io/badge/Dataset-VPMBGI-orange](https://img.shields.io/badge/Dataset-VPMBGI-orange)" alt="VPMBGI Dataset">   \</a>   \<img src="[https://img.shields.io/badge/License-AGPL--3.0-red](https://img.shields.io/badge/License-AGPL--3.0-red)" alt="AGPL-3.0 License"> \</p>

---

## Overview

Automated inspection of electrical transmission lines using unmanned aerial vehicles (UAVs) and deep learning is an important application of computer vision in the energy sector. Detecting broken glass insulators is particularly challenging because defects can occupy only a small portion of aerial images and may be difficult to distinguish from complex backgrounds.

**YOLOv8-Gold** addresses these challenges by integrating the neck architecture of Gold-YOLO into the YOLOv8 detection framework. The resulting architecture introduces a Gather-and-Distribute mechanism to improve multi-scale feature aggregation and enhance the detection of small defects in aerial images.

This repository provides the model configuration, experimental resources, pretrained weights, and links to the dataset and research publication.

## Key Contributions

- **VPMBGI Dataset:** Construction of a large-scale aerial image dataset containing 1,010 original images with annotations for broken glass insulators.
- **YOLOv8-Gold Architecture:** Replacement of the original YOLOv8 neck with the Gold-YOLO neck.
- **Enhanced Feature Fusion:** Integration of the Gather-and-Distribute mechanism to improve multi-scale feature representation.
- **Small Defect Detection:** Improved detection performance for broken glass insulators in complex UAV imagery.
- **Efficient Detection:** Competitive detection accuracy while maintaining a relatively compact model size and real-time inference capability.

## Dataset: VPMBGI

The **Vietnamese Power-line Monitoring Broken Glass Insulator (VPMBGI)** dataset was constructed for research on automated detection of broken glass insulators in UAV-based power line inspection.

The dataset contains:

- 1,010 original aerial images.
- Annotated broken glass insulator instances.
- UAV imagery collected in Vietnam.
- Complex backgrounds and challenging inspection scenarios.

The dataset can be accessed through the following repository:

**Dataset repository:** [https://github.com/phd-benel/VPMBGI](https://github.com/phd-benel/VPMBGI)

## Model Architecture

YOLOv8-Gold is developed by replacing the original YOLOv8 neck with the Gold-YOLO neck, which incorporates a Gather-and-Distribute mechanism for improved feature communication and aggregation.

The modified architecture aims to enhance the representation of small and visually challenging defects while preserving the overall YOLOv8 detection framework.

**Model configuration (YAML):**

[https://github.com/phd-benel/yolov8_improved_exp/blob/main/ultralytics/cfg/models/v8/yolov8_gold.yaml](https://github.com/phd-benel/yolov8_improved_exp/blob/main/ultralytics/cfg/models/v8/yolov8_gold.yaml)

\<p align="center">
&#x20; \<img src="[https://github.com/phd-benel/yolov8_gold/assets/82882383/28daae33-28c2-4113-abfc-cdf9e1a3a4a0](https://github.com/phd-benel/yolov8_gold/assets/82882383/28daae33-28c2-4113-abfc-cdf9e1a3a4a0)" alt="YOLOv8-Gold architecture" width="85%">
\</p>

\<p align="center">
&#x20; \<em>Figure 1. Overall architecture of the proposed YOLOv8-Gold model. Orange blocks represent the modules introduced into the original YOLOv8 architecture.\</em>
\</p>

For a more detailed explanation of the architecture and implementation, see:

[https://github.com/phd-benel/yolov8_gold/issues/1](https://github.com/phd-benel/yolov8_gold/issues/1)

## Experimental Results

The proposed model was evaluated against other object detection architectures, including YOLOv8-m, YOLOv7, and YOLOv6-v3.0-m.

The experimental results demonstrate that YOLOv8-Gold achieves:

| Metric               |                                           Result |
| -------------------- | -----------------------------------------------: |
| mAP\@0.5             |                                      Up to 94.1% |
| mAP\@0.5 improvement |                     Up to +2.1 percentage points |
| Model size           | At least 17.31% smaller than the compared models |
| Inference            |                   Real-time detection capability |

These results demonstrate the potential of the Gather-and-Distribute mechanism for improving small-defect detection in aerial power line inspection imagery.

### Training Results

\<p align="center">   \<img src="[https://github.com/phd-benel/yolov8_gold/assets/82882383/ab3fd48d-6be6-4121-b7fb-29cbe0afc82d](https://github.com/phd-benel/yolov8_gold/assets/82882383/ab3fd48d-6be6-4121-b7fb-29cbe0afc82d)" alt="YOLOv8-Gold training results" width="85%"> \</p>

## Pretrained Model Weights

The pretrained YOLOv8-Gold-M model, trained on the VPMBGI dataset, is available here:

[**Download YOLOv8-Gold-M pretrained weights**](https://github.com/phd-benel/yolov8_gold/releases/download/untagged-afd4d8c9da44572fe2df/yolov8gold_m.pt)

## Reproducing the Experiments

A Google Colab notebook is provided to facilitate model training and reproduction of the experimental results.

[**Open the YOLOv8-Gold Google Colab notebook**](https://colab.research.google.com/drive/1tuk6NXmcILxMYUiBYCgUQGLd_rMjtCWk?usp=sharing)

The notebook provides the experimental workflow used for training the proposed model on the VPMBGI dataset.

## Citation

If you use this work in your research, please cite the original publication.


```bibtex
@incollection{benelmostafa2024detecting,
  author    = {Benelmostafa, Badr-Eddine and
               Aitelhaj, Rita and
               Elmoufid, Mounir and
               Medromi, Hicham},
  title     = {Detecting Broken Glass Insulators for Automated UAV Power Line Inspection Based on an Improved YOLOv8 Model},
  booktitle = {International Conference on Advanced Intelligent Systems for Sustainable Development},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {930},
  publisher = {Springer, Cham},
  year      = {2024},
  doi       = {10.1007/978-3-031-54318-0_27}
}
```


## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

We acknowledge the following projects and research contributions:

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the original object detection framework.
- The contributors of the `objectdetection_script` repository.
- The authors of [Gold-YOLO: Efficient Object Detector via Gather-and-Distribute Mechanism](https://arxiv.org/abs/2309.11331) for the feature aggregation architecture that inspired this work.

## Related Research

Explore other research projects on deep learning and computer vision for UAV-based power line inspection:

- [PowerLine-MTYOLO](https://github.com/phd-benel/PowerLine-MTYOLO) – Multitask YOLO for power cable segmentation and broken strand detection.
- [YOLOv8-eRFD-AP](https://github.com/phd-benel/YOLOv8_eRFD-AP) – Domain generalization for insulator inspection under adverse weather.
- [APF-YOLOv8](https://github.com/phd-benel/APF-YOLOv8) – Multi-scale insulator detection using adaptive feature fusion.

## Contact

For questions, suggestions, or technical discussions, please open an issue in this GitHub repository.

---



## YOLOv8-Gold：基于无人机输电线路巡检的玻璃绝缘子破损检测

**YOLOv8-Gold** 是一种面向无人机输电线路巡检的改进型深度学习目标检测模型，主要用于高压输电线路中玻璃绝缘子破损缺陷的自动识别与检测。

针对无人机航拍图像中绝缘子缺陷目标尺寸小、背景复杂以及公开标注数据有限等问题，本研究将 Gold-YOLO 的颈部网络结构引入 YOLOv8，通过集成 **Gather-and-Distribute（特征收集与分发）机制**，增强不同尺度特征之间的信息融合，提高复杂场景下小尺寸玻璃绝缘子缺陷的检测能力。

### 主要研究贡献

- **VPMBGI 公开数据集：** 构建包含 1,010 张原始航拍图像的越南玻璃绝缘子破损检测数据集。
- **改进 YOLOv8 架构：** 使用 Gold-YOLO 颈部网络替换原始 YOLOv8 Neck。
- **多尺度特征融合：** 利用 Gather-and-Distribute 机制增强特征信息交互。
- **小目标缺陷检测：** 提高复杂背景下玻璃绝缘子破损缺陷的检测性能。
- **轻量化与实时检测：** 在提升检测精度的同时保持较小的模型规模和实时推理能力。

### 实验结果

在 VPMBGI 数据集上的实验表明，YOLOv8-Gold 的 mAP\@0.5 最高达到 **94.1%**，相较于对比模型最高提升 **2.1 个百分点**，同时模型尺寸至少减少 **17.31%**。

### 相关资源

- **VPMBGI 数据集：** [https://github.com/phd-benel/VPMBGI](https://github.com/phd-benel/VPMBGI)
- **Google Colab：** [https://colab.research.google.com/drive/1tuk6NXmcILxMYUiBYCgUQGLd_rMjtCWk?usp=sharing](https://colab.research.google.com/drive/1tuk6NXmcILxMYUiBYCgUQGLd_rMjtCWk?usp=sharing)
- **论文链接：** [Springer – Detecting Broken Glass Insulators for Automated UAV Power Line Inspection Based on an Improved YOLOv8 Model](https://doi.org/10.1007/978-3-031-54318-0_27)

**关键词：** 无人机输电线路巡检、玻璃绝缘子破损检测、电力设备缺陷检测、YOLOv8、Gold-YOLO、目标检测、深度学习、计算机视觉、小目标检测、多尺度特征融合、Gather-and-Distribute、VPMBGI 数据集、智能电网、电力巡检自动化。
