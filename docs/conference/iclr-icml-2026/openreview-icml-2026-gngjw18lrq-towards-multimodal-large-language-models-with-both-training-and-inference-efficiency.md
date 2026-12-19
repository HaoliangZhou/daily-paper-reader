---
title: Towards Multimodal Large Language Models with Both Training and Inference Efficiency
title_zh: 迈向兼具训练与推理效率的多模态大语言模型
authors: "Qianhao Yuan, Yanjiang Liu, Guozhao Mo, Yaojie Lu, Hongyu Lin, Jia Zheng, Ben He, Xianpei Han, Le Sun"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/2ebc36073692ab8d3dfc63b9ce2c92ac9bcdb5a1.pdf"
tags: ["query:umr"]
score: 4.0
evidence: 兼顾训练与推理效率的多模态大模型架构
tldr: 多模态大模型的两类主流架构在训练与推理效率之间各有权衡，关键差异在于视觉token是否在语言模型主干内相互注意。本文提出NAEViT注意力机制去除视觉token间的交互，并结合SAISA自注意力输入空间对齐方案。预实验表明视觉token间的注意力高度冗余，去除后仍能保持性能并兼顾两端效率，为MLLM架构设计提供了新选项。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有MLLM两类架构在训练与推理效率间存在权衡，视觉token是否互相注意是关键分歧。
method: 提出NAEViT去除视觉token间注意力，并配合SAISA自注意力输入空间对齐。
result: 预实验显示视觉token注意力高度冗余，去除后仍能保持性能并提升效率。
conclusion: 为兼顾训练与推理效率的MLLM架构设计提供了新方向。
---

## Abstract
Multimodal Large Language Models (MLLMs) mainly fall into two architectures, each involving a trade-off between training and inference efficiency: embedding space alignment (e.g. LLaVA series) is inefficient during inference, while cross-attention space alignment (e.g. Flamingo) is inefficient in training. A primary difference between them lies in whether each visual token attends to other tokens within the LLM backbones. To investigate whether this form of attention is essential for MLLMs, we propose NAEViT (No AttEntion from Visual Tokens), an attention mechanism that eliminates such interactions. Our pilot experiment shows that attention from visual tokens
is highly redundant. Then, we introduce SAISA (Self-Attention Input Space Alignment), a novel architecture that enhances both training and inference efficiency. SAISA directly aligns visual features with the input spaces of NAEViT attention blocks, reducing computational overhead in both attention and FFNs. We conduct experiments on various baseline models, model sizes and training datasets. SAISA achieves superior performance compared to the baselines, while significantly reducing computational costs. Further ablation studies validate the effectiveness of SAISA across various LLMs and visual encoders.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
兼顾训练与推理效率的多模态大模型架构。

### 2. 核心内容
多模态大模型的两类主流架构在训练与推理效率之间各有权衡，关键差异在于视觉token是否在语言模型主干内相互注意。本文提出NAEViT注意力机制去除视觉token间的交互，并结合SAISA自注意力输入空间对齐方案。预实验表明视觉token间的注意力高度冗余，去除后仍能保持性能并兼顾两端效率，为MLLM架构设计提供了新选项。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=GNgjw18LRq](https://openreview.net/forum?id=GNgjw18LRq)
