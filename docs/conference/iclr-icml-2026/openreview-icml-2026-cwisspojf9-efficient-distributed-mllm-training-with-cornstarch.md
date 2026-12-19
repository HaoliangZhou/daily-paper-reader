---
title: Efficient Distributed MLLM Training with Cornstarch
title_zh: 基于Cornstarch的高效分布式多模态大模型训练
authors: "Insu Jang, Runyu Lu, Nikhil Bansal, Ang Chen, Mosharaf Chowdhury"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/7caf7684b9714a4c54b45134faaa1768e7bc45ce.pdf"
tags: ["query:umr"]
score: 4.0
evidence: 面向多模态大模型的分布式训练框架
tldr: 多模态大模型模型结构与数据类型高度异构，直接沿用大语言模型训练框架难以在分布式场景下高效训练。本文提出Cornstarch分布式训练框架，针对MLLM特点设计冻结感知流水线并行与负载均衡的上下文并行。评测显示其训练吞吐显著优于现有框架，为大规模多模态模型训练提供了系统级效率支撑。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: MLLM模型结构与数据类型高度异构，现有LLM训练框架难以支撑高效分布式训练。
method: 提出Cornstarch框架，包含冻结感知流水线并行与负载均衡的上下文并行。
result: 大量评测显示其训练吞吐优于现有分布式训练框架。
conclusion: 为多模态大模型的大规模高效训练提供了系统级基础设施。
---

## Abstract
Multimodal large language models (MLLMs) extend the capabilities of large language models (LLMs) by combining heterogeneous model architectures to handle diverse modalities like images and audio.
However, this inherent heterogeneity in MLLM model structure and data types makes makeshift extensions to existing LLM training frameworks unsuitable for efficient MLLM training, especially in distributed training.

In this paper, we present Cornstarch, an efficient distributed MLLM training framework that contemplates MLLM's unique characteristics in both model and data parallelization.
Cornstarch introduces frozen-aware pipeline parallelism and workload-balanced context parallelism to improve MLLM training throughput.
Our extensive evaluation shows that Cornstarch outperforms state-of-the-art solutions by $2.26\times$ on average in terms of MLLM training throughput.

Cornstarch is an open-source project and available on [Github](https://github.com/cornstarch-org/Cornstarch).

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大模型的分布式训练框架。

### 2. 核心内容
多模态大模型模型结构与数据类型高度异构，直接沿用大语言模型训练框架难以在分布式场景下高效训练。本文提出Cornstarch分布式训练框架，针对MLLM特点设计冻结感知流水线并行与负载均衡的上下文并行。评测显示其训练吞吐显著优于现有框架，为大规模多模态模型训练提供了系统级效率支撑。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=CWisSpoJF9](https://openreview.net/forum?id=CWisSpoJF9)
