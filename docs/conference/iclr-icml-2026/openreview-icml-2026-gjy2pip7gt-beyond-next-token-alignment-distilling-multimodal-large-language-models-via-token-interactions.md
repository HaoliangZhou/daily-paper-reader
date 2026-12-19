---
title: "Beyond Next-Token Alignment: Distilling Multimodal Large Language Models via Token Interactions"
title_zh: 超越下一词对齐：通过词元交互蒸馏多模态大模型
authors: "Lin Chen, Xiaoke Zhao, Kun Ding, Weiwei Feng, Changtao Miao, Zili Wang, Wenxuan Guo, Ying Wang, Kaiyuan Zheng, Bo Zhang, Zhe Li, Shiming Xiang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/cd7da0f337a919fe1687f06deb94cdd69ffc3e5c.pdf"
tags: ["query:umr"]
score: 7.0
evidence: 基于词元交互的多模态大模型知识蒸馏
tldr: 多模态大模型规模庞大难以部署，现有知识蒸馏方法多依赖静态的下一词对齐，忽略了蕴含多模态理解与生成能力的动态词元交互。本文提出Align-TI蒸馏框架，从词元交互视角建模视觉-指令词元交互与响应内词元交互。实验表明该方法在压缩MLLM的同时更好地保留跨模态能力，为多模态模型压缩提供了新思路。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有MLLM知识蒸馏只做静态下一词对齐，忽略了携带多模态理解与生成能力的动态词元交互。
method: 提出Align-TI框架，显式建模视觉-指令词元交互与响应内词元交互，并据此设计蒸馏目标。
result: 在压缩多模态大模型后仍能较好保留跨模态理解与生成能力，优于静态对齐式蒸馏。
conclusion: 该工作表明词元交互是MLLM蒸馏中不可忽视的关键信号，为多模态模型压缩提供了新视角。
---

## Abstract
Multimodal Large Language Models (MLLMs) demonstrate impressive cross-modal capabilities, yet their substantial size poses significant deployment challenges. Knowledge distillation (KD) is a promising solution for compressing these models, but existing methods primarily rely on static next-token alignment, neglecting the dynamic token interactions, which embed essential capabilities for multimodal understanding and generation. To this end, we introduce **Align-TI**, a novel KD framework designed from the perspective of **T**oken **I**nteractions. Our approach is motivated by the insight that MLLMs rely on two primary interactions: vision-instruction token interactions to extract relevant visual information, and intra-response token interactions for coherent generation. Accordingly, Align-TI introduces two components: IVA enables the student model to imitate the teacher's instruction-relevant visual information extract capability by aligning on salient visual regions. TPA captures the teacher's dynamic generative logic by aligning the sequential token-to-token transition probabilities. Extensive experiments demonstrate Align-TI's superiority. Notably, our approach achieves 2.6% relative improvement over Vanilla KD, and our distilled Align-TI-2B even outperforms LLaVA-1.5-7B (a much larger MLLM) by 7.0%, establishing a new state-of-the-art distillation framework for training parameter-efficient MLLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于词元交互的多模态大模型知识蒸馏。

### 2. 核心内容
多模态大模型规模庞大难以部署，现有知识蒸馏方法多依赖静态的下一词对齐，忽略了蕴含多模态理解与生成能力的动态词元交互。本文提出Align-TI蒸馏框架，从词元交互视角建模视觉-指令词元交互与响应内词元交互。实验表明该方法在压缩MLLM的同时更好地保留跨模态能力，为多模态模型压缩提供了新思路。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=gJy2pIp7gt](https://openreview.net/forum?id=gJy2pIp7gt)
