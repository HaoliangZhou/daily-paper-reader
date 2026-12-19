---
title: "Beyond Text-Only: Towards Multimodal Table Retrieval in Open-World"
title_zh: 超越纯文本：面向开放世界的多模态表格检索
authors: "Da Li, Keping Bi, Jiafeng Guo, Wei Yuan, Fan Yang, Tingting Gao, Xueqi Cheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4QPgqdQmYn"
tags: ["query:umr"]
score: 8.0
evidence: 保留结构与布局的多模态表格检索
tldr: 开放域表格检索需要从大规模语料中找出与自然语言查询相关的结构化表格，但现有方法多将表格展平为线性文本，丢失表头层级与布局等结构语义。本文提出多模态表格检索方法，保留表格的结构与视觉布局信息进行表示与匹配。实验表明该方法在开放世界表格检索上优于纯文本序列化基线，说明结构化多模态表示对表格检索至关重要。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有表格检索把表格序列化为线性文本，难以保留层级与空间布局语义。
method: 提出面向开放世界的多模态表格检索框架，融合表格文本、结构与视觉布局表示。
result: 在开放域表格检索任务上优于将表格展平为文本的传统基线方法。
conclusion: 表明结构化多模态表示是提升开放世界表格检索效果的关键。
---

## Abstract
Open-domain table retrieval aims to retrieve semantically relevant structured tables from a large-scale corpus in response to natural language queries. Unlike unstructured text, tables store information not only through their textual or numerical content but also through their structural properties, including hierarchical relationships between headers and cells, as well as complex spatial arrangements within the table layout. Existing methods predominantly treat table retrieval as a variant of text retrieval. They struggle to accurately preserve the rich structural semantics of diverse table formats during text serialization. Existing methods typically flatten tables into linear text sequences through row-wise or column-wise serialization, inadvertently discarding structural information. The problem becomes particularly acute when processing complex table layouts containing merged cells or irregular alignments, ultimately compromising retrieval performance. Moreover, existing methods struggle to handle embedded images within table cells. Notably, visual representations inherently preserve both structural and content information while being format-agnostic. This insight motivates our exploration of image-based table retrieval, as it can naturally overcome the challenges faced by existing methods. In this paper, we introduce TaR-ViR (Table Retrieval via Visual Representations), a new benchmark that reformulates table retrieval as a multimodal task by treating tables as images. Experiments on TaR-ViR show that this paradigm shift achieved more effective and efficient retrieval performance. Crucially, it eliminates the need for error-prone text conversion, enabling scalable collection and utilization of open-world tables. Our data are available at https://github.com/Trustworthy-Information-Access/Tab-ViR.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
保留结构与布局的多模态表格检索。

### 2. 核心内容
开放域表格检索需要从大规模语料中找出与自然语言查询相关的结构化表格，但现有方法多将表格展平为线性文本，丢失表头层级与布局等结构语义。本文提出多模态表格检索方法，保留表格的结构与视觉布局信息进行表示与匹配。实验表明该方法在开放世界表格检索上优于纯文本序列化基线，说明结构化多模态表示对表格检索至关重要。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=4QPgqdQmYn](https://openreview.net/forum?id=4QPgqdQmYn)
