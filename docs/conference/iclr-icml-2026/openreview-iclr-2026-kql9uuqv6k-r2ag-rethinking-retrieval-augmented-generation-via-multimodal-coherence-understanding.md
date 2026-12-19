---
title: "R$^2$AG: Rethinking Retrieval-Augmented Generation via Multimodal Coherence Understanding"
title_zh: R²AG：通过多模态连贯性理解重新思考检索增强生成
authors: "Jing Tang, Weizhi Du, Siyuan Yuan, Jiechao Gao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=KQL9UuQv6k"
tags: ["query:umr"]
score: 8.0
evidence: 基于属性图连贯性理解的多模态检索增强生成
tldr: 现有多模态检索增强生成难以准确刻画文本与视觉元素之间的复杂结构关系，检索结果缺乏连贯性。本文提出R2AG框架，将多模态内容表示为多级属性图的节点与边，以捕捉超越传统嵌入距离的语义关系，并用隐式思维链缓解多跳带来的图复杂度膨胀。实验显示该方法显著提升了多模态连贯性理解与生成质量。该工作为多模态检索提供了图结构化的新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有多模态检索增强生成难以准确捕捉文本与视觉元素间的复杂结构关系。
method: 将多模态内容组织为多级属性图的节点与边，并引入隐式思维链应对多跳图复杂度增长。
result: 在多模态连贯性理解与生成任务上取得显著提升，优于依赖嵌入距离的传统方法。
conclusion: 图结构化的检索表示可突破嵌入距离局限，为多模态检索增强生成提供新范式。
---

## Abstract
While Multimodal Retrieval-Augmented Generation (MRAG) has shown promise in enhancing large language models, existing approaches are difficult to accurately capture the complex structural relationships between text and visual elements. This paper introduces R$^2$AG  (Rethinking Retrieval-Augmented Generation), a novel framework that extends MRAG to multimodal multi-level property graphs, significantly improving multimodal coherence understanding. Our approach represents multimodal content as interconnected nodes and edges in a property graph, capturing semantically rich relationships beyond conventional embedding distances. To address the exponential growth of graph complexity with additional hops, we propose an Implicit Chain-of-Thought (Implicit-CoT) technique that efficiently partitions and analyzes local subgraphs while deriving comprehensive features from both node semantics and structural properties. Additionally, we develop an improved graph matching algorithm that not only considers feature consistency but also recognizes semantic approximations and prioritizes rare entities, enhancing matching accuracy and robustness. Extensive experiments on public datasets demonstrate that R$^2$AG outperforms state-of-the-art methods in multiple tasks requiring deep multimodal coherence understanding. Our code is available at \url{https://anonymous.4open.science/r/R2AG-4F58/}.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于属性图连贯性理解的多模态检索增强生成。

### 2. 核心内容
现有多模态检索增强生成难以准确刻画文本与视觉元素之间的复杂结构关系，检索结果缺乏连贯性。本文提出R2AG框架，将多模态内容表示为多级属性图的节点与边，以捕捉超越传统嵌入距离的语义关系，并用隐式思维链缓解多跳带来的图复杂度膨胀。实验显示该方法显著提升了多模态连贯性理解与生成质量。该工作为多模态检索提供了图结构化的新思路。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=KQL9UuQv6k](https://openreview.net/forum?id=KQL9UuQv6k)
