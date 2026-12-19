---
title: "U-MARVEL: Unveiling Key Factors for Universal Multimodal Retrieval via Embedding Learning with MLLMs"
title_zh: U-MARVEL：基于MLLM嵌入学习的通用多模态检索关键因素揭示
authors: "Xiaojie Li, Chu Li, Shi-Zhe Chen, Xi Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=CUFJluq5O8"
tags: ["query:umr"]
score: 10.0
evidence: 系统研究基于MLLM嵌入学习的通用多模态检索关键因素
tldr: 通用多模态检索需处理查询与候选跨多种模态的复杂场景，现有基于MLLM的对比学习方法训练配方各异，其检索能力的内在机制缺乏系统探究，导致性能与泛化受限。本文系统复现并拆解多种训练配方，围绕嵌入学习的关键因素开展受控实验，揭示影响检索性能与泛化性的核心要素，并据此给出更优训练方案，为MLLM驱动的通用多模态嵌入学习提供了实践指导与可复用模型。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 通用多模态检索中，现有基于MLLM的对比学习方法训练配方各异，其检索能力机制缺乏系统探究。
method: 系统复现并拆解多种训练配方，围绕嵌入学习的关键因素开展受控实验分析。
result: 实验揭示若干关键因素显著影响检索性能与泛化性，并据此给出更优训练方案。
conclusion: 为MLLM驱动的通用多模态嵌入学习提供实践指导与可泛化的检索模型。
---

## Abstract
Universal multimodal retrieval (UMR), which aims to address complex retrieval tasks where both queries and candidates span diverse modalities, has been significantly advanced by the emergence of MLLMs. While state-of-the-art MLLM-based methods in the literature predominantly adopt contrastive learning principles, they often differ in their specific training recipes. Despite their success, the mechanisms underlying their retrieval capabilities remain largely unexplored, potentially resulting in suboptimal performance and limited generalization ability. To address these issues, we present a comprehensive study aimed at uncovering the key factors that drive effective embedding learning for UMR using MLLMs. We begin by implementing a general MLLM-based embedding learning pipeline, and systematically analyze the primary contributors to high-performing universal retrieval systems. Based on this, we explore various aspects of the details in embedding generation and training strategies, including progressive transition, hard negative mining and re-ranker distillation. Notably, our findings reveal that often-overlooked factors can have a substantial impact on model performance. Building on these discoveries, we introduce a unified framework termed U-MARVEL (Universal MultimodAl RetrieVal via Embedding Learning), which outperforms state-of-the-art competitors on the M-BEIR benchmark by a large margin in supervised settings, and also exhibits strong zero-shot performance on several tasks such as composed image retrieval and text-to-video retrieval. These results underscore the generalization potential of our framework across various embedding-based retrieval tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
系统研究基于MLLM嵌入学习的通用多模态检索关键因素。

### 2. 核心内容
通用多模态检索需处理查询与候选跨多种模态的复杂场景，现有基于MLLM的对比学习方法训练配方各异，其检索能力的内在机制缺乏系统探究，导致性能与泛化受限。本文系统复现并拆解多种训练配方，围绕嵌入学习的关键因素开展受控实验，揭示影响检索性能与泛化性的核心要素，并据此给出更优训练方案，为MLLM驱动的通用多模态嵌入学习提供了实践指导与可复用模型。

### 3. 对应检索需求
universal multimodal retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=CUFJluq5O8](https://openreview.net/forum?id=CUFJluq5O8)
