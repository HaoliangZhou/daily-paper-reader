---
title: "DKP: Semantic Consistency Distillation via Key-layer Pre-alignment with Large Vision-language Models for Cross-Modal Retrieval"
title_zh: DKP：基于关键层预对齐与大型视觉语言模型的语义一致性蒸馏用于跨模态检索
authors: "Da Chen, Yangtao Wang, Yanzhao Xie, Weilong Peng, Siyuan Chen, Xiaocui Li, Jie Wen, Maobin Tang, Meie Fang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=DJRVilWlux"
tags: ["query:umr"]
score: 9.0
evidence: 利用视觉语言模型中间层增强跨模态检索
tldr: 现有基于视觉语言模型的图像-文本检索大多只依赖最终层特征，忽视了中间层丰富的语义信息。本文提出DKP，通过关键层预对齐定位并对齐最具语义的中间层表示，并配合语义一致性蒸馏优化跨模态嵌入。实验表明该方法在跨模态检索任务上取得显著提升，为挖掘视觉语言模型内部知识提供了新范式。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有基于视觉语言模型的跨模态检索方法仅利用最后一层特征，忽略了中间层蕴含的丰富语义模式。
method: 提出DKP范式，通过关键层预对齐识别并对齐最具语义的中间层特征，并引入语义一致性蒸馏来增强检索表征。
result: 在图像-文本检索基准上取得优于仅使用最终层特征方法的检索性能提升。
conclusion: 表明利用视觉语言模型中间层知识可有效提升跨模态检索的语义对齐能力。
---

## Abstract
Recent retrieval solutions based on large vision-language models (VLMs) have shown promising performance by aligning vision and language representations for image-text retrieval (ITR). However, most methods rely solely on final-layer features, overlooking the rich semantic patterns embedded in intermediate layers. In this paper, we propose Semantic Consistency \textbf{\underline{D}}istillation via \textbf{\underline{K}}ey-layer \textbf{\underline{P}}re-alignment (termed as DKP), a novel paradigm that enhances cross-modal retrieval by leveraging intermediate knowledge of VLMs. Specifically, we introduce (i) Key-layer Pre-alignment (KPA) to identify and align the most semantically meaningful intermediate features across modalities, and (ii) Semantic Consistency Distillation (SCD) to regularize cross-modal learning via intra-modal structure. Extensive experiments on Flickr30K and MS-COCO validate DKP significantly boosts retrieval performance while requiring over 60\% fewer learnable parameters and significantly less computational cost, without introducing additional supervision or external knowledge. The anonymous code is available at: \textcolor{blue}{\url{https://anonymous.4open.science/r/DKP}}.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用视觉语言模型中间层增强跨模态检索。

### 2. 核心内容
现有基于视觉语言模型的图像-文本检索大多只依赖最终层特征，忽视了中间层丰富的语义信息。本文提出DKP，通过关键层预对齐定位并对齐最具语义的中间层表示，并配合语义一致性蒸馏优化跨模态嵌入。实验表明该方法在跨模态检索任务上取得显著提升，为挖掘视觉语言模型内部知识提供了新范式。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=DJRVilWlux](https://openreview.net/forum?id=DJRVilWlux)
