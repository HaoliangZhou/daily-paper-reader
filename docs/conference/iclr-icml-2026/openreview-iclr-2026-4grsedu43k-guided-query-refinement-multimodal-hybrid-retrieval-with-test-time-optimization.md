---
title: "Guided Query Refinement: Multimodal Hybrid Retrieval with Test-Time Optimization"
title_zh: 引导式查询精炼：基于测试时优化的多模态混合检索
authors: "Omri Uzan, Asaf Yehudai, roi pony, Eyal Shnarch, Ariel Gera"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4GRsedu43K"
tags: ["query:umr"]
score: 9.0
evidence: 结合测试时优化的视觉文档混合多模态检索
tldr: 视觉文档检索中，多模态编码器将文本token直接匹配图像块，但表征维度膨胀带来部署与扩展困难，纯视觉范式仍受模态鸿沟限制。本文提出引导式查询精炼方法，将轻量稠密文本检索器与更强的视觉中心模型结合形成混合检索，并在测试时进行优化。实验表明该方法在视觉文档检索基准上兼顾了效果与可扩展性，连接了混合检索与模态鸿沟缓解两条线索。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉文档检索中表征维度膨胀带来部署难题，纯视觉范式仍受模态鸿沟制约。
method: 提出引导式查询精炼，将轻量稠密文本检索器与视觉中心模型组成混合检索并做测试时优化。
result: 在视觉文档检索基准上兼顾了检索效果与部署可扩展性。
conclusion: 为多模态混合检索与模态鸿沟缓解提供了统一思路。
---

## Abstract
Multimodal encoders have pushed the boundaries of visual document retrieval, matching textual tokens directly to image patches and achieving state-of-the-art performance on challenging benchmarks. Recent models relying on this paradigm have massively scaled the dimensionality of their query and document representations, presenting obstacles to deployment and scalability in real-world pipelines.
Furthermore, purely vision-centric approaches may be constrained by the inherent modality gap still exhibited by modern vision-language models. In this work, we connect these challenges to the paradigm of hybrid retrieval, investigating whether a lightweight dense text retriever can enhance a stronger vision-centric model. Existing hybrid methods, which rely on coarse-grained fusion of ranks or scores,
fail to exploit the rich interactions within each model’s representation space. To address this, we introduce Guided Query Refinement (GQR), a novel test-time optimization method that refines a primary retriever’s query embedding using guidance from a complementary retriever’s scores. Through extensive experiments on visual document retrieval benchmarks, we demonstrate that GQR allows ColPali-based models to match the performance of models with significantly larger representations, while being up to 14x faster and requiring 54x less memory. Our findings show that GQR effectively pushes the Pareto frontier for performance and efficiency in multimodal retrieval. We release our code at https://github.com/IBM/test-time-hybrid-retrieval

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合测试时优化的视觉文档混合多模态检索。

### 2. 核心内容
视觉文档检索中，多模态编码器将文本token直接匹配图像块，但表征维度膨胀带来部署与扩展困难，纯视觉范式仍受模态鸿沟限制。本文提出引导式查询精炼方法，将轻量稠密文本检索器与更强的视觉中心模型结合形成混合检索，并在测试时进行优化。实验表明该方法在视觉文档检索基准上兼顾了效果与可扩展性，连接了混合检索与模态鸿沟缓解两条线索。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=4GRsedu43K](https://openreview.net/forum?id=4GRsedu43K)
