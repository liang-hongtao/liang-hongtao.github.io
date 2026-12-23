---
page_id: jushen_zhixun
layout: page
title: Jushen Zhixun
description: Embodied perception and decision-making for UAV teams in GNSS-denied environments
importance: 0
category: research
---

Our team won the **Grand Prize** in the AI finals of the **2026 China Youth Science and Technology Innovation Challenge (揭榜挂帅)**, held in Xuhui, Shanghai, on November 21–23. The AI competition drew 5,401 entries nationwide, with 350 teams advancing to the final round.

<figure class="text-center">
  <img class="img-fluid rounded" src="/assets/img/jushen-zhixun/team.png" width="560" alt="Team members holding the NUAA College of Electronic and Information Engineering flag at the AI finals">
  <figcaption>Our team at the finals in Shanghai</figcaption>
</figure>

## How can UAVs explore together without satellite navigation?

In underground garages and between tall buildings, UAVs can lose the satellite signals they rely on for positioning. Our system uses Rockchip RK3588 onboard computers to help UAVs track their positions, build a shared map and decide where to fly next.

- **Multimodal localization.** We combine inertial measurements, LiDAR, vision and inter-UAV ranging with constraints on vehicle motion to reduce drift during long flights.
- **Hierarchical mapping.** Coarse maps guide heading decisions while finer maps preserve geometric detail. UAVs use boundaries between mapped and unexplored areas to choose their next targets.
- **Adaptive coordination.** Each UAV weighs shared information according to its age. When packets are lost or a UAV leaves the team, other UAVs can claim released areas and resume unfinished tasks.

<figure class="text-center">
  <img class="img-fluid rounded" src="/assets/img/jushen-zhixun/system.png" width="560" loading="lazy" alt="UAVs exchange map and task information to build a shared 3D map">
  <figcaption>Cooperative mapping across multiple UAVs</figcaption>
</figure>

We tested the system indoors, in building courtyards, in underground garages and in woodland.

## Team

**Graduate students** Hongtao Liang, Kezhi Zhu, Xueming Pan, Xuwei Huang and Wen Jiang<br>
**Undergraduates** Ke Li, Zihao Lin, Cunrui Jin, Yuzhao Wang and Kuo Dong<br>
**Advisors** Fuhui Zhou, Jiahuan Ji and Qihui Wu

Text and images courtesy of 天地一体频谱智能实验室.
