---
title: "Scene Graph Thinking: Reinforcing Structured Visual Reasoning for Multimodal Large Language Models"
title_zh: 场景图思维：为多模态大语言模型强化结构化视觉推理
authors: "Zhiwei Yang, Yuanchen Wu, NAN ZHANG, Yucong Meng, Ke Yan, Shouhong Ding"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/fdbbf9c517f9a0f4be5c5d49dd5bed0a09751c8b.pdf"
tags: ["query:umr"]
score: 6.0
evidence: 面向多模态大语言模型的结构化视觉推理范式
tldr: 现有多模态大语言模型多聚焦孤立物体，忽视结构化关系，在视觉密集型任务上表现受限。本文提出场景图思维（SaGe）范式，设计自动化数据引擎将扁平图文语料转成以层级实体为节点、视觉关系为边的场景图，并据此强化模型的细粒度结构化推理。实验表明该范式能有效提升目标导航等视觉推理任务表现。工作为多模态大模型提供了可解释的结构化视觉推理表示路径。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有多模态大模型多关注孤立物体而忽视结构化关系，限制了视觉密集型任务的表现。
method: 提出场景图思维范式，用自动数据引擎把图文语料转为节点为层级实体、边为视觉关系的场景图。
result: 构建了基于场景图的大规模数据并验证其在目标导航等视觉推理任务上的有效性。
conclusion: 显式场景图表示能作为结构化视觉推理载体，增强多模态大模型的细粒度理解能力。
---

## Abstract
Multimodal Large Language Models (MLLMs) have demonstrated strong perception and reasoning capabilities. However, most existing models focus on isolated objects and neglect structured relationships for efficient target navigation, limiting their performance on visually intensive tasks. To address this challenge, we introduce Scene Graph Thinking (SaGe), a novel paradigm that enables fine-grained and structured visual reasoning through explicit scene-graph representations. Specifically, we first introduce an automated data engine that converts flat image–text corpora into structured scene graphs, where hierarchical entities constitute the nodes and diverse visual relations define the edges. Building upon this, we construct 120K high-quality training data by sampling reasoning traces from scene graphs. Then two-stage graph-aligned post-training paradigms are introduced, where supervised fine-tuning internalizes MLLMs with structured reasoning, and subsequent reinforcement fine-tuning proposes node-as-proxy graph rewards to consolidate efficient graph exploration. With curated data and graph-aligned training, our approach achieves significant improvements across eight multimodal benchmarks, demonstrating strong effectiveness on fine-grained perception and reasoning tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大语言模型的结构化视觉推理范式。

### 2. 核心内容
现有多模态大语言模型多聚焦孤立物体，忽视结构化关系，在视觉密集型任务上表现受限。本文提出场景图思维（SaGe）范式，设计自动化数据引擎将扁平图文语料转成以层级实体为节点、视觉关系为边的场景图，并据此强化模型的细粒度结构化推理。实验表明该范式能有效提升目标导航等视觉推理任务表现。工作为多模态大模型提供了可解释的结构化视觉推理表示路径。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=hRSLIreHlx](https://openreview.net/forum?id=hRSLIreHlx)
