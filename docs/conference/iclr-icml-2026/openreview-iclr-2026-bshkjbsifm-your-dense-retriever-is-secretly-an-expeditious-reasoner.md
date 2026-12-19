---
title: Your Dense Retriever is Secretly an Expeditious Reasoner
title_zh: 你的稠密检索器其实是一位高效的推理者
authors: "Yichi zhang, Jun Bai, Zhixin Cai, Shuhan Qin, Zhuofan Chen, Guanjinghua, Wenge Rong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=BshkjbSIFm"
tags: ["query:umr"]
score: 5.0
evidence: 在稠密推理与LLM推理之间路由查询的混合查询推理检索框架
tldr: 稠密检索器在处理推理密集型查询时表现不佳，而普遍使用大语言模型改写查询又会带来显著计算开销。本文提出自适应查询推理框架AdaQR，由推理路由器将每个查询分配给快速的稠密推理或深度的LLM推理，其中稠密推理直接在嵌入空间中模拟LLM式推理过程。在BRIGHT等大规模检索基准上的实验表明，该方法能在效率与精度之间实现可控权衡，为复杂查询检索提供了新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 稠密检索器难以处理推理密集型查询，而普遍使用LLM改写查询又会带来巨大计算开销。
method: 提出AdaQR框架，由推理路由器把查询分配给快速稠密推理或深度LLM推理，稠密推理在嵌入空间模拟LLM式推理。
result: 在BRIGHT等大规模检索基准上实现效率与精度的可控权衡。
conclusion: 说明嵌入空间推理可在不牺牲效率的前提下提升复杂查询检索能力。
---

## Abstract
Dense retrievers enhance retrieval by encoding queries and documents into continuous vectors, but they often struggle with reasoning-intensive queries. Although Large Language Models (LLMs) can reformulate queries to capture complex reasoning, applying them universally incurs significant computational cost. In this work, we propose Adaptive Query Reasoning (AdaQR), a hybrid query rewriting framework. Within this framework, a Reasoner Router dynamically directs each query to either fast dense reasoning or deep LLM reasoning. 
The dense reasoning is achieved by the Dense Reasoner, which performs LLM-style reasoning directly in the embedding space, enabling a controllable trade-off between efficiency and accuracy. Experiments on large-scale retrieval benchmarks BRIGHT show that AdaQR reduces reasoning cost by 28% while preserving—or even improving—retrieval performance by 7%.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
在稠密推理与LLM推理之间路由查询的混合查询推理检索框架。

### 2. 核心内容
稠密检索器在处理推理密集型查询时表现不佳，而普遍使用大语言模型改写查询又会带来显著计算开销。本文提出自适应查询推理框架AdaQR，由推理路由器将每个查询分配给快速的稠密推理或深度的LLM推理，其中稠密推理直接在嵌入空间中模拟LLM式推理过程。在BRIGHT等大规模检索基准上的实验表明，该方法能在效率与精度之间实现可控权衡，为复杂查询检索提供了新思路。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=BshkjbSIFm](https://openreview.net/forum?id=BshkjbSIFm)
