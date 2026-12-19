---
title: "DeepImageSearch: Benchmarking Multimodal Agents for Context-Aware Image Retrieval in Visual Histories"
title_zh: DeepImageSearch：面向视觉历史上下文感知图像检索的多模态智能体基准
authors: "Chenlong Deng, Mengjie Deng, Junjie Wu, Dun Zeng, Teng Wang, Qingsong Xie, Jiadeng Huang, Shengjie Ma, Changwang Zhang, Zhaoxiang Wang, Jun Wang, Yutao Zhu, Zhicheng Dou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/8c83626cc4182ace747d9613669857cebf3e8c91.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 基于视觉历史的智能体式多模态图像检索基准
tldr: 现有多模态检索系统默认查询与图像的相关性可孤立度量，忽略了真实视觉流中跨时间序列的上下文依赖。本文提出DeepImageSearch智能体范式，将图像检索重新表述为对原始视觉历史的自主多步探索推理任务，并构建了基准DISBench及可扩展的数据构建方式。实验揭示了该设定下的挑战，拓展了上下文感知多模态检索的研究边界。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态检索假设查询与图像相关性可孤立判断，忽略视觉流中的时序上下文依赖。
method: 提出DeepImageSearch智能体范式，将检索变为对视觉历史的多步自主探索推理，并构建DISBench。
result: 实验显示该任务对现有模型具有挑战性，并给出了可扩展的数据构建方式。
conclusion: 拓展了上下文感知的多模态图像检索评测与研究范式。
---

## Abstract
Existing multimodal retrieval systems excel at semantic matching but implicitly assume that query-image relevance can be measured in isolation. This paradigm overlooks the rich dependencies inherent in realistic visual streams, where information is distributed across temporal sequences rather than confined to single snapshots. To bridge this gap, we introduce DeepImageSearch, a novel agentic paradigm that reformulates image retrieval as an autonomous exploration task. Models must plan and perform multi-step reasoning over raw visual histories to locate targets based on implicit contextual cues. We construct DISBench, a challenging benchmark built on interconnected visual data. To address the scalability challenge of creating context-dependent queries, we propose a human-model collaborative pipeline that employs vision-language models to mine latent spatiotemporal associations, effectively offloading intensive context discovery before human verification. Furthermore, we build a robust baseline using a modular agent framework equipped with fine-grained tools and a dual-memory system for long-horizon navigation. Extensive experiments demonstrate that DISBench poses significant challenges to state-of-the-art models, highlighting the necessity of incorporating agentic reasoning into next-generation retrieval systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于视觉历史的智能体式多模态图像检索基准。

### 2. 核心内容
现有多模态检索系统默认查询与图像的相关性可孤立度量，忽略了真实视觉流中跨时间序列的上下文依赖。本文提出DeepImageSearch智能体范式，将图像检索重新表述为对原始视觉历史的自主多步探索推理任务，并构建了基准DISBench及可扩展的数据构建方式。实验揭示了该设定下的挑战，拓展了上下文感知多模态检索的研究边界。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=nZ5kjt0Qla](https://openreview.net/forum?id=nZ5kjt0Qla)
