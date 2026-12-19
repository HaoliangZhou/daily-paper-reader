---
title: Lifelong Unlearning for Multimodal Large Language Models
title_zh: 面向多模态大语言模型的持续遗忘学习
authors: "He Li, Haoang Chi, Qizhou Wang, Yunxin Mao, Jie Tan, Tongliang Liu, Wenjing Yang, Bo Han"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=QtKfbr0dCv"
tags: ["query:umr"]
score: 4.0
evidence: 面向多模态大语言模型的持续遗忘基准
tldr: 随着数据所有者按时间顺序提出删除请求，多模态大语言模型需要面对持续遗忘问题，但现有基准尚未覆盖该场景。本文首次定义MLLM持续遗忘任务，并构建包含9类127个实体、覆盖序列化遗忘请求的MLUBench基准。评测显示现有遗忘方法在连续遗忘下模型效用与遗忘质量均严重下降。该工作为多模态大模型的数据治理与安全评测提供了基础工具。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 数据所有者按时间顺序提出删除请求，使多模态大模型面临持续遗忘这一新问题。
method: 构建覆盖9类127个实体与序列化遗忘请求的MLUBench基准，并系统评测现有遗忘方法。
result: 实验发现连续遗忘会显著削弱模型效用与遗忘质量，现有方法难以兼顾两者。
conclusion: 该基准揭示了持续遗忘场景下的关键挑战，为多模态大模型遗忘研究奠定评测基础。
---

## Abstract
Multimodal large language models (MLLMs) are trained on massive multimodal data, making data unlearning increasingly important as data owners may request the removal of specific content. In practice, these requests often arrive sequentially over time, creating the problem of *MLLM Lifelong Unlearning*. 
However, existing benchmarks have not considered the MLLM lifelong unlearning scenario.
To study this problem, we introduce MLUBench, a comprehensive benchmark for assessing the performance of unlearning methods under MLLM lifelong unlearning. MLUBench comprises 127 entities of 9 classes and covers sequential unlearning requests. 
We evaluate existing unlearning methods and find that sequential unlearning severely degrades model utility and forget quality.
To address this challenge, we propose an efficient method called LUMoE, which leverages switchable LoRA adapters through a gate module, eliminating the need for incremental training.
Experiments demonstrate that LUMoE significantly outperforms baselines in both model utility and forget quality without degradation. 
Source code and the MLUBench dataset are presented in this anonymous [URL](https://anonymous.4open.science/r/Lifelong_Unlearning_main-72EC/).

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大语言模型的持续遗忘基准。

### 2. 核心内容
随着数据所有者按时间顺序提出删除请求，多模态大语言模型需要面对持续遗忘问题，但现有基准尚未覆盖该场景。本文首次定义MLLM持续遗忘任务，并构建包含9类127个实体、覆盖序列化遗忘请求的MLUBench基准。评测显示现有遗忘方法在连续遗忘下模型效用与遗忘质量均严重下降。该工作为多模态大模型的数据治理与安全评测提供了基础工具。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=QtKfbr0dCv](https://openreview.net/forum?id=QtKfbr0dCv)
