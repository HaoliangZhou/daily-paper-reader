---
title: "FreeRet: MLLMs as Training-Free Retrievers"
title_zh: FreeRet：无需训练的多模态大模型检索器
authors: "Yuhan Zhu, Xiangyu Zeng, Chenting Wang, Xinhao Li, Yicheng Xu, Ziang Yan, Yi Wang, Limin Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=OxDdAscau3"
tags: ["query:umr"]
score: 10.0
evidence: 现成多模态大模型作为免训练混合模态检索器
tldr: 多模态大语言模型虽具备通用基础能力，但用于混合模态检索往往需要大量后训练才能转成对比编码器。本文提出FreeRet，一种即插即用框架，直接从现成MLLM提取语义忠实的嵌入用于候选搜索，再用其推理能力做精确重排，并绕过词法对齐层与引入先验条件。实验表明无需训练即可获得强检索性能，为通用多模态检索提供了低成本方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态大模型虽被视为混合模态检索的通用基础，但转换为对比编码器通常需要大量后训练。
method: 提出FreeRet即插即用框架，直接从MLLM提取语义嵌入做候选召回，再利用其推理能力进行精确重排。
result: 实验表明现成MLLM无需额外训练即可作为强检索器，在混合模态检索上取得有效性能。
conclusion: 证明无需后训练即可释放MLLM的检索能力，推动通用多模态检索的发展。
---

## Abstract
Multimodal large language models (MLLMs) are emerging as versatile foundations for mixed-modality retrieval.
Yet, they often require heavy post-hoc training to convert them into contrastive encoders for retrieval.
This work asks: \textit{Can off-the-shelf MLLMs serve as powerful retrievers without additional training?}
We present \textbf{FreeRet}, a plug‑and‑play framework that turns any MLLM into a two‑stage retriever.
FreeRet first derives semantically grounded embeddings directly from the model for fast candidate search, and then exploits its reasoning ability for precise reranking.
The framework contributes three advances: bypassing lexical alignment layers to obtain semantically faithful embeddings, conditioning representation generation with explicit priors, and mitigating framing effect in reranking via neutral choice framing.
On the MMEB and MMEB-V2 benchmarks spanning 46 datasets, FreeRet substantially outperforms models trained on millions of pairs.
Beyond benchmarks, FreeRet is model-agnostic and scales seamlessly across MLLM families and sizes, preserves their generative abilities, supports arbitrary modality combinations, and unifies retrieval, reranking, and generation into end-to-end RAG within a single model.
Our findings demonstrate that pretrained MLLMs, when carefully harnessed, can serve as strong retrieval engines without training, closing a critical gap in their role as generalists.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
现成多模态大模型作为免训练混合模态检索器。

### 2. 核心内容
多模态大语言模型虽具备通用基础能力，但用于混合模态检索往往需要大量后训练才能转成对比编码器。本文提出FreeRet，一种即插即用框架，直接从现成MLLM提取语义忠实的嵌入用于候选搜索，再用其推理能力做精确重排，并绕过词法对齐层与引入先验条件。实验表明无需训练即可获得强检索性能，为通用多模态检索提供了低成本方案。

### 3. 对应检索需求
universal multimodal retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=OxDdAscau3](https://openreview.net/forum?id=OxDdAscau3)
