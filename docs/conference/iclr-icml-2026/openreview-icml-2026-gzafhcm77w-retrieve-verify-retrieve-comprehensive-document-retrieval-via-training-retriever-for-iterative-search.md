---
title: "Retrieve-Verify-Retrieve: Comprehensive Document Retrieval via Training Retriever for Iterative Search"
title_zh: 检索-验证-再检索：通过训练迭代搜索的检索器实现全面文档检索
authors: "Deniz Qian, Hung-Ting Chen, Eunsol Choi"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/bbcc029f293ad713fc5e2ee1a1b2ca4acd96b8ff.pdf"
tags: ["query:umr"]
score: 5.0
evidence: 检索-验证-再检索的迭代检索框架
tldr: 面对存在大量有效答案的查询，单轮检索难以覆盖多样化文档。作者提出检索-验证-再检索（RVR）框架，用LLM验证上一轮结果并把高质量文档追加到查询中，再以针对尚未覆盖答案训练的检索器开展下一轮检索。实验显示即使搭配现成检索器，RVR也能显著提升答案覆盖度，该工作为全面检索的迭代流程设计提供了可迁移的思路。
source: ICML-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 许多查询存在大量有效答案，单轮检索难以覆盖多样文档，需要迭代式地补充尚未覆盖的答案。
method: 提出RVR多轮框架：用LLM验证上一轮文档，将高质量文档拼接到查询中，并用针对未覆盖答案训练的检索器继续检索。
result: 即使使用现成检索器，RVR在答案覆盖度上也能取得显著提升。
conclusion: 迭代验证与检索器训练相结合可有效提升全面检索的召回覆盖，为检索流程设计提供新思路。
---

## Abstract
Comprehensively retrieving diverse documents is crucial to address many queries that admit a wide range of valid answers. We introduce retrieve-verify-retrieve (RVR), a multi-round retrieval framework for comprehensive answer coverage that adopts an iterative approach equipped with retrievers and a verifier. The framework operates iteratively: (1) output documents from a previous retrieval step are verified by an LLM, (2) verified high-quality documents are appended to the query to act as input into the following retrieval round, and (3) the subsequent retriever, which was trained to target answers not yet covered by previous rounds, retrieves additional documents. RVR works effectively even with off-the-shelf retrievers, with fine-tuned retrievers bringing additional gains. Our approach outperforms baselines, including agentic search approaches, by at least 10% relative improvement and 3% absolute gain in complete recall percentage.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
检索-验证-再检索的迭代检索框架。

### 2. 核心内容
面对存在大量有效答案的查询，单轮检索难以覆盖多样化文档。作者提出检索-验证-再检索（RVR）框架，用LLM验证上一轮结果并把高质量文档追加到查询中，再以针对尚未覆盖答案训练的检索器开展下一轮检索。实验显示即使搭配现成检索器，RVR也能显著提升答案覆盖度，该工作为全面检索的迭代流程设计提供了可迁移的思路。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=gZafHCM77W](https://openreview.net/forum?id=gZafHCM77W)
