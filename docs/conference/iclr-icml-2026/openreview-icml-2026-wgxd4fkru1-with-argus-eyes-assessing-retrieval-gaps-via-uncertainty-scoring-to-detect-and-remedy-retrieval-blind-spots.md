---
title: "With Argus Eyes: Assessing Retrieval Gaps via Uncertainty Scoring to Detect and Remedy Retrieval Blind Spots"
title_zh: 以百目之眼：通过不确定性打分评估检索缺口以检测并修复检索盲点
authors: "Zeinab Sadat Taghavi, Ali Modarressi, Hinrich Schuetze, Andreas Marfurt"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/7b7a5f64e8ea43681293eaaef43396b068e2bafe.pdf"
tags: ["query:umr"]
score: 6.0
evidence: 通过嵌入空间不确定性打分检测检索器盲点
tldr: 检索增强生成系统的可靠性取决于检索器能否找到相关信息，但神经检索器存在将相关实体映射到嵌入空间不可达区域的盲点。本文提出检索概率分数RPS，并构建基于Wikidata关系与维基百科首段的大规模数据集，量化分析训练偏差导致的盲点风险。实验显示标准检索器存在系统性盲点，并给出检测与缓解手段，为提升RAG检索器的可召回性提供诊断工具。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 神经检索器会把语义相关实体映射到低相似度区域，形成威胁RAG可靠性的盲点。
method: 提出检索概率分数RPS，并基于Wikidata与维基百科构建数据集分析训练偏差。
result: 实验量化了标准检索器的盲点风险，并验证了检测与修复策略的有效性。
conclusion: 为诊断和缓解检索器嵌入空间盲点提供了可复用的评估与改进思路。
---

## Abstract
Reliable retrieval-augmented generation (RAG) systems depend fundamentally on the retriever’s ability to find relevant information. We show that neural retrievers used in RAG systems have blind spots, which we define as the failure to retrieve entities that are relevant to the query, but have low similarity to the query embedding. We investigate the training-induced biases that cause such blind-spot entities to be mapped to inaccessible parts of the embedding space, resulting in low retrievability.

Using a large-scale dataset constructed from Wikidata relations and first paragraphs of Wikipedia, and our proposed Retrieval Probability Score (RPS), we show that blind spot risk in standard retrievers (e.g., Contriever, ReasonIR) can be predicted pre-index from entity embedding geometry, avoiding expensive retrieval evaluations.

To address these blind spots, we introduce ARGUS, a pipeline that enables the retrievability of high-risk (low-RPS) entities through targeted document augmentation from a knowledge base (KB), first paragraphs of Wikipedia, in our case. Extensive experiments on BRIGHT, ImpliRet, and RAR-b show that ARGUS achieves consistent improvements across all evaluated retrievers (averaging +3.4 nDCG@5 and +4.5 nDCG@10 absolute points), with substantially larger gains in challenging subsets. These results establish that preemptively remedying blind spots is critical for building robust and trustworthy RAG systems (Code and data: github.com/ZeinabTaghavi/With_Argus_Eyes)

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过嵌入空间不确定性打分检测检索器盲点。

### 2. 核心内容
检索增强生成系统的可靠性取决于检索器能否找到相关信息，但神经检索器存在将相关实体映射到嵌入空间不可达区域的盲点。本文提出检索概率分数RPS，并构建基于Wikidata关系与维基百科首段的大规模数据集，量化分析训练偏差导致的盲点风险。实验显示标准检索器存在系统性盲点，并给出检测与缓解手段，为提升RAG检索器的可召回性提供诊断工具。

### 3. 对应检索需求
Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=wGxd4FKrU1](https://openreview.net/forum?id=wGxd4FKrU1)
