---
title: "DTP: Delta-Guided Two Stage Pruning for Mamba-based Multimodal Large Language Models"
title_zh: DTP：面向Mamba多模态大模型的Delta引导两阶段剪枝
authors: "Seong Yeol Park, Min Jung Kwon, XIANGHUA PIAO, Yeong Hyeon Gu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=uqT7TAhwrm"
tags: ["query:umr"]
score: 4.0
evidence: 针对Mamba多模态大模型的视觉token剪枝
tldr: 基于Mamba架构的多模态大模型虽具效率优势，但冗余视觉token显著推高推理开销，且预填充阶段耗时最多。本文提出Delta引导的两阶段剪枝方法DTP，依据Mamba内部参数导出token重要性，在浅层选择性剪枝、深层完全剪枝。实验表明该方法能有效减少冗余并保持性能，为Mamba类多模态模型的高效推理提供了新思路。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: Mamba架构MLLM中冗余视觉token推高推理开销，预填充阶段占主要耗时。
method: 提出DTP，从Mamba内部参数导出token重要性，浅层选择性剪枝、深层完全剪枝。
result: 实验表明该两阶段剪枝能在减少冗余token的同时维持模型性能。
conclusion: 为Mamba类多模态大模型的高效推理提供了新的剪枝范式。
---

## Abstract
Multimodal large language models built on the Mamba architecture offer efficiency advantages, yet remain hampered by redundant visual tokens that inflate inference cost, with the prefill stage accounting for the majority of total inference time. We introduce Delta-guided Two stage Pruning (DTP), a method that progressively reduces token redundancy through selective pruning at early layer and complete pruning at late layer. Unlike Transformer-oriented pruning methods, our approach derives token importance directly from Mamba’s internal parameters. The statistical distribution of these importance scores, combined with implicit attention patterns, then provides the basis for determining both the pruning layers and the tokens to be removed. Extensive evaluation across diverse benchmarks shows that DTP cuts computation by nearly 50\%, maintains higher task performance than existing pruning methods, and further achieves over a 35\% reduction in prefill latency. Beyond efficiency, our analysis reveals previously underexplored behaviors of visual tokens within Mamba layers, suggesting a principled perspective for designing future pruning techniques in Mamba-based Multimodal Large Language Models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
针对Mamba多模态大模型的视觉token剪枝。

### 2. 核心内容
基于Mamba架构的多模态大模型虽具效率优势，但冗余视觉token显著推高推理开销，且预填充阶段耗时最多。本文提出Delta引导的两阶段剪枝方法DTP，依据Mamba内部参数导出token重要性，在浅层选择性剪枝、深层完全剪枝。实验表明该方法能有效减少冗余并保持性能，为Mamba类多模态模型的高效推理提供了新思路。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=uqT7TAhwrm](https://openreview.net/forum?id=uqT7TAhwrm)
