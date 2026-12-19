---
title: "Modality Curation: Building Universal Embeddings for Advanced Multimodal Information Retrieval"
title_zh: 模态策展：为先进多模态信息检索构建通用嵌入
authors: "Fanheng Kong, Jingyuan Zhang, Yahui Liu, Hongzhi Zhang, Shi Feng, Xiaocui Yang, Daling Wang, Yu Tian, Wei Bi, Fuzheng Zhang, Guorui Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=dTReMa95YA"
tags: ["query:umr"]
score: 9.0
evidence: 通过数据策展与模态感知训练构建面向多模态信息检索的通用嵌入
tldr: 多模态信息检索面临数据源异构与跨模态对齐困难，已有工作虽发现特征空间中的模态鸿沟，却缺乏系统性应对方案。本文提出UNITE通用框架，从模态数据策展与模态感知训练配置两方面入手，并设计模态感知掩码对比学习缓解模态间竞争。工作首次系统分析模态相关数据属性对下游任务的影响，在多种多模态检索任务上取得一致提升，为构建通用多模态嵌入提供了可复用方法。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态信息检索受数据异构与跨模态对齐困难制约，模态间特征鸿沟缺乏系统性解决方案。
method: 提出UNITE框架，从模态数据策展与模态感知训练配置入手，并引入模态感知掩码对比学习缓解模态竞争。
result: 首次系统分析模态数据属性对下游任务的影响，并在多种多模态检索任务上取得一致提升。
conclusion: 说明数据策展与模态感知训练是构建通用多模态嵌入的关键，为多模态信息检索提供可复用框架。
---

## Abstract
Multimodal information retrieval (MIR) faces inherent challenges due to the heterogeneity of data sources and the complexity of cross-modal alignment. While previous studies have identified modal gaps in feature spaces, a systematic approach to address these challenges remains unexplored. In this work, we introduce UNITE, a universal framework that tackles these challenges through two critical yet underexplored aspects: data curation and modality-aware training configurations. Our work provides the first comprehensive analysis of how modality-specific data properties influence downstream task performance across diverse scenarios. Moreover, we propose Modal-Aware Masked Contrastive Learning (MAMCL) to mitigate the competitive relationships among the instances of different modalities. Our framework achieves state-of-the-art results on multiple multimodal retrieval benchmarks, outperforming existing methods by notable margins. Through extensive experiments, we demonstrate that strategic modality curation and tailored training protocols are pivotal for robust cross-modal representation learning. This work not only advances MIR performance but also provides a foundational blueprint for future research in multimodal systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过数据策展与模态感知训练构建面向多模态信息检索的通用嵌入。

### 2. 核心内容
多模态信息检索面临数据源异构与跨模态对齐困难，已有工作虽发现特征空间中的模态鸿沟，却缺乏系统性应对方案。本文提出UNITE通用框架，从模态数据策展与模态感知训练配置两方面入手，并设计模态感知掩码对比学习缓解模态间竞争。工作首次系统分析模态相关数据属性对下游任务的影响，在多种多模态检索任务上取得一致提升，为构建通用多模态嵌入提供了可复用方法。

### 3. 对应检索需求
Multimodal Embeddings。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=dTReMa95YA](https://openreview.net/forum?id=dTReMa95YA)
