---
title: "ModernVBERT: Towards Smaller Visual Document Retrievers"
title_zh: ModernVBERT：迈向更小的视觉文档检索器
authors: "Paul Teiletche, Quentin Macé, Max Conti, António Loison, Gautier Viaud, Pierre Colombo, Manuel Faysse"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=zifQaLogHV"
tags: ["query:umr"]
score: 8.0
evidence: 面向视觉文档检索的小型嵌入检索器
tldr: 视觉文档检索通过将视觉语言解码器改造为嵌入模型直接处理页面截图，虽成本低但检索性能受限。本文通过受控实验重新审视整个训练流程，指出生成式模型改造方式的瓶颈，并提出更小、更高效的视觉文档检索器。实验表明新模型在保持紧凑规模的同时取得有竞争力的检索效果，为工业级RAG检索提供了可落地的轻量方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有视觉文档检索依赖改造大型视觉语言解码器作为嵌入模型，虽成本低但检索性能受到瓶颈制约。
method: 通过受控实验重新审视训练数据、目标与架构等整个训练流程，构建更紧凑的视觉文档检索嵌入模型。
result: 新模型在保持较小规模的同时取得有竞争力的视觉文档检索表现，并提升了索引效率。
conclusion: 该工作说明小型专用视觉文档检索器可替代通用生成式模型改造方案，服务于实际RAG场景。
---

## Abstract
Retrieving specific information from a large corpus of documents is a widely prevalent industrial use case of modern AI, notably due to the popularity of Retrieval-Augmented Generation (RAG) systems. Although neural document retrieval models have historically operated exclusively in the text space, Visual Document Retrieval (VDR) models - large vision–language decoders repurposed as embedding models which directly work with page screenshots as inputs - are increasingly popular due to the performance and indexing latency gains they offer. In this work, we show that, while cost-efficient, this approach of repurposing generative models bottlenecks retrieval performance.
    
Through controlled experiments, we revisit the entire training pipeline, and establish a principled recipe for improving visual document retrieval models. We notably measure the impact of attention masking, image resolution, modality alignment data regimes, and late interaction centered contrastive objectives which emerge as central performance factors.
Building on these insights, we release ModernVBert, a compact 250M parameter vision–language encoder that outperforms recent models up to 10 times larger when fine-tuned on document retrieval tasks, enabling efficient inference on cheap CPU hardware and greatly reducing latency and costs while maintaining strong performance. Models, code and data are available in the public version of this work under an open license.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向视觉文档检索的小型嵌入检索器。

### 2. 核心内容
视觉文档检索通过将视觉语言解码器改造为嵌入模型直接处理页面截图，虽成本低但检索性能受限。本文通过受控实验重新审视整个训练流程，指出生成式模型改造方式的瓶颈，并提出更小、更高效的视觉文档检索器。实验表明新模型在保持紧凑规模的同时取得有竞争力的检索效果，为工业级RAG检索提供了可落地的轻量方案。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=zifQaLogHV](https://openreview.net/forum?id=zifQaLogHV)
