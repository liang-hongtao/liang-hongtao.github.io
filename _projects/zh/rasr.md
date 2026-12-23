---
page_id: rasr
layout: page
title: RASR
description: RASR 从无人机当前视角和目标视角的两张图像中估计飞行距离和航向，帮助无人机飞向目标位置。
importance: 0.75
illustration: rasr.svg
topic: 视觉导航
summary: 从当前视角和目标视角的两张图像中估计航向与实际飞行距离，并根据目标远近校正尺度误差。
category: research
github: https://github.com/lht-research/rasr-pairuav
arxiv: "2607.09815"
doi: "10.1145/3841459.3841548"
venue: ACM MM 2026 · UAVM
---

[ACM 论文](https://doi.org/10.1145/3841459.3841548) · [arXiv](https://arxiv.org/abs/2607.09815) · [GitHub](https://github.com/lht-research/rasr-pairuav) · [复现指南](https://github.com/lht-research/rasr-pairuav/blob/main/docs/REPRODUCTION_zh.md)

论文 *RASR: Range-Aware Scale Recovery for Metric UAV Navigation* 收录于 **ACM Multimedia 2026 第四届无人机多媒体研讨会（UAVM）** 论文集。

从图像对恢复出的相对几何关系，如何换算成实际飞行距离？RASR 先对图像对的几何估计进行全局尺度校准，再根据目标距离修正剩余误差。航向估计则通过独立的变换得到。

<a href="/assets/img/rasr-pipeline.png"><img class="img-fluid" src="/assets/img/rasr-pipeline.png" alt="RASR 从图像对提取几何特征，分别估计距离和航向"></a>

## PairUAV 官方线上评测

| 综合得分 | 距离相对误差 | 角度相对误差 |
| ---: | ---: | ---: |
| 0.003189 | 0.003029 | 0.003350 |

复现指南提供两种方式。可以使用官方数据从头训练，也可以使用已发布的模型和预计算文件复现上表结果。数据集图像和大型预计算文件需单独下载。
