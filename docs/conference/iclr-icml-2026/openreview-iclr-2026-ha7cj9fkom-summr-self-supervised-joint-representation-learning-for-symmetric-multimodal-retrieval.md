---
title: "SUMMR: Self-supervised Joint Representation Learning for Symmetric Multimodal Retrieval"
title_zh: SUMMR：面向对称多模态检索的自监督联合表征学习
authors: "Yang Wenjie, Hang Yu, Yuyu Guo, Peng Di"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=ha7Cj9fKOM"
tags: ["query:umr"]
score: 9.0
evidence: 自监督对称多模态检索表征学习
tldr: 现有多模态到多模态检索多聚焦非对称设定，查询与上下文角色固定，而两者可互换的对称检索尚未被充分研究。本文提出SUMMR两阶段自监督框架，利用无标注网络图像-文本对，先学习掩码解耦共享与独有信息，再对齐共享语义。实验表明该方法在对称多模态检索上优于依赖昂贵监督数据的方法，为低成本通用多模态检索表征学习提供了新方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有多模态到多模态检索多针对非对称设定，查询与上下文可互换的对称检索缺乏研究。
method: 提出SUMMR两阶段自监督框架，学习掩码解耦共享与独有信息并对齐共享概念。
result: 在无标注网络图像-文本对上训练，对称多模态检索表现优于依赖监督数据的方法。
conclusion: 为低成本通用多模态检索表征学习提供了自监督新方案。
---

## Abstract
Existing works on multimodality-to-multimodality (MM2MM) retrieval mainly focus on asymmetric retrieval, where text-image pairs in query and context serve distinct roles. In this work, we address the critical yet underexplored challenge of symmetric retrieval, where queries and contexts are interchangeable. We propose SUMMR, a novel two-stage self-supervised framework that leverages unlabeled web-scale image-text pairs, contrasting previous methods that heavily rely on costly supervised data. Based on the observation that both semantic alignment and discrepancies exist between the two modalities, we first learn a mask to disentangle shared and unique information within each image-text pair, allowing us to align the shared concepts while preserving modality-specific details. Then, we leverage this mask to automatically generate positive and negative samples for self-supervised contrastive learning of the final joint embedding. Complementing this framework, we introduce a novel benchmark featuring high-quality human-annotated positive and hard-negative pairs to evaluate symmetric MM2MM retrieval. On this benchmark, extensive experiments against ten SOTA methods show SUMMR surpasses the strongest supervised VLM by 3.42 points, with over 50x fewer model parameters and a 5x smaller embedding dimension. Code will be available upon publication.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
自监督对称多模态检索表征学习。

### 2. 核心内容
现有多模态到多模态检索多聚焦非对称设定，查询与上下文角色固定，而两者可互换的对称检索尚未被充分研究。本文提出SUMMR两阶段自监督框架，利用无标注网络图像-文本对，先学习掩码解耦共享与独有信息，再对齐共享语义。实验表明该方法在对称多模态检索上优于依赖昂贵监督数据的方法，为低成本通用多模态检索表征学习提供了新方案。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=ha7Cj9fKOM](https://openreview.net/forum?id=ha7Cj9fKOM)
