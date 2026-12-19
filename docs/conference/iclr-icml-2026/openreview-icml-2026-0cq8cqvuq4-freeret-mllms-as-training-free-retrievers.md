---
title: "FreeRet: MLLMs as Training-Free Retrievers"
title_zh: FreeRet：将多模态大语言模型用作免训练检索器
authors: "Yuhan Zhu, Xiangyu Zeng, Chenting Wang, Xinhao Li, Chunxu Liu, Yicheng Xu, Ziang Yan, Yi Wang, Limin Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/f69effeaca53b51c973055a4d800261525ec0565.pdf"
tags: ["query:umr"]
score: 10.0
evidence: 将现成MLLM转化为免训练多模态检索器
tldr: 现有多模态检索通常需要将MLLM进行大规模后训练才能转为对比编码器，代价高昂。该文提出FreeRet，无需额外训练即可把任意现成MLLM改造成两阶段检索器：先由模型直接导出语义忠实的嵌入完成快速候选召回，再利用其推理能力精确重排。框架通过绕过词法对齐层、显式先验条件化等方式提升表示质量，在混合模态检索中取得有效结果，降低了通用多模态检索的部署门槛。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 把MLLM改造成检索编码器通常需要昂贵的后训练，限制了多模态检索的通用性。
method: 提出FreeRet两阶段免训练框架，从现成MLLM导出语义嵌入做召回，再用推理重排。
result: 在混合模态检索任务上无需额外训练即取得强效果，验证了现成MLLM的检索潜力。
conclusion: 为通用多模态检索提供了一种即插即用、无需训练的MLLM利用范式。
---

## Abstract
Multimodal large language models (MLLMs) are emerging as versatile foundations for mixed-modality retrieval.
Yet, they often require heavy post-hoc training to convert them into contrastive encoders for retrieval.
This work asks: \textit{Can off-the-shelf MLLMs serve as powerful retrievers without additional training?}
We present \textbf{FreeRet}, a plug‑and‑play framework that turns any MLLM into a two‑stage retriever.
FreeRet first derives semantically grounded embeddings directly from the model for fast candidate search, and then exploits its reasoning ability for precise reranking.
The framework contributes three advances: bypassing lexical alignment layers to obtain semantically faithful embeddings, conditioning representation generation with explicit priors, and mitigating framing effect in reranking via neutral choice framing.
On the MMEB and MMEB-V2, FreeRet substantially outperforms models trained on millions of pairs.
Beyond benchmarks, FreeRet is model-agnostic and scales seamlessly across MLLM families and sizes, preserves their generative abilities, supports arbitrary modality combinations, and unifies retrieval, reranking, and generation into end-to-end RAG within a single model.
Our findings demonstrate that pretrained MLLMs, when carefully harnessed, can serve as strong retrieval engines without training, closing a critical gap in their role as generalists.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将现成MLLM转化为免训练多模态检索器。

### 2. 核心内容
现有多模态检索通常需要将MLLM进行大规模后训练才能转为对比编码器，代价高昂。该文提出FreeRet，无需额外训练即可把任意现成MLLM改造成两阶段检索器：先由模型直接导出语义忠实的嵌入完成快速候选召回，再利用其推理能力精确重排。框架通过绕过词法对齐层、显式先验条件化等方式提升表示质量，在混合模态检索中取得有效结果，降低了通用多模态检索的部署门槛。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=0Cq8Cqvuq4](https://openreview.net/forum?id=0Cq8Cqvuq4)
