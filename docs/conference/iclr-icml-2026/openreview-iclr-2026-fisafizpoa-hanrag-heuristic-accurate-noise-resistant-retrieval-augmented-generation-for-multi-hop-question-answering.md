---
title: "HANRAG: Heuristic Accurate Noise-resistant Retrieval-Augmented Generation for Multi-hop Question Answering"
title_zh: HANRAG：面向多跳问答的启发式精准抗噪检索增强生成
authors: "Duolin sun, Dan Yang, Yue Shen, Yihan Jiao, Zhehao Tan, Jie Feng, Lianzhen Zhong, Jian Wang, Peng Wei, Jinjie Gu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=FiSafizPOA"
tags: ["query:umr"]
score: 5.0
evidence: 面向多跳问答的启发式抗噪检索增强生成
tldr: 检索增强生成在融合信息检索与大语言模型方面已有成效，但面对多跳查询仍存在迭代检索浪费步骤、原始复杂查询难以召回子查询相关内容与噪声干扰等问题。本文提出HANRAG，采用启发式策略实现精准且抗噪的检索增强生成。实验表明该方法在多跳问答任务上以更少检索步数取得更优效果，提升了RAG在复杂查询场景下的效率与准确性。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有RAG在多跳查询中过度迭代检索且召回噪声大，效率与准确性不足。
method: 提出HANRAG，用启发式策略分解查询并过滤噪声以实现精准检索增强生成。
result: 在多跳问答任务上以更少检索步数取得优于基线方法的答案质量。
conclusion: 为复杂多跳查询场景下的高效抗噪检索增强生成提供了新方案。
---

## Abstract
The Retrieval-Augmented Generation (RAG) approach enhances question-answering systems and dialogue generation tasks by integrating information retrieval (IR) technologies with large language models (LLMs). This strategy, which retrieves information from external knowledge bases to bolster the response capabilities of generative models, has achieved certain successes. However, current RAG methods still face numerous challenges when dealing with multi-hop queries. For instance, some approaches overly rely on iterative retrieval, wasting too many retrieval steps on compound queries. Additionally, using the original complex query for retrieval may fail to capture content relevant to specific sub-queries, resulting in noisy retrieved content. If the noise is not managed, it can lead to the problem of noise accumulation. To address these issues, we introduce HANRAG, a novel heuristic-based framework designed to efficiently tackle problems of varying complexity. Driven by a powerful revelator, HANRAG routes queries, decomposes them into sub-queries, and filters noise from retrieved documents. This enhances the system's adaptability and noise resistance, making it highly capable of handling diverse queries.  We compare the proposed framework against other leading industry methods across various benchmarks. The results demonstrate that our framework obtains superior performance in both single-hop and multi-hop question-answering tasks. We will release the code and benchmark after this paper is accepted.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多跳问答的启发式抗噪检索增强生成。

### 2. 核心内容
检索增强生成在融合信息检索与大语言模型方面已有成效，但面对多跳查询仍存在迭代检索浪费步骤、原始复杂查询难以召回子查询相关内容与噪声干扰等问题。本文提出HANRAG，采用启发式策略实现精准且抗噪的检索增强生成。实验表明该方法在多跳问答任务上以更少检索步数取得更优效果，提升了RAG在复杂查询场景下的效率与准确性。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=FiSafizPOA](https://openreview.net/forum?id=FiSafizPOA)
