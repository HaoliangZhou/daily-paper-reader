---
title: "LightRetriever: A LLM-based Text Retrieval Architecture with Extremely Faster Query Inference"
title_zh: LightRetriever：查询推理极快的基于大语言模型的文本检索架构
authors: "Guangyuan Ma, Yongliang Ma, Xuanrui Gou, Zhenpeng Su, Ming Zhou, Songlin Hu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=vNEY32I8Y8"
tags: ["query:umr"]
score: 5.0
evidence: 面向基于大模型的文本检索的轻量查询编码
tldr: 基于大语言模型的文本检索虽提升效果，但在线查询编码需要服务完整LLM，导致吞吐低、部署成本高。本文提出LightRetriever，文档仍由完整LLM离线编码，而查询编码被简化为不超过一次嵌入查找的轻量操作。实验表明相比在A800 GPU上服务完整LLM，该方法大幅提升查询吞吐并降低资源消耗，为高效检索部署提供了新架构。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 基于大模型的文本检索在线查询编码代价高，吞吐受限且在线部署资源需求大。
method: 提出LightRetriever，保留完整LLM离线编码文档，但将查询编码简化为不超过一次嵌入查找的轻量计算。
result: 相比在A800 GPU上服务完整LLM，该方法显著降低查询推理开销并提升吞吐。
conclusion: 为高效在线检索提供了轻量查询编码的可行架构。
---

## Abstract
Large Language Models (LLMs)-based text retrieval retrieves documents relevant to search queries based on vector similarities. Documents are pre-encoded offline, while queries arrive in real-time, necessitating an efficient online query encoder. Although LLMs significantly enhance retrieval capabilities, serving deeply parameterized LLMs slows down query inference throughput and increases demands for online deployment resources. In this paper, we propose LightRetriever, a novel LLM-based retriever with extremely lightweight query encoders. Our method retains a full-sized LLM for document encoding, but reduces the workload of query encoding to no more than an embedding lookup. Compared to serving a full LLM on an A800 GPU, our method achieves over a thousand times of speedup in query encoding and over 10× increase in end-to-end retrieval throughput. Extensive experiments on large-scale retrieval benchmarks show that LightRetriever generalizes well across diverse tasks, maintaining an average of 95% retrieval performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向基于大模型的文本检索的轻量查询编码。

### 2. 核心内容
基于大语言模型的文本检索虽提升效果，但在线查询编码需要服务完整LLM，导致吞吐低、部署成本高。本文提出LightRetriever，文档仍由完整LLM离线编码，而查询编码被简化为不超过一次嵌入查找的轻量操作。实验表明相比在A800 GPU上服务完整LLM，该方法大幅提升查询吞吐并降低资源消耗，为高效检索部署提供了新架构。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=vNEY32I8Y8](https://openreview.net/forum?id=vNEY32I8Y8)
