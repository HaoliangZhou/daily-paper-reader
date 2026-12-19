---
title: "MetaEmbed: Scaling Multimodal Retrieval at Test-Time with Flexible Late Interaction"
title_zh: MetaEmbed：以灵活晚期交互在测试时扩展多模态检索
authors: "Zilin Xiao, Qi Ma, Mengting Gu, Chun-cheng Jason Chen, Xintao Chen, Vicente Ordonez, Vijai Mohan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=yKDqg9HwZX"
tags: ["query:umr"]
score: 9.0
evidence: 以灵活晚期交互构造紧凑多向量多模态嵌入以支持可扩展检索
tldr: 现有通用多模态嵌入模型要么把查询与候选压缩为单向量而损失细粒度信息，要么产生过多向量使多向量检索代价高昂。本文提出MetaEmbed框架，训练时在输入序列附加固定数量的可学习元词，测试时取其末层上下文表示作为紧凑而富有表达力的多向量嵌入。实验表明该方法在保持检索效率的同时提升细粒度语义匹配能力，为大规模多模态检索的嵌入构造与交互提供了新范式。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有通用多模态嵌入要么压缩为单向量损失细粒度信息，要么产生过多向量导致检索代价过高。
method: MetaEmbed在训练时附加固定数量的可学习元词，测试时用其末层表示作为紧凑多向量嵌入并支持灵活晚期交互。
result: 在多模态检索基准上以更低开销取得更强性能，实现可扩展的细粒度检索。
conclusion: 表明少量元词即可兼顾表达力与效率，为大规模多模态检索嵌入构造提供新范式。
---

## Abstract
Universal multimodal embedding models have achieved great success in capturing semantic relevance between queries and candidates. However, current methods either condense queries and candidates into a single vector, potentially limiting the expressiveness for fine-grained information, or produce too many vectors that are prohibitively expensive for multi-vector retrieval. In this work, we introduce MetaEmbed, a new framework for multimodal retrieval that rethinks how multimodal embeddings are constructed and interacted with at scale. During training, a fixed number of learnable Meta Tokens are appended to the input sequence. At test-time, their last-layer contextualized representations serve as compact yet expressive multi-vector embeddings. Through the proposed Matryoshka Multi-Vector Retrieval training, MetaEmbed learns to organize information by granularity across multiple vectors. As a result, we enable test-time scaling in multimodal retrieval where users can balance retrieval quality against efficiency demands by selecting the number of tokens used for indexing and retrieval interactions. Extensive evaluations on the Massive Multimodal Embedding Benchmark (MMEB) and the Visual Document Retrieval Benchmark (ViDoRe) confirm that MetaEmbed achieves state-of-the-art retrieval performance while scaling robustly to models with 32B parameters. Code is available at https://github.com/facebookresearch/MetaEmbed.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以灵活晚期交互构造紧凑多向量多模态嵌入以支持可扩展检索。

### 2. 核心内容
现有通用多模态嵌入模型要么把查询与候选压缩为单向量而损失细粒度信息，要么产生过多向量使多向量检索代价高昂。本文提出MetaEmbed框架，训练时在输入序列附加固定数量的可学习元词，测试时取其末层上下文表示作为紧凑而富有表达力的多向量嵌入。实验表明该方法在保持检索效率的同时提升细粒度语义匹配能力，为大规模多模态检索的嵌入构造与交互提供了新范式。

### 3. 对应检索需求
Multimodal Embeddings。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=yKDqg9HwZX](https://openreview.net/forum?id=yKDqg9HwZX)
