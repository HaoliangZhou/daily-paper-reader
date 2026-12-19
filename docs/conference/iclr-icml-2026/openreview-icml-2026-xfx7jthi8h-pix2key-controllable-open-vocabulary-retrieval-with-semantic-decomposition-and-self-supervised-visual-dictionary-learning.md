---
title: "Pix2Key: Controllable Open-Vocabulary Retrieval with Semantic Decomposition and Self-Supervised Visual Dictionary Learning"
title_zh: Pix2Key：基于语义分解与自监督视觉字典学习的可控开放词表检索
authors: "Guoyizhe Wei, Yang Jiao, Nan Xi, Zhishen Huang, Jingjing Meng, Rama Chellappa, Yan Gao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/b46713d3947cda8a8b865cd685ce67fa9c7f698c.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 在统一嵌入空间中以开放词表视觉字典实现组合图像检索
tldr: 组合图像检索需根据参考图与文本编辑检索目标图像，传统融合流水线依赖监督三元组且易丢失细粒度线索，零样本方法则可能忽略隐含意图。该文提出Pix2Key，将查询与候选表示为开放词表视觉字典，在统一嵌入空间中实现意图感知的约束匹配与多样性重排，并引入自监督预训练组件V-Dict-AE。方法在可控检索上提升了细粒度匹配与结果多样性。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 组合图像检索中传统监督流水线丢失细粒度线索，零样本方法易忽略隐含意图。
method: 提出Pix2Key，用开放词表视觉字典表示查询与候选，并结合自监督V-Dict-AE预训练。
result: 在统一嵌入空间实现意图感知约束匹配与多样性重排，提升了可控检索的细粒度表现。
conclusion: 为开放词表可控图像检索提供了一种可解释、多样性友好的表示方案。
---

## Abstract
Composed image retrieval uses a reference image plus a natural-language edit to retrieve images that apply the requested change while preserving other relevant visual content. Classic fusion pipelines typically rely on supervised triplets and can lose fine-grained cues, while recent zero-shot approaches often caption the reference image and merge the caption with the edit, which may miss implicit user intent and return repetitive results. We present Pix2Key, which represents both queries and candidates as open-vocabulary visual dictionaries, enabling intent-aware constraint matching and diversity-aware reranking in a unified embedding space. A self-supervised pretraining component, V-Dict-AE, further improves the dictionary representation using only images, strengthening fine-grained attribute understanding without CIR-specific supervision. On the extended DeepFashion-MM benchmark, Pix2Key improves Recall@10 up to 3.2 points, and adding V-Dict-AE yields an additional 2.3-point gain while improving intent consistency and maintaining high list diversity.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在统一嵌入空间中以开放词表视觉字典实现组合图像检索。

### 2. 核心内容
组合图像检索需根据参考图与文本编辑检索目标图像，传统融合流水线依赖监督三元组且易丢失细粒度线索，零样本方法则可能忽略隐含意图。该文提出Pix2Key，将查询与候选表示为开放词表视觉字典，在统一嵌入空间中实现意图感知的约束匹配与多样性重排，并引入自监督预训练组件V-Dict-AE。方法在可控检索上提升了细粒度匹配与结果多样性。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=xFX7jtHi8H](https://openreview.net/forum?id=xFX7jtHi8H)
