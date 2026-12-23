---
page_id: rasr
layout: page
title: RASR
description: RASR estimates how far a UAV should fly and in which direction from a pair of images showing its current and target views.
importance: 0.75
illustration: rasr.svg
topic: Visual navigation
summary: RASR estimates flight distance and heading from two images, correcting scale errors according to the estimated range.
category: research
github: https://github.com/lht-research/rasr-pairuav
arxiv: "2607.09815"
doi: "10.1145/3841459.3841548"
venue: ACM MM 2026 · UAVM
---

[ACM paper](https://doi.org/10.1145/3841459.3841548) · [arXiv](https://arxiv.org/abs/2607.09815) · [GitHub](https://github.com/lht-research/rasr-pairuav) · [Reproduction guide](https://github.com/lht-research/rasr-pairuav/blob/main/docs/REPRODUCTION.md)

Our paper *RASR: Range-Aware Scale Recovery for Metric UAV Navigation* appeared in the proceedings of the **4th Workshop on UAVs in Multimedia (UAVM) at ACM Multimedia 2026**.

How can a UAV translate the relative geometry of two views into a distance in meters? RASR first calibrates the scale globally, then corrects the remaining error according to the estimated range. A separate transform estimates heading.

<a href="/assets/img/rasr-pipeline.png"><img class="img-fluid" src="/assets/img/rasr-pipeline.png" alt="RASR extracts geometric features from an image pair and estimates distance and heading separately"></a>

## PairUAV official online evaluation

| Final score | Relative distance error | Relative angle error |
| ---: | ---: | ---: |
| 0.003189 | 0.003029 | 0.003350 |

The guide explains how to train from scratch with the official data or reproduce the scores above using the released models and precomputed files. Dataset images and large precomputed files are separate downloads.
