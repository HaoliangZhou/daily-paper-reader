---
title: "Fix Before Search: Benchmarking Agentic Visual Query Pre-processing in Multimodal Retrieval-augmented Generation"
title_zh: 先修复再搜索：多模态检索增强生成中智能体式视觉查询预处理的基准评测
authors: "Shenglai Zeng, Jiankun Zhang, Kai Guo, Xinnan Dai, Hui Liu, Jiliang Tang, Yi Chang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/c6bac8cc67852d8f65746cd9c7a77c1956492b8f.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 多模态检索增强生成中的视觉查询预处理基准
tldr: 现有多模态检索增强生成流程默认视觉查询干净且不可变，但真实图像常含畸变、退化与语义歧义，会引发严重检索失败。作者提出V-QPP-Bench，首个面向视觉查询预处理的综合基准，将预处理建模为MLLM自主决策的智能体任务，并系统评测多种修复策略。结果显示现有模型自主判断与修复能力仍有限，而恰当预处理可明显提升检索效果，凸显该环节在多模态检索中的关键性。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有MRAG流程把视觉查询视为静态且无噪，而真实图像查询常含几何畸变、质量退化与语义歧义，导致检索失败。
method: 提出V-QPP-Bench基准，将视觉查询预处理形式化为MLLM自主决策的智能体任务，覆盖多种失真与处理策略。
result: 系统评测显示现有MLLM在自主修复视觉查询上仍有明显不足，预处理能显著改善下游多模态检索表现。
conclusion: 揭示了视觉查询预处理是多模态检索增强生成中被忽视的关键环节，并提供可复用的评测基准。
---

## Abstract
Multimodal Retrieval-Augmented Generation (MRAG) has emerged as a key paradigm for grounding MLLMs with external knowledge. While query pre-processing (e.g., rewriting) is standard in text-based RAG, existing MRAG pipelines predominantly treat visual inputs as static and immutable, implicitly assuming they are noise-free. However, real-world visual queries are often ``imperfect''---suffering from geometric distortions, quality degradation, or semantic ambiguity---leading to catastrophic retrieval failures. To address this gap, we propose V-QPP-Bench, the first comprehensive benchmark dedicated to Visual Query Pre-processing (V-QPP). We formulate V-QPP as an agentic decision-making task where MLLMs must autonomously diagnose imperfections and deploy perceptual tools to refine queries. Our extensive evaluation across 46,700 imperfect queries and diverse MRAG paradigms reveals three critical insights: (1) Vulnerability---visual imperfections severely degrade both retrieval recall and end-to-end MRAG performance; (2) Restoration Potential \& Bottleneck---while oracle preprocessing recovers near-perfect performance, off-the-shelf MLLMs struggle with tool selection and parameter prediction without specialized training; and (3) Training Enhancement---supervised fine-tuning enables compact models to achieve comparable or superior performance to larger proprietary models, demonstrating the benchmark's value for developing robust MRAG systems The code is available at https://github.com/phycholosogy/VQQP_Bench

---

## 论文详细总结（自动生成）

### 1. 检索相关性
多模态检索增强生成中的视觉查询预处理基准。

### 2. 核心内容
现有多模态检索增强生成流程默认视觉查询干净且不可变，但真实图像常含畸变、退化与语义歧义，会引发严重检索失败。作者提出V-QPP-Bench，首个面向视觉查询预处理的综合基准，将预处理建模为MLLM自主决策的智能体任务，并系统评测多种修复策略。结果显示现有模型自主判断与修复能力仍有限，而恰当预处理可明显提升检索效果，凸显该环节在多模态检索中的关键性。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=c6KQjNRo1m](https://openreview.net/forum?id=c6KQjNRo1m)
