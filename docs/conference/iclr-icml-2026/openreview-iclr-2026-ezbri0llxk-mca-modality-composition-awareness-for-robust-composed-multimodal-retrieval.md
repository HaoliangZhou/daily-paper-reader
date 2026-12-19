---
title: "MCA: Modality Composition Awareness for Robust Composed Multimodal Retrieval"
title_zh: MCA：面向鲁棒组合多模态检索的模态组合感知
authors: "Qiyu Wu, Shuyang Cui, Satoshi Hayakawa, Wei-Yao Wang, Hiromi Wakaki, Yuki Mitsufuji"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=EzBRI0Llxk"
tags: ["query:umr"]
score: 9.0
evidence: 基于MLLM统一编码器的鲁棒组合多模态检索
tldr: 多模态检索支持跨文本与图像的搜索，但基于MLLM的统一编码器在常规对比学习下易学到模态捷径，导致分布偏移下鲁棒性不足。本文提出模态组合感知框架MCA，通过偏好损失迫使多模态嵌入优于单模态捷径，并结合模态组合建模。实验表明该方法显著提升组合多模态检索在分布偏移场景下的鲁棒性与泛化能力，为统一编码器式检索提供改进方向。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 统一编码器式多模态检索在对比学习下易学模态捷径，分布偏移时鲁棒性差。
method: 提出模态组合感知框架MCA，用偏好损失约束多模态嵌入超越单模态捷径。
result: 实验表明该方法在分布偏移下显著提升组合多模态检索的鲁棒性。
conclusion: 为基于MLLM统一编码器的鲁棒多模态检索提供了有效训练范式。
---

## Abstract
Multimodal retrieval, which seeks to retrieve relevant content across modalities such as text or image, supports applications from AI search to contents production. Despite the success of separate-encoder approaches like CLIP align modality-specific embeddings with contrastive learning, recent multimodal large language models (MLLMs) enable a unified encoder that directly processes composed inputs. While flexible and advanced, we identify that unified encoders trained with conventional contrastive learning are prone to learn modality shortcut, leading to poor robustness under distribution shifts. We propose a modality composition awareness framework to mitigate this issue. Concretely, a preference loss enforces multimodal embeddings to outperform their unimodal counterparts, while a composition regularization objective aligns multimodal embeddings with prototypes composed from its unimodal parts. These objectives explicitly model structural relationships between the composed representation and its unimodal counterparts. Experiments on various benchmarks show gains in out-of-distribution retrieval, highlighting modality composition awareness as a effective principle for robust composed multimodal retrieval when utilizing MLLMs as the unified encoder.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于MLLM统一编码器的鲁棒组合多模态检索。

### 2. 核心内容
多模态检索支持跨文本与图像的搜索，但基于MLLM的统一编码器在常规对比学习下易学到模态捷径，导致分布偏移下鲁棒性不足。本文提出模态组合感知框架MCA，通过偏好损失迫使多模态嵌入优于单模态捷径，并结合模态组合建模。实验表明该方法显著提升组合多模态检索在分布偏移场景下的鲁棒性与泛化能力，为统一编码器式检索提供改进方向。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=EzBRI0Llxk](https://openreview.net/forum?id=EzBRI0Llxk)
