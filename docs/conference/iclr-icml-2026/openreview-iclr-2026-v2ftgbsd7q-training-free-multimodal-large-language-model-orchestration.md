---
title: Training-Free Multimodal Large Language Model Orchestration
title_zh: 免训练的多模态大语言模型编排
authors: "Tianyu Xie, Yuhang Wu, Yongdong Luo, Jiayi Ji, Xiawu Zheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=V2fTGbSD7Q"
tags: ["query:umr"]
score: 6.0
evidence: 多模态大语言模型的免训练编排
tldr: 不同多模态大模型难以直接整合成统一的多模态输入输出系统，以往方案依赖额外训练解决模态对齐与集成难题。作者提出免训练的MLLM编排方法，借助大模型自身推理能力以显式工作流协调多个专用模型，实现自然的多模态交互。该方式保持模块化与可解释性并显著提升计算效率，为构建可组合的多模态AI系统提供了通用范式。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 不同MLLM难以直接整合为统一的多模态输入输出系统，以往方法需额外训练来处理模态对齐与集成问题。
method: 提出MLLM编排范式，利用大模型自身推理能力通过显式工作流协调各类专用模型，无需额外训练。
result: 在保持模块化与可解释性的同时实现自然的多模态交互，并显著提升计算效率。
conclusion: 为构建可组合、免训练的多模态AI系统提供了通用方案。
---

## Abstract
Different Multimodal Large Language Models (MLLMs) cannot be integrated into a unified multimodal input-output system directly. In previous work, training has been considered as an inevitable component due to challenges in modal alignment, Text-to-Speech efficiency and other integration issues. In this paper, we introduce Multimodal Large Language Model Orchestration (MLLM Orchestration), an effective approach for creating interactive multimodal AI systems without additional training. MLLM Orchestration leverages the inherent reasoning capabilities of large language models to coordinate specialized models through explicit workflows, enabling natural multimodal interactions while maintaining modularity, improving interpretability, and significantly enhancing computational efficiency. Our orchestration framework is built upon three key innovations: (1) a central controller LLM that analyzes user inputs and dynamically routes tasks to appropriate specialized models through carefully designed agents; (2) a parallel Text-to-Speech architecture that enables true full-duplex interaction with seamless interruption handling and natural conversational flow; and (3) a cross-modal memory integration system that maintains coherent context across modalities through intelligent information synthesis and retrieval, selectively avoiding unnecessary modality calls in certain scenarios to improve response speed. Extensive evaluations demonstrate that MLLM Orchestration achieves comprehensive multimodal capabilities without additional training, performance improvements of up to 7.8% over traditional jointly-trained approaches on standard benchmarks, reduced latency by 10.3%, and significantly enhanced interpretability through explicit orchestration processes. Our work establishes orchestration as a practical alternative to joint training for multimodal systems, offering greater efficiency, adaptability, and transparency for next-generation AI interactions.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态大语言模型的免训练编排。

### 2. 核心内容
不同多模态大模型难以直接整合成统一的多模态输入输出系统，以往方案依赖额外训练解决模态对齐与集成难题。作者提出免训练的MLLM编排方法，借助大模型自身推理能力以显式工作流协调多个专用模型，实现自然的多模态交互。该方式保持模块化与可解释性并显著提升计算效率，为构建可组合的多模态AI系统提供了通用范式。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=V2fTGbSD7Q](https://openreview.net/forum?id=V2fTGbSD7Q)
