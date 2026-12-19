---
title: "Retriever Portfolios: A Principled Approach to Adaptive RAG"
title_zh: 检索器组合：自适应RAG的原则化方法
authors: "Miltiadis Stouras, Vincent Cohen-Addad, Silvio Lattanzi, Ola Svensson"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/fca390c3d22e4bfe5d97590506e68b7db1c0559f.pdf"
tags: ["query:umr"]
score: 5.0
evidence: 面向自适应检索的检索器组合与路由
tldr: 现有RAG系统通常只依赖单一检索器和固定超参数，难以应对从简单事实问答到多跳推理的异构查询。本文提出检索器组合方法，从候选池中自动选择小而多样的检索器子集，并以期望best-of-k目标形式化，给出近似最优的组合构建算法与路由流程。在多个问答基准上，所学组合持续优于单检索器和朴素多检索器基线。该工作为自适应检索提供了理论保证与实用方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有RAG系统普遍只用一个检索器和固定超参数，难以覆盖从事实问答到多跳推理的异构查询分布。
method: 从候选检索器池中自动挑选小而多样的组合，并以期望best-of-k目标形式化，配合近似最优的组合构建算法与路由流程。
result: 在多个问答基准上，学到的检索器组合与路由流程持续优于单检索器和朴素多检索器基线。
conclusion: 该工作为自适应检索提供了带理论保证的组合构建方案，拓展了多检索器协同的实用路径。
---

## Abstract
Retrieval-augmented generation (RAG) systems typically rely on a single
retriever and a single set of hyperparameters, despite facing highly
heterogeneous queries that range from simple factoid questions to complex
multi-hop reasoning. We propose a method that automatically selects a small, 
diverse subset of retrievers (a portfolio) from a large pool of candidates, to cover 
different regions of the target query distribution.
We formalize this setting via an expected best-of-$k$ objective over 
the query distribution and show that it admits an efficient portfolio construction 
algorithm with near-optimal guarantees. Across multiple QA benchmarks, our learned
portfolios and router pipeline consistently outperform
single-retriever and naive multi-retriever baselines on both retrieval metrics and answer quality. 
In addition, compared to inference-time hyperparameter tuning approaches, fixed portfolios 
enable parallel retrieval and LLM calls, achieving comparable (and sometimes better) accuracy 
with substantially lower latency and token cost.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向自适应检索的检索器组合与路由。

### 2. 核心内容
现有RAG系统通常只依赖单一检索器和固定超参数，难以应对从简单事实问答到多跳推理的异构查询。本文提出检索器组合方法，从候选池中自动选择小而多样的检索器子集，并以期望best-of-k目标形式化，给出近似最优的组合构建算法与路由流程。在多个问答基准上，所学组合持续优于单检索器和朴素多检索器基线。该工作为自适应检索提供了理论保证与实用方案。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=NyGHaciFrK](https://openreview.net/forum?id=NyGHaciFrK)
