---
title: Textual Steering Vectors Can Improve Visual Understanding in Multimodal Large Language Models
title_zh: 文本引导向量可提升多模态大语言模型的视觉理解能力
authors: "Haosheng Gan, Deqing Fu, Julian Asilis, Ollie Liu, Vatsal Sharan, Robin Jia, Willie Neiswanger"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=3e4vWE1kh8"
tags: ["query:umr"]
score: 4.0
evidence: 文本导出的引导向量提升多模态大模型视觉理解
tldr: 引导方法在纯文本大模型中已较成熟，但多模态大语言模型因新近出现与架构多样而缺乏类似工具。本文证明仅从文本LLM主干提取的引导向量可有效迁移到其多模态对应模型，并用稀疏自编码器、均值偏移和线性探测在多种架构与视觉推理任务上验证。结果显示文本引导稳定提升多模态性能，为复用可解释性工具提供了新途径。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态大模型缺乏类似纯文本模型的引导与可解释工具，架构多样性使其难以直接迁移。
method: 从纯文本LLM主干提取引导向量并迁移到多模态模型，用稀疏自编码器、均值偏移与线性探测系统验证。
result: 实验显示文本导出的引导向量在多种MLLM架构与视觉推理任务上稳定提升多模态性能。
conclusion: 揭示了跨模态引导迁移现象，使现有可解释性工具可复用于多模态模型。
---

## Abstract
Steering methods have emerged as effective tools for guiding large language models’ behavior, yet multimodal large language models (MLLMs) lack comparable techniques due to recency and architectural diversity. Inspired by this gap, we demonstrate that steering vectors derived solely from text-only LLM backbones can effectively guide their multimodal counterparts, revealing a novel cross-modal transfer that enables reuse of existing interpretability tools. Using community-standard methods—Sparse Autoencoders (SAE), Mean Shift, and Linear Probing—we systematically validate this transfer effect across diverse MLLM architectures and visual reasoning tasks. Text-derived steering consistently enhances multimodal performance, with mean shift achieving up to +7.3% improvement in spatial relationship accuracy and +3.3% in counting accuracy on CV-Bench, and exhibits strong generalization to out-of-distribution datasets. These results highlight textual steering vectors as a powerful, efficient mechanism for enhancing grounding in MLLMs with minimal additional data collection and computational overhead.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
文本导出的引导向量提升多模态大模型视觉理解。

### 2. 核心内容
引导方法在纯文本大模型中已较成熟，但多模态大语言模型因新近出现与架构多样而缺乏类似工具。本文证明仅从文本LLM主干提取的引导向量可有效迁移到其多模态对应模型，并用稀疏自编码器、均值偏移和线性探测在多种架构与视觉推理任务上验证。结果显示文本引导稳定提升多模态性能，为复用可解释性工具提供了新途径。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=3e4vWE1kh8](https://openreview.net/forum?id=3e4vWE1kh8)
