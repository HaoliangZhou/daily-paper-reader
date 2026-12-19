---
title: Navigating Massive Visual Context in Retrieval-Augmented Generation via Multimodal Memory Graph
title_zh: 通过多模态记忆图在检索增强生成中驾驭海量视觉上下文
authors: "Qiuchen Wang, Shihang Wang, Yu Zeng, Qiang Zhang, Fanrui Zhang, Zhuoning Guo, Bosi Zhang, Wenxuan Huang, Lin Chen, Zehui Chen, Pengjun Xie, Ruixue Ding"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/15bcadd889fea39eb43c9100ff8bf6e8f045eccf.pdf"
tags: ["query:umr"]
score: 7.0
evidence: 面向文本、图像和视频的多模态检索增强推理
tldr: 传统检索增强生成依赖线性交互历史，难以处理迭代推理中包含大量视觉token的长上下文任务。本文提出VimRAG框架，将推理过程建模为动态有向无环图，把智能体状态与检索到的多模态证据组织成结构化记忆图。实验表明该框架能在文本、图像和视频混合场景下有效提升长上下文多模态检索与推理表现，为智能体系统处理海量视觉上下文提供了新范式。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 传统RAG的线性历史难以支撑迭代推理中token密集而信息稀疏的视觉长上下文。
method: 提出VimRAG，用动态有向无环图组织智能体状态与检索证据，构建多模态记忆图。
result: 在文本、图像与视频混合的检索增强推理任务上提升了长上下文处理能力。
conclusion: 结构化多模态记忆图为智能体处理海量视觉上下文的检索与推理提供了可扩展方案。
---

## Abstract
Effectively retrieving, reasoning, and understanding multimodal information remains a critical challenge for agentic systems. Traditional Retrieval-augmented Generation (RAG) methods rely on linear interaction histories, which struggle to handle long-context tasks, especially those involving information-sparse yet token-heavy visual data in iterative reasoning scenarios. To bridge this gap, we introduce VimRAG, a framework tailored for multimodal Retrieval-augmented Reasoning across text, images, and videos. Inspired by our systematic study, we model the reasoning process as a dynamic directed acyclic graph that structures the agent states and retrieved multimodal evidence. Building upon this structured memory, we introduce a Graph-Modulated Visual Memory Encoding mechanism, with which the significance of memory nodes is evaluated via their topological position, allowing the model to dynamically allocate high-resolution tokens to pivotal evidence while compressing or discarding trivial clues. To implement this paradigm, we propose a Graph-Guided Policy Optimization strategy. This strategy disentangles step-wise validity from trajectory-level rewards by pruning memory nodes associated with redundant actions, thereby facilitating fine-grained credit assignment. Extensive experiments demonstrate that VimRAG consistently achieves state-of-the-art performance on diverse multimodal RAG benchmarks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向文本、图像和视频的多模态检索增强推理。

### 2. 核心内容
传统检索增强生成依赖线性交互历史，难以处理迭代推理中包含大量视觉token的长上下文任务。本文提出VimRAG框架，将推理过程建模为动态有向无环图，把智能体状态与检索到的多模态证据组织成结构化记忆图。实验表明该框架能在文本、图像和视频混合场景下有效提升长上下文多模态检索与推理表现，为智能体系统处理海量视觉上下文提供了新范式。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=fylE5O8g5F](https://openreview.net/forum?id=fylE5O8g5F)
