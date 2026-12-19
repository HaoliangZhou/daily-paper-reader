---
title: "Think Then Embed: Generative Context Improves Multimodal Embedding"
title_zh: 先思考再嵌入：生成式上下文提升多模态嵌入
authors: "Xuanming Cui, Jianpeng Cheng, Hong-You Chen, Satya Narayan Shukla, Abhijeet Awasthi, Xichen Pan, Chaitanya Ahuja, Shlok Kumar Mishra, Taipeng Tian, Qi Guo, Ser-Nam Lim, Aashu Singh, Xiangjun Fan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=AKXXMK5YTI"
tags: ["query:umr"]
score: 10.0
evidence: 基于多模态大模型的通用多模态嵌入与生成式推理
tldr: 现有通用多模态嵌入方法仅把多模态大模型当作编码器，忽略其生成能力，面对需要组合推理的复杂指令时表征效果下降。本文提出Think-Then-Embed框架，由生成推理链的reasoner与基于推理结果产生表征的embedder组成。实验表明该方法在复杂查询的通用多模态嵌入任务上优于纯编码范式，说明生成式推理可有效提升多模态嵌入质量。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有方法只把多模态大模型当编码器，忽略其生成能力，复杂组合推理指令下嵌入效果变差。
method: 提出Think-Then-Embed框架，由reasoner生成推理链、embedder据其产生任务特定表征。
result: 在通用多模态嵌入任务上，该方法在复杂查询场景取得优于纯编码范式的效果。
conclusion: 表明生成式推理可作为一种通用手段提升多模态嵌入质量。
---

## Abstract
There is a growing interest in Universal Multimodal Embeddings (UME), where models are required to generate task-specific representations. While recent studies show that Multimodal Large Language Models (MLLMs) perform well on such tasks, they treat MLLMs solely as encoders, overlooking their generative capacity. However, such an encoding paradigm becomes less effective as instructions become more complex and require compositional reasoning. Inspired by the proven effectiveness of chain-of-thought reasoning, we propose a general Think-Then-Embed (TTE) framework for UME, composed of a reasoner and an embedder. The reasoner MLLM first generates reasoning traces that explain complex queries, followed by an embedder that produces representations conditioned on both the original query and the intermediate reasoning. This explicit reasoning step enables more nuanced understanding of complex multimodal instructions. Our contributions are threefold. First, by leveraging a powerful MLLM reasoner, we achieve state-of-the-art performance on the MMEB-V2 benchmark, surpassing proprietary models trained on massive in-house datasets. Second, to reduce the dependency on large MLLM reasoners, we finetune a smaller MLLM reasoner using high-quality embedding-centric reasoning traces, achieving the best performance among open-source models with a 7% absolute gain over recently proposed models. Third, we investigate strategies for integrating the reasoner and embedder into a unified model for improved efficiency without sacrificing performance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于多模态大模型的通用多模态嵌入与生成式推理。

### 2. 核心内容
现有通用多模态嵌入方法仅把多模态大模型当作编码器，忽略其生成能力，面对需要组合推理的复杂指令时表征效果下降。本文提出Think-Then-Embed框架，由生成推理链的reasoner与基于推理结果产生表征的embedder组成。实验表明该方法在复杂查询的通用多模态嵌入任务上优于纯编码范式，说明生成式推理可有效提升多模态嵌入质量。

### 3. 对应检索需求
Multimodal Embeddings。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=AKXXMK5YTI](https://openreview.net/forum?id=AKXXMK5YTI)
