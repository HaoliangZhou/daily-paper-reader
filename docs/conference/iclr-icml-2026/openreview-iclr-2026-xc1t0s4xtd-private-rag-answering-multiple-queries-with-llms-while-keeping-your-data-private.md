---
title: "Private-RAG: Answering Multiple Queries with LLMs while Keeping Your Data Private"
title_zh: Private-RAG：在保护数据隐私的前提下用大模型回答多查询
authors: "Ruihan Wu, Erchi Wang, Zhiyuan Zhang, Yu-Xiang Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Xc1t0S4xtD"
tags: ["query:umr"]
score: 4.0
evidence: 多查询设定下的差分隐私检索增强生成
tldr: RAG在推理时从外部语料检索文档，若语料含敏感信息则存在泄露风险，而现有差分隐私RAG仅考虑单查询设定，不符合实际使用。本文研究多查询场景并提出MURAG与MURAG-Ada两种DP-RAG算法，通过个体隐私过滤器使累计隐私损失只取决于文档被检索频次。实验表明新方法在保证隐私的同时提升了实用性。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有差分隐私RAG只覆盖单查询场景，无法满足多查询下敏感语料不被泄露的实际需求。
method: 提出MURAG与MURAG-Ada两种DP-RAG算法，用个体隐私过滤器使累计隐私损失取决于文档被检索的频次。
result: 在多查询设定下，新算法在维持差分隐私保证的同时显著改善了回答效用。
conclusion: 该工作将隐私保护的检索增强生成推进到更现实的多查询使用场景。
---

## Abstract
Retrieval-augmented generation (RAG) enhances large language models (LLMs) by retrieving documents from an external corpus at inference time. When this corpus contains sensitive information, however, unprotected RAG systems are at risk of leaking private information. Prior work has introduced differential privacy (DP) guarantees for RAG, but only in single-query settings, which fall short of realistic usage. In this paper, we study the more practical multi-query setting and propose two DP-RAG algorithms. The first, MURAG, leverages an individual privacy filter so that the accumulated privacy loss only depends on how frequently each document is retrieved rather than the total number of queries. The second, MURAG-Ada, further improves utility by privately releasing query-specific thresholds, enabling more precise selection of relevant documents. Our experiments across multiple LLMs and datasets demonstrate that the proposed methods scale to hundreds of queries within a practical DP budget ($\varepsilon\approx10$), while preserving meaningful utility.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多查询设定下的差分隐私检索增强生成。

### 2. 核心内容
RAG在推理时从外部语料检索文档，若语料含敏感信息则存在泄露风险，而现有差分隐私RAG仅考虑单查询设定，不符合实际使用。本文研究多查询场景并提出MURAG与MURAG-Ada两种DP-RAG算法，通过个体隐私过滤器使累计隐私损失只取决于文档被检索频次。实验表明新方法在保证隐私的同时提升了实用性。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=Xc1t0S4xtD](https://openreview.net/forum?id=Xc1t0S4xtD)
