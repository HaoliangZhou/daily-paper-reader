---
title: "MR$^2$-Bench: Going Beyond Matching to Reasoning in Multimodal Retrieval"
title_zh: MR²-Bench：多模态检索从匹配走向推理
authors: "Junjie Zhou, Ze Liu, Lei Xiong, Jin-Ge Yao, Yueze Wang, Shitao Xiao, Fenfen Lin, Miguel Hu Chen, Zhicheng Dou, Siqi Bao, Defu Lian, yongping xiong, Zheng Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=megC9sd2t0"
tags: ["query:umr"]
score: 9.0
evidence: 面向多模态检索的推理密集型基准
tldr: 多模态检索已成为现代AI应用的重要组件，但现有基准多考察物体与文本的表面语义匹配，难以评估捕捉复杂图文关系所需的深层推理能力。本文提出推理密集型基准MR²-Bench，所有任务均要求逻辑、空间与因果推断，并覆盖多样多模态数据。评测显示现有模型在推理型多模态检索上表现明显不足，该基准推动检索评估从匹配走向推理。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有多模态检索基准只考察表面语义匹配，无法评估深层推理能力。
method: 构建MR²-Bench推理密集型基准，覆盖逻辑、空间与因果推断的多模态检索任务。
result: 评测显示现有模型在推理驱动型多模态检索任务上表现显著不足。
conclusion: 推动多模态检索评测从浅层匹配转向推理能力，指明未来研究方向。
---

## Abstract
Multimodal retrieval is becoming a crucial component of modern AI applications, yet its evaluation lags behind the demands of more realistic and challenging scenarios. Existing benchmarks primarily probe surface-level semantic correspondence (e.g., object–text matching) while failing to assess the deeper reasoning required to capture complex relationships between visual and textual information. To address this gap, we introduce MR$^{2}$-Bench, a reasoning-intensive benchmark for multimodal retrieval. MR$^2$-Bench presents the following critical values: 1) all tasks are reasoning-driven, going beyond shallow matching to effectively assess models’ capacity for logical, spatial, and causal inference; 2) it features diverse multimodal data, such as natural images, diagrams, and visual puzzles, enabling comprehensive evaluation across content types; 3) it supports complex queries and documents containing multiple images and covers diverse retrieval scenarios, more accurately reflecting real-world applications. Our benchmark contains 1,309 curated queries, derived either from manual collection and annotation or from selective consolidation of public datasets. Despite achieving strong results on existing benchmarks, current state-of-the-art models still struggle on MR$^{2}$-Bench: for example, the leading Seed1.6-Embedding model attains a Recall@1 of 77.78 on MMEB, but only 9.91 on MR$^{2}$-Bench. This substantial performance gap highlights both the increased challenge posed by our benchmark and the pressing need for further advances in reasoning-intensive multimodal retrieval.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态检索的推理密集型基准。

### 2. 核心内容
多模态检索已成为现代AI应用的重要组件，但现有基准多考察物体与文本的表面语义匹配，难以评估捕捉复杂图文关系所需的深层推理能力。本文提出推理密集型基准MR²-Bench，所有任务均要求逻辑、空间与因果推断，并覆盖多样多模态数据。评测显示现有模型在推理型多模态检索上表现明显不足，该基准推动检索评估从匹配走向推理。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=megC9sd2t0](https://openreview.net/forum?id=megC9sd2t0)
