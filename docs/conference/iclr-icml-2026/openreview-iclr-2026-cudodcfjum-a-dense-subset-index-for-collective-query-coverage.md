---
title: A Dense Subset Index for Collective Query Coverage
title_zh: 面向集体查询覆盖的稠密子集索引
authors: "Kartik Nair, Pritish Chakraborty, Atharva Abhijit Tambat, Indradyumna Roy, Soumen Chakrabarti, Anirban Dasgupta, Abir De"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=cUdODCFjUM"
tags: ["query:umr"]
score: 5.0
evidence: 面向多条目协同覆盖查询的稠密检索索引
tldr: 传统检索假定单个条目即可回应查询，但在多跳问答与文本到SQL等场景中，信息需由多个条目协同拼合而成。本文把这一需求形式化为寻找一小组稠密向量能共同覆盖查询向量的条目集合，并将覆盖度建模为次模目标，从而实现亚线性时间的近似最优检索。工作为需要信息聚合的检索场景提供了新的索引与优化视角，对多模态检索的集合式召回亦有借鉴意义。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多跳问答与文本到SQL等场景中信息分散于多个条目，需要协同召回而非单条最优。
method: 将查询覆盖建模为次模目标，设计稠密子集索引以亚线性时间检索近最优覆盖条目集合。
result: 实现了在语料规模亚线性时间内获取近似最优覆盖集合的检索能力。
conclusion: 把检索从条目竞争转向集体覆盖，为复杂信息聚合任务提供可扩展的索引方法。
---

## Abstract
In traditional information retrieval, corpus items compete with each other to occupy top ranks in response to a query.  In contrast, in many recent retrieval scenarios associated with complex, multi-hop question answering or text-to-SQL, items are not self-complete: they must instead collaborate, i.e., information from multiple items must be combined to respond to the query. In the context of modern dense retrieval, this need translates into finding a small collection of corpus items whose contextual word vectors collectively cover the contextual word vectors of the query. The central challenge is to retrieve a near-optimal collection of covering items in time that is sublinear in corpus size. By establishing coverage as a submodular objective, we enable successive dense index probes to quickly assemble an item collection that achieves near-optimal coverage.  Successive query vectors are iteratively `edited', and the dense index is built using random projections of a novel, lifted dense vector space. Beyond rigorous theoretical guarantees, we report on a scalable implementation of this new form of vector database. Extensive experiments establish the empirical success of DISCo, in terms of the best coverage vs. query latency tradeoffs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多条目协同覆盖查询的稠密检索索引。

### 2. 核心内容
传统检索假定单个条目即可回应查询，但在多跳问答与文本到SQL等场景中，信息需由多个条目协同拼合而成。本文把这一需求形式化为寻找一小组稠密向量能共同覆盖查询向量的条目集合，并将覆盖度建模为次模目标，从而实现亚线性时间的近似最优检索。工作为需要信息聚合的检索场景提供了新的索引与优化视角，对多模态检索的集合式召回亦有借鉴意义。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=cUdODCFjUM](https://openreview.net/forum?id=cUdODCFjUM)
