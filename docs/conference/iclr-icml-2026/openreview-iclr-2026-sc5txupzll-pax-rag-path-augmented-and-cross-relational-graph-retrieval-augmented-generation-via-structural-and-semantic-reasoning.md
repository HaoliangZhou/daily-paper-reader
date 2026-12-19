---
title: "PaX-RAG: Path-augmented and Cross relational Graph Retrieval Augmented Generation via Structural and Semantic Reasoning"
title_zh: PaX-RAG：基于结构与语义推理的路径增强与跨关系图检索增强生成
authors: "Zongsheng Cao, Bihao Zhan, Jing Li, Jinxin Shi, Yusong Hu, Anran Liu, Zigan Wang, LEI BAI, Bo Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=sc5txupZll"
tags: ["query:umr"]
score: 5.0
evidence: 基于结构与语义推理的图检索增强生成
tldr: 现有检索增强生成在处理多跳关系与结构化知识时往往语义与结构割裂，难以同时刻画路径与跨关系信息。该文提出PaX-RAG框架，通过路径增强与跨关系建模，将结构推理与语义推理结合用于图检索增强生成。方法在知识图谱检索场景中提升了多跳证据的召回与生成质量，为结构化检索增强提供了一种可复用的推理路径设计。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有检索增强生成方法在处理知识图谱中的多跳路径与跨关系语义时推理不足。
method: 提出PaX-RAG，联合路径增强与跨关系结构建模，并融合结构推理与语义推理进行图检索。
result: 在知识图谱检索增强生成任务中，该方法提升了多跳证据检索与最终生成的效果。
conclusion: 表明将结构推理与语义推理统一建模可显著增强图检索增强生成的可用性。
---

## Abstract
RAG

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于结构与语义推理的图检索增强生成。

### 2. 核心内容
现有检索增强生成在处理多跳关系与结构化知识时往往语义与结构割裂，难以同时刻画路径与跨关系信息。该文提出PaX-RAG框架，通过路径增强与跨关系建模，将结构推理与语义推理结合用于图检索增强生成。方法在知识图谱检索场景中提升了多跳证据的召回与生成质量，为结构化检索增强提供了一种可复用的推理路径设计。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=sc5txupZll](https://openreview.net/forum?id=sc5txupZll)
