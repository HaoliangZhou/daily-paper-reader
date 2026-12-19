---
title: "WebRAGent: Retrieval-Augmented Generation for Multimodal Web Agent Planning"
title_zh: WebRAGent：面向多模态网页智能体规划的检索增强生成
authors: "Xuan Zhang, Shengbo Cai, Ziyan Jiang, Rui Meng, Zora Zhiruo Wang, Lu Guangcheng, Zhiyong Wu, Yanyi Shang, Dehan Kong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=L1VPZFbAcu"
tags: ["query:umr"]
score: 7.0
evidence: 面向多模态智能体规划的多模态轨迹检索增强生成
tldr: 多模态轨迹记录了人类操作与状态，是构建自主GUI智能体的关键，但长步历史中的视觉信息难以在有限上下文窗口内表征，导致轨迹建模碎片化。本文提出WebRAGent，引入多模态轨迹检索增强生成来支持网页智能体规划，从历史轨迹中检索相关信息。实验表明该方法能有效提升长程多模态轨迹的学习与规划表现，为多模态智能体的经验复用提供了检索式路径。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态轨迹中视觉信息难以在有限上下文窗口内表征，长步历史学习仍缺乏有效方法。
method: 提出WebRAGent，用多模态轨迹检索增强生成来支撑网页智能体的规划决策。
result: 实验表明检索轨迹信息可提升长程多模态轨迹的学习与规划表现。
conclusion: 为多模态智能体的经验复用提供了检索增强的解决路径。
---

## Abstract
Trajectory data, capturing multimodal human actions and states, are pivotal for building autonomous GUI agents and transferring skills across tasks, encoding knowledge by compressing past experience into structured Markov sequences. Yet current methods for trajectory modeling remain fragmented, often relying on task-specific heuristics or textual signals. Progress on multimodal trajectories has been limited by the difficulty of representing visual information within long-step histories that exceed model context windows. Hence, how to effectively learn from multimodal trajectories remains a major and insufficiently addressed challenge amid ever-growing datasets. In this work, we introduce Multimodal Trajectory Retrieval, bridging the gap between universal retrieval and agent-centric trajectory modeling. We construct the Unified Agent Trajectory Dataset (UATD) from annotated demonstrations and states across diverse real-world scenarios. Building on this, we present GAE-Bench, a benchmark containing a large number of trajectory-based retrieval pairs. Our proposed GAE-Retriever, a multimodal retriever based on vision–language models that uses token selection and GradCache to optimize the contrastive objective. Over multiple web-agent datasets, it surpasses strong baselines on retrieval recall. To demonstrate potential downstream applications, we develop WebRAGent, a retrieval-augmented web agent that integrates GAE-Retriever and supports both DOM- and vision-based observations. WebRAGent proves effective on both textual and visual retrieved knowledge, achieving performance gains of over 15\% vs. non-retrieval on the Online-Mind2Web benchmark.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态智能体规划的多模态轨迹检索增强生成。

### 2. 核心内容
多模态轨迹记录了人类操作与状态，是构建自主GUI智能体的关键，但长步历史中的视觉信息难以在有限上下文窗口内表征，导致轨迹建模碎片化。本文提出WebRAGent，引入多模态轨迹检索增强生成来支持网页智能体规划，从历史轨迹中检索相关信息。实验表明该方法能有效提升长程多模态轨迹的学习与规划表现，为多模态智能体的经验复用提供了检索式路径。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=L1VPZFbAcu](https://openreview.net/forum?id=L1VPZFbAcu)
