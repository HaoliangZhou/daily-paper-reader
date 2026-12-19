---
title: "FREESON: Retriever-Free Retrieval-Augmented Reasoning via Corpus-Traversing MCTS"
title_zh: FREESON：通过语料遍历蒙特卡洛树搜索的无检索器检索增强推理
authors: "Chaeeun Kim, Seungone Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=au9aGVAaTJ"
tags: ["query:umr"]
score: 5.0
evidence: 无检索器的检索增强推理与语料遍历搜索
tldr: 现有检索增强推理依赖独立检索器，推理模型只能决定何时检索与如何查询，带来额外成本与表征瓶颈。本文提出FREESON，把检索视为在语料中定位含答案路径的问题，用蒙特卡洛树搜索让大推理模型直接遍历语料完成检索增强推理。实验显示该方法无需外部检索器即可取得良好推理表现，为端到端检索增强推理提供了新视角。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有检索增强推理依赖独立检索模型，成本高且检索器嵌入空间的表征瓶颈会引发错误。
method: 提出FREESON，将检索从序列匹配重新定义为在语料中定位含答案路径，用蒙特卡洛树搜索让推理模型自主遍历语料。
result: 实验表明无需独立检索器即可在多步推理任务上取得有竞争力的检索增强推理效果。
conclusion: 说明推理模型可自行完成检索定位，摆脱对外部检索器与嵌入空间的依赖。
---

## Abstract
Large Reasoning Models (LRMs) have demonstrated remarkable capabilities in multi-step reasoning and calling search engines at appropriate steps. However, existing retrieval-augmented reasoning approaches rely on separate retrieval models, limiting the LRM's role in retrieval to deciding when to retrieve and how to query. This separation not only increases hardware and operational costs but also leads to errors in the retrieval process due to the representation bottleneck, a phenomenon where the retriever's embedding space lacks sufficient expressiveness to capture the distinctions required by the generator. To address this, we shift our perspective on retrieval from sequence-to-sequence matching to locating the answer-containing paths within the corpus, and propose a novel framework called FREESON (Retriever-FREE Retrieval-Augmented ReaSONing). This framework enables LRMs to directly interact with external knowledge by acting as both a generator and a retriever, thereby autonomously acquiring relevant information. To achieve this, we introduce a variant of the MCTS algorithm specialized for the retrieval task, which we call CT-MCTS (Corpus-Traversing Monte Carlo Tree Search). In this algorithm, LRMs traverse through the corpus toward answer-containing regions. Experiments on five open-domain QA benchmarks covering both single-hop and multi-hop questions demonstrate that FREESON achieves an average improvement of 14.4% in EM and F1 over four multi-step reasoning models with a separate retriever, and it also performs comparably to the strongest baseline, surpassing it by 3% on PopQA and 2WikiMultihopQA, and by 12% on the fact-checking benchmark FEVER.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
无检索器的检索增强推理与语料遍历搜索。

### 2. 核心内容
现有检索增强推理依赖独立检索器，推理模型只能决定何时检索与如何查询，带来额外成本与表征瓶颈。本文提出FREESON，把检索视为在语料中定位含答案路径的问题，用蒙特卡洛树搜索让大推理模型直接遍历语料完成检索增强推理。实验显示该方法无需外部检索器即可取得良好推理表现，为端到端检索增强推理提供了新视角。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=au9aGVAaTJ](https://openreview.net/forum?id=au9aGVAaTJ)
