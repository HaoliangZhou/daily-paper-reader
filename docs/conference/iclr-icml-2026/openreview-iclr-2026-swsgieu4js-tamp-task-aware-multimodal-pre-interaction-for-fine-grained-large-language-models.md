---
title: "TAMP: Task-aware Multimodal Pre-Interaction for fine-grained Large Language Models"
title_zh: TAMP：面向细粒度大语言模型的任务感知多模态预交互
authors: "Hengqi Liu, Wanting Zhou, Longteng Kong, Fangxiang Feng, Lei Ren, Chen Wei, Xiaojie Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=swSGiEu4Js"
tags: ["query:umr"]
score: 5.0
evidence: 面向细粒度多模态大模型的任务感知多模态预交互
tldr: 当前多模态大语言模型多依赖图像级视觉-语言对齐，在细粒度视觉感知任务上表现受限，而序列化坐标或专用专家模块又带来语义损失与推理延迟。本文提出TAMP，从指令中自动识别任务相关信息并以无检测器的统一范式提取区域特征，配合双分支任务感知区域连接器。实验显示其在细粒度视觉任务上取得提升且不增加推理负担。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有多模态大模型依赖图像级对齐，细粒度视觉感知能力受限，而坐标文本化或专家模块各有缺陷。
method: 提出TAMP，从指令自动识别任务相关信息，以无检测器的统一范式提取对应区域特征，并设计双分支任务感知区域连接器。
result: 实验表明TAMP在细粒度视觉感知任务上提升了性能，同时避免额外推理延迟与任务偏差。
conclusion: 为多模态大模型提供了高效统一的细粒度区域级交互方案。
---

## Abstract
Current Multimodal Large Language Models (MLLMs) primarily rely on image-level visual-linguistic alignment, limiting their capability in fine-grained visual perception tasks. Existing solutions either serialize coordinates as text inputs, which lose spatial semantics, or introduce specialized expert modules that increase inference latency and exhibit task bias. To address these limitations, we propose TAMP, a Task-aware Multimodal Pre-Interaction for Fine-Grained Multi-modal LLMs, that automatically recognizes key task-relevant information from instructions and extracts corresponding region features through an  unified and detector-free paradigm. A task-aware region connector with a dual-branch is designed that dynamically handles both referring and grounding tasks. By introducing a instruction template with region placeholders, we seamlessly integrate fine-grained region features into the LLM's reasoning process. Extensive experiments demonstrate that our approach achieves state-of-the-art performance on both referring and grounding benchmarks while maintaining strong general VQA capabilities.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向细粒度多模态大模型的任务感知多模态预交互。

### 2. 核心内容
当前多模态大语言模型多依赖图像级视觉-语言对齐，在细粒度视觉感知任务上表现受限，而序列化坐标或专用专家模块又带来语义损失与推理延迟。本文提出TAMP，从指令中自动识别任务相关信息并以无检测器的统一范式提取区域特征，配合双分支任务感知区域连接器。实验显示其在细粒度视觉任务上取得提升且不增加推理负担。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=swSGiEu4Js](https://openreview.net/forum?id=swSGiEu4Js)
