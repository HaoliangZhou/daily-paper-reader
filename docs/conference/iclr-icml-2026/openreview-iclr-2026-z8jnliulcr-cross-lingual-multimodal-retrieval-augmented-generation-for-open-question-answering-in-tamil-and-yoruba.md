---
title: Cross-Lingual Multimodal Retrieval-Augmented Generation for Open Question Answering in Tamil and Yoruba
title_zh: 面向泰米尔语与约鲁巴语的跨语言多模态检索增强生成开放问答
authors: "Kiran Raja, Mobareji Abejide, Arya Ram, Utkarsh Sharma, Michael Saxon, Kevin Zhu, Sunishchal Dev"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Z8JNliulCr"
tags: ["query:umr"]
score: 7.0
evidence: 跨语言多模态检索增强生成基准与流水线
tldr: 多模态检索增强生成在低资源语言上的迁移能力尚缺乏系统评测。该文提出LR-MMQA基准，基于WebQA与MultimodalQA的最难样本，经LLM辅助翻译、人工校验与文化适配改写构建高质量低资源评测集。作者同时提出XM-RAG跨语言多模态检索增强流水线，取得38.1的答案准确率，为低资源语言的多模态检索与推理研究提供了基准与方法参考。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态RAG在低资源语言上的迁移能力缺乏评测，相关基准与流水线尚属空白。
method: 构建LR-MMQA跨语言多模态检索基准，并提出XM-RAG跨语言多模态检索增强流水线。
result: XM-RAG在低资源语言多模态问答上取得38.1的答案准确率，验证了流水线有效性。
conclusion: 为低资源语言场景的多模态检索与推理提供了可复用的基准与基线方法。
---

## Abstract
As large language models (LLMs) with retrieval augmented generation (RAG) gain traction in multimodal knowledge base question answering (KBQA), concerns about their transfer to low resource languages (LRLs) remain unaddressed. We introduce LR-MMQA, a benchmark evaluating multimodal cross lingual retrieval and reasoning in LRLs. Using the hardest examples from WebQA and MultimodalQA, we build a high quality LRL benchmark through LLM assisted translation, human validation, and culturally aligned rewriting that reflects native speaker phrasing (i.e. what a native speaker would naturally ask) while preserving answerability. We also present XM-RAG, a cross lingual multimodal RAG pipeline for LRLs that reaches 38.1 answer accuracy, more than 7.8 points above the next best baseline. LR-MMQA exposes major performance gaps and failure modes in current systems. Notably, all baselines perform far below top English results (WebQA 64.4 and MultimodalQA 73.48), showing that existing methods still struggle with complex tasks in LRL settings. By releasing LR-MMQA and XM-RAG, we offer a resource to evaluate and address these gaps and guide progress toward equitable multimodal KBQA.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
跨语言多模态检索增强生成基准与流水线。

### 2. 核心内容
多模态检索增强生成在低资源语言上的迁移能力尚缺乏系统评测。该文提出LR-MMQA基准，基于WebQA与MultimodalQA的最难样本，经LLM辅助翻译、人工校验与文化适配改写构建高质量低资源评测集。作者同时提出XM-RAG跨语言多模态检索增强流水线，取得38.1的答案准确率，为低资源语言的多模态检索与推理研究提供了基准与方法参考。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=Z8JNliulCr](https://openreview.net/forum?id=Z8JNliulCr)
