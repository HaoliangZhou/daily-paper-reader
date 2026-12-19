---
title: "Reflection from Retrieval: MLLM-Guided Iterative Reasoning for Zero-Shot Composed Image Retrieval"
title_zh: 检索中的反思：多模态大模型引导的零样本组合图像检索迭代推理
authors: "Nan Sun, Jing Tang, Lei Sun, Rui Chen, Yuxing Lu, Xiangxiang Chu, Hefei Ling"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=7nFf845WBB"
tags: ["query:umr"]
score: 9.0
evidence: 多模态大模型引导的零样本组合图像检索迭代推理
tldr: 零样本组合图像检索通常直接由参考图像与修改文本改写查询，缺乏验证与自我纠错，初始误解会导致检索失败。本文提出CoRR，将任务重构为动态自纠错过程，利用多模态大模型结合已检索结果作为显式反馈迭代精炼查询表示。实验显示该免训练框架在零样本组合图像检索上取得更好效果，为多模态检索提供了反思式推理新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有零样本组合图像检索直接改写查询且无验证与自我纠错，初始误解无法恢复导致检索失败。
method: 提出CoRR免训练框架，把组合图像检索重塑为动态自纠错过程，用MLLM结合检索结果的证据反馈迭代精炼查询表示。
result: 实验表明借助检索反馈的迭代推理在零样本组合图像检索上优于缺乏自纠错能力的方法。
conclusion: 说明将检索结果作为显式反馈并迭代修正可显著提升组合图像检索的鲁棒性。
---

## Abstract
Zero-Shot Composed Image Retrieval (ZS-CIR) aims to retrieve a target image based on a reference image and a modification text, without requiring task-specific training. Most existing methods directly rewrite the query from the multimodal inputs without  verification or self-correction, making initial misinterpretations of the user's intent unrecoverable and leading to retrieval failure. To address this limitation, we propose CoRR, a novel training-free framework that reframes ZS-CIR as a dynamic and self-correcting process. In contrast to prior methods, CoRR incorporates evidence from retrieved results as explicit feedback and employs a Multimodal Large Language Model (MLLM) to iteratively refine query representations through a Chain-of-Thought reasoning process. In order to ensure stable query evolution, we employ Spherical Linear Interpolation (Slerp) to fuse historical and newly generated query. Furthermore, we introduce Retrieval-Driven Caption Optimization, which supplies the MLLM with high-fidelity contextual examples to enhance its reasoning and ensure that outputs align with the preferences of the embedding space. Extensive experiments on multiple benchmarks, including CIRCO, CIRR, and FashionIQ, demonstrate that CoRR significantly outperforms existing state-of-the-art methods, establishing the superior effectiveness of our proposed paradigm.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态大模型引导的零样本组合图像检索迭代推理。

### 2. 核心内容
零样本组合图像检索通常直接由参考图像与修改文本改写查询，缺乏验证与自我纠错，初始误解会导致检索失败。本文提出CoRR，将任务重构为动态自纠错过程，利用多模态大模型结合已检索结果作为显式反馈迭代精炼查询表示。实验显示该免训练框架在零样本组合图像检索上取得更好效果，为多模态检索提供了反思式推理新思路。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=7nFf845WBB](https://openreview.net/forum?id=7nFf845WBB)
