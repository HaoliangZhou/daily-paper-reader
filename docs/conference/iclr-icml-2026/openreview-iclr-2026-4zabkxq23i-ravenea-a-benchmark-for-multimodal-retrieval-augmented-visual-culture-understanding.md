---
title: "RAVENEA: A Benchmark for Multimodal Retrieval-Augmented Visual Culture Understanding"
title_zh: RAVENEA：面向多模态检索增强视觉文化理解的基准
authors: "Jiaang Li, Yifei Yuan, Wenyan Li, Mohammad Aliannejadi, Daniel Hershcovich, Anders Søgaard, Ivan Vulić, Wenxuan Zhang, Paul Pu Liang, Yang Deng, Serge Belongie"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4zAbkxQ23i"
tags: ["query:umr"]
score: 8.0
evidence: 面向多模态检索增强视觉理解的评测基准
tldr: 视觉语言模型在理解文化细微差异时常常失效，而检索增强生成在文本场景已被证明有效，其多模态应用仍缺乏系统评估。本文提出RAVENEA基准，围绕文化导向视觉问答与文化信息图像描述两项任务，构建需要检索支撑的视觉文化理解评测。实验显示现有视觉语言模型在文化细节上明显不足，该基准为多模态检索增强的文化理解研究提供了统一评测平台。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉语言模型文化理解不足，多模态场景下检索增强的作用尚未被系统评估。
method: 构建RAVENEA基准，涵盖文化视觉问答与文化信息图像描述两项检索增强任务。
result: 评测显示现有视觉语言模型在视觉文化细节理解上仍有明显欠缺。
conclusion: 为多模态检索增强的视觉文化理解提供了标准化评测与研究方向。
---

## Abstract
As vision-language models (VLMs) become increasingly integrated into daily life, the need for accurate visual culture understanding is becoming critical. Yet, these models frequently fall short in interpreting cultural nuances effectively. Prior work has demonstrated the effectiveness of retrieval-augmented generation (RAG) in enhancing cultural understanding in text-only settings, while its application
in multimodal scenarios remains underexplored. To bridge this gap, we introduce RAVENEA (Retrieval-Augmented Visual culturE uNdErstAnding), a new benchmark designed to advance visual culture understanding through retrieval, focusing on two tasks: culture-focused visual question answering (cVQA) and culture-informed image captioning (cIC). RAVENEA extends existing datasets by integrating over 11,396 unique Wikipedia documents curated and ranked by human annotators. Through the extensive evaluation on seven multimodal retrievers and fifteen VLMs, RAVENEA reveals some undiscovered findings: (i) In general, cultural grounding annotations can enhance multimodal retrieval and corresponding downstream tasks. (ii) VLMs, when augmented with culture-aware retrieval, generally outperform their non-augmented counterparts (by averaging +6% on cVQA and +11% on cIC). (iii) Performance of culture-aware retrieval augmented varies widely across countries. These findings highlight the limitations of current multimodal retrievers and VLMs, underscoring the need to enhance visual culture understanding within RAG systems. We believe RAVENEA offers a valuable resource for advancing research on retrieval-augmented visual culture understanding.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态检索增强视觉理解的评测基准。

### 2. 核心内容
视觉语言模型在理解文化细微差异时常常失效，而检索增强生成在文本场景已被证明有效，其多模态应用仍缺乏系统评估。本文提出RAVENEA基准，围绕文化导向视觉问答与文化信息图像描述两项任务，构建需要检索支撑的视觉文化理解评测。实验显示现有视觉语言模型在文化细节上明显不足，该基准为多模态检索增强的文化理解研究提供了统一评测平台。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=4zAbkxQ23i](https://openreview.net/forum?id=4zAbkxQ23i)
