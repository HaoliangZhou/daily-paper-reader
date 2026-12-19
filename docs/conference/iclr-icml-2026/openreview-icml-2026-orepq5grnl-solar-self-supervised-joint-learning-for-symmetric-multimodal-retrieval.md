---
title: "SOLAR: Self-supervised Joint Learning for Symmetric Multimodal Retrieval"
title_zh: SOLAR：面向对称多模态检索的自监督联合学习
authors: "Wenjie Yang, Hang Yu, Yuyu Guo, Peng Di"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/33f412bbccff0076372d1631e5b854671a0cfaa1.pdf"
tags: ["query:umr"]
score: 9.0
evidence: 面向对称多模态检索的通用多模态检索扩展
tldr: 对称的多模态到多模态检索中查询与上下文可互换，但现有通用多模态检索方法受限于有标注的非对称数据集。本文提出SOLAR两阶段自监督框架，利用网络规模无标注图文对：先学习图文对的交集掩码以对齐共同语义并保留差异，再联合优化对称检索表示。实验表明其在对称多模态检索任务上取得有效提升，为通用多模态检索拓展了新设定。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有通用多模态检索受限于有标注的非对称数据集，难以胜任查询与上下文可互换的对称检索任务。
method: 提出SOLAR两阶段自监督框架，利用无标注图文对先学习交集掩码对齐共同语义并保留差异，再联合学习对称检索表示。
result: 在对称多模态到多模态检索上取得明显提升，验证了自监督数据可替代非对称标注。
conclusion: 该工作把通用多模态检索拓展到对称设定，为无标注条件下的多模态检索提供了新范式。
---

## Abstract
In this work, we address the critical yet underexplored challenge of symmetric multimodal-to-multimodal (MM2MM) retrieval, where queries and contexts are interchangeable. Existing universal multimodal retrieval works struggle with this task, as they are constrained by the labeled asymmetric datasets used. We produce SOLAR (Self-supervised jOint LeArning for symmetric multimodal Retrieval), a novel two-stage self-supervised framework that leverages readily available unlabeled web-scale image-text pairs. Based on the observation that both semantic alignment and discrepancies exist between two modalities, in the first stage, we learn the intersection mask of image-text pair, allowing us to align intersection while preserving semantic of difference. In the second stage, the learned mask is further utilized to construct positive and hardnegative samples via masking different parts of image/text, which enable us to conduct self-supervised multimodal embedding learning. Complementing this framework, we present a new benchmark featuring high-quality human-verified positive and hard-negative pairs to evaluate symmetric MM2MM retrieval under realistic conditions, as well as the corresponding pipeline. Extensive experiments against ten SOTA methods show SOLAR surpasses the strongest supervised VLM by 7.08 points on this benchmark, with over 50x fewer model parameters and a 5x smaller embedding dimension. Code will be available upon publication.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向对称多模态检索的通用多模态检索扩展。

### 2. 核心内容
对称的多模态到多模态检索中查询与上下文可互换，但现有通用多模态检索方法受限于有标注的非对称数据集。本文提出SOLAR两阶段自监督框架，利用网络规模无标注图文对：先学习图文对的交集掩码以对齐共同语义并保留差异，再联合优化对称检索表示。实验表明其在对称多模态检索任务上取得有效提升，为通用多模态检索拓展了新设定。

### 3. 对应检索需求
universal multimodal retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=oREpq5grNl](https://openreview.net/forum?id=oREpq5grNl)
