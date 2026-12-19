---
title: "MLLM-CL: Continual Learning for Multimodal Large Language Models"
title_zh: MLLM-CL：多模态大模型的持续学习
authors: "Hongbo Zhao, Fei Zhu, Haiyang Guo, Meng Wang, Rundong Wang, Gaofeng Meng, Zhaoxiang Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=hxIMpEvyMG"
tags: ["query:umr"]
score: 6.0
evidence: 面向多模态大模型的持续学习基准与方法
tldr: 多模态大模型需持续整合新知识与新技能，但现有持续学习基准与方法存在局限。本文提出MLLM-CL基准，涵盖领域持续学习（IID评测）与能力持续学习（非IID新能力场景）。方法上通过参数隔离与基于MLLM的路由机制防止灾难性干扰。该工作为多模态大模型的持续适应提供了系统评测与有效方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态大模型需不断吸收新领域知识与新能力，而现有持续学习基准与方法难以刻画这类场景。
method: 提出MLLM-CL基准，区分领域与能力两类持续学习，并用参数隔离和基于MLLM的路由机制防止灾难性干扰。
result: 该基准同时提供IID领域演化与非IID新能力评测，配套方法在两类场景下均缓解了遗忘。
conclusion: 该工作为多模态大模型的持续适应提供了系统化评测标准与可复用方法。
---

## Abstract
Recent Multimodal Large Language Models (MLLMs) excel in vision-language understanding but face challenges in adapting to dynamic real-world scenarios that require continuous integration of new knowledge and skills. While continual learning (CL) offers a potential solution, existing benchmarks and methods suffer from critical limitations. In this paper, we introduce MLLM-CL, a novel benchmark encompassing domain and ability continual learning, where the former focuses on independently and identically distributed (IID) evaluation across evolving mainstream domains, whereas the latter evaluates on non-IID scenarios with new model abilities. Methodologically, we propose preventing catastrophic interference through parameter isolation and an MLLM-based routing mechanism. Extensive experiments demonstrate that our approach can integrate domain-specific knowledge and functional abilities with minimal forgetting, significantly outperforming existing methods. Our benchmark and code will be publicly available.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大模型的持续学习基准与方法。

### 2. 核心内容
多模态大模型需持续整合新知识与新技能，但现有持续学习基准与方法存在局限。本文提出MLLM-CL基准，涵盖领域持续学习（IID评测）与能力持续学习（非IID新能力场景）。方法上通过参数隔离与基于MLLM的路由机制防止灾难性干扰。该工作为多模态大模型的持续适应提供了系统评测与有效方案。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=hxIMpEvyMG](https://openreview.net/forum?id=hxIMpEvyMG)
