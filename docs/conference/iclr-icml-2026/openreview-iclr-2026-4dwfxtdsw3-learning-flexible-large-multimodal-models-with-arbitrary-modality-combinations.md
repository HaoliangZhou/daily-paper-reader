---
title: Learning Flexible Large Multimodal Models with Arbitrary Modality Combinations
title_zh: 学习可处理任意模态组合的灵活大型多模态模型
authors: "Xinyu Zhao, Kangqi Ni, Jie Peng, Ang Li, Tianlong Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4DWFxTdsW3"
tags: ["query:umr"]
score: 6.0
evidence: 支持任意模态组合的大型多模态模型
tldr: 将多模态大模型扩展到更多模态时，既缺乏完整配对数据，又会因模态token激增而带来高昂计算与更新成本。作者通过为缺失模态生成表征使模型能处理不完整输入，并针对token数量线性增长设计高效的融合与参数更新机制。实验表明该方法在任意模态组合下仍保持灵活的多模态理解能力并降低开销，为可扩展的大型多模态模型提供了新路径。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 扩展MLLM到更多模态时面临完全配对数据稀缺以及模态token计算开销大、每新增模态都需大量更新模型的问题。
method: 通过为缺失模态生成表征使MLLM能处理模态缺失，并针对token数量线性增长设计高效的多模态融合与更新机制。
result: 实验表明模型可在任意模态组合输入下保持灵活的多模态理解能力，并降低计算与更新成本。
conclusion: 为构建可扩展、对缺失模态鲁棒的大型多模态模型提供了新路径。
---

## Abstract
Multimodal Large Language Models (MLLMs) show strong potential for cross-modal understanding by integrating powerful language models with multimodal encoders. However, extending MLLMs to handle a diverse range of modalities introduces two critical and intertwined challenges: (1) the reliance on fully paired multimodal data, often scarce or costly to acquire across all modalities, and (2) the computational inefficiency from processing numerous modality tokens and requiring substantial model updates for each new modality. To address these challenges, we enable MLLMs to handle missing modalities by generating representations for absent inputs. Furthermore, recognizing that an increasing number of modalities leads to linearly scaling token counts and that lengthy generated sequences can hinder performance, we employ a dual-stage compression mechanism. It first reduces the number of tokens per modality and then condenses information from multiple modalities into a single, compact token sequence. This culminates in Flex-M$^3$, a novel MLLM framework designed for flexible and efficient learning across arbitrary combinations of modalities. Experiments across diverse multimodal benchmarks and backbones demonstrate that Flex-M$^3$ robustly handles varied modality inputs and scales efficiently. Notably, Flex-M
 outperforms its counterpart trained on only full-modality data, with consistent improvements of {2.29%, 3.15%, 11.01%} on multimodal reasoning tasks {NExT-QA, MUSIC-AVQA, SQA3D}. Moreover, Flex-M$^3$ model demonstrates superior robustness during inference, even when a high proportion of modalities are missing from the input samples, showcasing its capacity for complex, data-scarce multimodal applications. Codes are provided in the supplement material.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
支持任意模态组合的大型多模态模型。

### 2. 核心内容
将多模态大模型扩展到更多模态时，既缺乏完整配对数据，又会因模态token激增而带来高昂计算与更新成本。作者通过为缺失模态生成表征使模型能处理不完整输入，并针对token数量线性增长设计高效的融合与参数更新机制。实验表明该方法在任意模态组合下仍保持灵活的多模态理解能力并降低开销，为可扩展的大型多模态模型提供了新路径。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=4DWFxTdsW3](https://openreview.net/forum?id=4DWFxTdsW3)
