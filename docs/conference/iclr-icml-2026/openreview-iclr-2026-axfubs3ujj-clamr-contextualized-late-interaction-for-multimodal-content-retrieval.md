---
title: "CLaMR: Contextualized Late-Interaction for Multimodal Content Retrieval"
title_zh: CLaMR：面向多模态内容检索的上下文晚期交互
authors: "David Wan, Han Wang, Elias Stengel-Eskin, Jaemin Cho, Mohit Bansal"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=AXFuBS3ujj"
tags: ["query:umr"]
score: 9.0
evidence: 联合索引视频帧、语音、屏幕文字与元数据的多模态晚期交互检索器
tldr: 现有视频检索系统通常把视觉、语音、屏幕文字与元数据当作彼此独立的检索源，容易产生噪声与次优结果。本文提出CLaMR，一种晚期交互多模态检索器，将四种模态联合编码并统一索引，使相关性可由单一模态或跨模态联合判定，从而按查询动态选择最合适的模态组合，在复杂视频内容检索中取得更优表现，为多模态检索提供了可复用的建模范式。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有视频检索系统将视觉、语音、屏幕文字与元数据视为彼此独立的检索源，导致结果嘈杂且难以联合判断相关性。
method: 提出CLaMR晚期交互多模态检索器，将视频帧、语音转录、屏幕文字与元数据统一编码并联合索引。
result: 在需单一或跨模态联合判断相关性的视频检索场景中，模型可动态选择最佳模态组合并获得优于独立模态检索的效果。
conclusion: 表明统一编码多模态并在晚期交互中融合，是提升复杂视频内容检索鲁棒性的有效路径。
---

## Abstract
Online video content is richly multimodal: a single video might blend vision, speech, ambient audio, and on-screen text. Conventional retrieval systems typically treat these modalities as independent retrieval sources, which can lead to noisy and subpar results.
In this work, we explore multimodal video content retrieval, where relevance can be scored from a single modality or jointly across multiple modalities. Consequently, an effective retriever must dynamically determine which modality (or set of modalities) best address a given query. We introduce CLaMR, a multimodal, late-interaction retriever that jointly indexes four modalities: video frames, transcribed speech, on-screen text, and metadata. CLaMR jointly encodes all modalities within a unified multimodal backbone for improved contextualization and is trained to enhance dynamic modality selection via two key innovations. First, to overcome the lack of suitable training data, we introduce MultiVent 2.0++, a large-scale synthetic dataset built on MultiVent 2.0 (a collection of event-centric videos in various languages paired with English queries) with modality-targeted queries to teach modality selection. Next, we propose a modality-aware contrastive loss that trains the model on both a standard contrastive objective and an objective for learning correct modality usage. On the test sets of MultiVent 2.0++ and MSRVTT, we observe that conventional aggregation strategies, such as averaging similarities for baseline retrievers, often degrade performance by introducing noise from irrelevant modalities. In contrast, CLaMR consistently outperforms existing retrievers: on MultiVent 2.0++, CLaMR improves nDCG@10 by 25.6 points over the best-performing single-modality retriever and by 35.4 points over the best-performing multi-modality retriever. We illustrate the downstream utility of CLaMR with experiments on long-video QA, where it improves performance by 3.50% over LanguageBind on Video-MME and 1.42% over dense frame sampling on LongVideoBench.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
联合索引视频帧、语音、屏幕文字与元数据的多模态晚期交互检索器。

### 2. 核心内容
现有视频检索系统通常把视觉、语音、屏幕文字与元数据当作彼此独立的检索源，容易产生噪声与次优结果。本文提出CLaMR，一种晚期交互多模态检索器，将四种模态联合编码并统一索引，使相关性可由单一模态或跨模态联合判定，从而按查询动态选择最合适的模态组合，在复杂视频内容检索中取得更优表现，为多模态检索提供了可复用的建模范式。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=AXFuBS3ujj](https://openreview.net/forum?id=AXFuBS3ujj)
