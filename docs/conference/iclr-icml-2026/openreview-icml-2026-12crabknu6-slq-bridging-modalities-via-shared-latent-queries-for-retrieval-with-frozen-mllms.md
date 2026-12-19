---
title: "SLQ: Bridging Modalities via Shared Latent Queries for Retrieval with Frozen MLLMs"
title_zh: SLQ：通过共享潜在查询为冻结MLLM的检索桥接模态
authors: "Haoran Lou, Ziyan Liu, Chunxiao Fan, Yuexin Wu, Yue Ming, Hao Wu, Kai Zuo, Yibo Chen, Xu Tang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/f5336c9fde56516fb74b3c3522df776ff85aee15.pdf"
tags: ["query:umr"]
score: 10.0
evidence: 用冻结MLLM构建统一多模态检索嵌入空间
tldr: 将多模态大语言模型用于稠密检索时，全量微调或LoRA等侵入式更新会破坏预训练语义空间与推理知识。作者提出SLQ，一种参数高效框架，冻结主干并在文本与图像token上追加少量共享潜在查询，利用模型原生因果注意力把多模态上下文聚合到统一嵌入空间。实验表明其以极少可训练参数取得优于微调基线的检索效果并保留原有能力，为通用多模态检索提供了轻量适配范式。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 将MLLM适配为稠密检索器通常需全量微调或LoRA，可能破坏预训练语义空间与推理所需的结构化知识。
method: 提出SLQ参数高效框架，保持主干冻结，在文本与图像token后追加少量共享潜在查询，借原生因果注意力聚合多模态上下文形成统一嵌入。
result: 在多模态检索任务上以极少可训练参数取得优于微调基线的效果，同时保留MLLM的原有能力。
conclusion: 表明无需改动MLLM主干即可获得统一的多模态检索嵌入空间，为通用多模态检索提供轻量方案。
---

## Abstract
Multimodal Large Language Models (MLLMs) possess intrinsic reasoning and world-knowledge capabilities, yet adapting them for dense retrieval remains challenging. Existing approaches rely on invasive parameter updates, such as full fine-tuning and LoRA, which may disrupt the pre-trained semantic space and impair the structured knowledge essential for reasoning. To address this, we propose **SLQ**, a parameter-efficient tuning framework that adapts MLLMs for retrieval while keeping the backbone entirely frozen. SLQ introduces a small set of **Shared Latent Queries** that are appended to both text and image tokens, leveraging the model’s native causal attention to aggregate multimodal context into a unified embedding space. Furthermore, to better evaluate retrieval beyond superficial pattern matching, we construct **KARR-Bench**, a benchmark designed for knowledge-aware reasoning retrieval. Extensive experiments show that SLQ outperforms full fine-tuning and LoRA on COCO and Flickr30K, while achieving competitive performance on MMEB and yielding substantial gains on KARR-Bench, validating that preserving the pre-trained representations via non-invasive adaptation is an effective strategy for MLLM-based retrieval. The code is available under: https://github.com/CnFaker/SLQ.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用冻结MLLM构建统一多模态检索嵌入空间。

### 2. 核心内容
将多模态大语言模型用于稠密检索时，全量微调或LoRA等侵入式更新会破坏预训练语义空间与推理知识。作者提出SLQ，一种参数高效框架，冻结主干并在文本与图像token上追加少量共享潜在查询，利用模型原生因果注意力把多模态上下文聚合到统一嵌入空间。实验表明其以极少可训练参数取得优于微调基线的检索效果并保留原有能力，为通用多模态检索提供了轻量适配范式。

### 3. 对应检索需求
universal multimodal retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=12CrabKNu6](https://openreview.net/forum?id=12CrabKNu6)
