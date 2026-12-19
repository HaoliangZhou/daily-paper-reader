---
title: "Sparse Shortcuts: Facilitating Efficient Fusion in Multimodal Large Language Models"
title_zh: 稀疏捷径：促进多模态大语言模型中的高效融合
authors: "Jingrui Zhang, Yong Zhang, Feng Liang, Wei Wang, Runhao Zeng, Xiping Hu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=p9Hc1o6By5"
tags: ["query:umr"]
score: 6.0
evidence: 多模态大模型中的高效跨模态特征融合
tldr: 现有多模态大模型研究多集中于扩展规模与数据质量，较少关注跨模态知识融合，而仅依赖高层视觉特征对齐会丢失中低层语义信息。作者提出SparseCut，通过稀疏捷径将中低层视觉特征高效注入语言空间，以增强跨模态理解。实验显示该通用机制在提升跨模态能力的同时保持较高效率，为大模型中的视觉特征融合提供了可推广的设计思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有MLLM多聚焦于扩展模型或数据，忽视跨模态知识融合，仅用高层视觉特征对齐会丢失中低层语义。
method: 提出SparseCut通用机制，通过稀疏捷径把中低层视觉特征高效注入语言空间以增强跨模态融合。
result: 实验表明该方法在提升跨模态理解能力的同时保持较高效率。
conclusion: 为MLLM中视觉特征的选择性融合提供了简单可推广的设计思路。
---

## Abstract
With the remarkable success of large language models (LLMs) in natural language understanding and generation, multimodal large language models (MLLMs) have rapidly advanced in their ability to process data across multiple modalities.
While most existing efforts focus on scaling up language models or constructing higher-quality training data, limited attention has been paid to effectively integrating cross-modal knowledge into the language space.
In vision-language models, for instance, aligning modalities using only high-level visual features often discards the rich semantic information present in mid- and low-level features, limiting the model’s ability of cross-modality understanding.
To address this issue, we propose SparseCut, a general cross-modal fusion architecture for MLLMs, introducing sparse shortcut connections between the cross-modal encoder and the LLM. These shortcut connections enable the efficient and hierarchical integration of visual features at multiple levels, facilitating richer semantic fusion without increasing computational overhead.
We further introduce an efficient multi-grained feature fusion module, which performs the fusion of visual features before routing them through the shortcuts.
This preserves the original language context and does not increase the overall input length, thereby avoiding an increase in computational complexity for the LLM.
We systematically evaluate the performance of various shortcut patterns and demontrate that SparseCut can enhance the performance of MLLMs across various multimodal benchmarks with high training stability. It is also compatible with different base LLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态大模型中的高效跨模态特征融合。

### 2. 核心内容
现有多模态大模型研究多集中于扩展规模与数据质量，较少关注跨模态知识融合，而仅依赖高层视觉特征对齐会丢失中低层语义信息。作者提出SparseCut，通过稀疏捷径将中低层视觉特征高效注入语言空间，以增强跨模态理解。实验显示该通用机制在提升跨模态能力的同时保持较高效率，为大模型中的视觉特征融合提供了可推广的设计思路。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=p9Hc1o6By5](https://openreview.net/forum?id=p9Hc1o6By5)
