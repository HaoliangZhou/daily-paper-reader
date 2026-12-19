---
title: "Knowledge-Sensitive Dynamic Module Editing: Precise Knowledge Revision for Multimodal Large Language Models"
title_zh: 知识敏感的动态模块编辑：多模态大语言模型的精确知识修订
authors: "Keyu Ren, Zilei Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=FZC6MgFdiV"
tags: ["query:umr"]
score: 4.0
evidence: 面向多模态大语言模型定制的知识编辑框架
tldr: 多模态大语言模型的知识分散在冗长的图文序列中，传统定位再编辑方法难以准确定位、泛化性差且易损伤无关知识。本文提出KDKE知识敏感动态模块编辑框架，引入模块综合贡献评分精确量化各模块影响，并据此执行针对性知识修订。实验表明该方法在编辑准确性与无关知识保护上优于现有MLLM编辑方案，为多模态大模型的高效知识更新提供了更精确可控的路径。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态大模型知识分布在长图文序列中，传统定位再编辑方法定位不准、泛化差且易损伤无关知识。
method: 提出KDKE框架，用模块综合贡献评分量化模块影响，实现知识敏感的动态模块编辑。
result: 实验显示该方法在知识编辑准确性与无关知识保护方面优于现有MLLM编辑方案。
conclusion: 为多模态大模型高效知识更新提供了更精确且损伤可控的编辑路径。
---

## Abstract
Multimodal Large Language Models (MLLMs) struggle with efficient knowledge updates because their internal representations distribute information across lengthy and heterogeneous visual-textual sequences. This distribution makes traditional "locate-then-edit" methods, despite being highly effective in text-only models, largely ineffective for MLLMs. The resulting challenges include inaccurate localization of knowledge, poor generalization of edits, and unintended damage to unrelated knowledge. To bridge this gap, we introduce KDKE, a novel Knowledge-sensitive Dynamic multimodal Knowledge Editing framework tailored for MLLMs. KDKE introduces an Integrated Module Contribution Score to precisely quantify the impact of different modules on specific knowledge outputs. This enables a dynamic module selection mechanism that identifies critical parameters for each edit instance adaptively. We further develop a constrained adaptive editing algorithm, which injects LoRA parameters into selected modules and optimizes them under multi-objective constraints to ensure reliable editing, robust generalization, and strict locality. Extensive experiments on multiple model architectures and benchmarks demonstrate that KDKE superior editing accuracy and consistently strong overall performance, providing an effective and reliable solution for knowledge editing in multimodal settings.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大语言模型定制的知识编辑框架。

### 2. 核心内容
多模态大语言模型的知识分散在冗长的图文序列中，传统定位再编辑方法难以准确定位、泛化性差且易损伤无关知识。本文提出KDKE知识敏感动态模块编辑框架，引入模块综合贡献评分精确量化各模块影响，并据此执行针对性知识修订。实验表明该方法在编辑准确性与无关知识保护上优于现有MLLM编辑方案，为多模态大模型的高效知识更新提供了更精确可控的路径。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=FZC6MgFdiV](https://openreview.net/forum?id=FZC6MgFdiV)
