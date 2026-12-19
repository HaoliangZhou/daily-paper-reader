---
title: "Vision-DeepResearch: Incentivizing DeepResearch Capability in Multimodal Large Language Models"
title_zh: 视觉深度研究：激发多模态大模型的深度研究能力
authors: "Wenxuan Huang, Yu Zeng, Qiuchen Wang, Zhen Fang, Shaosheng Cao, Zheng Chu, Qingyu Yin, Shuang Chen, Zhenfei Yin, Lin Chen, Zehui Chen, Yao Hu, Philip Torr, Feng Zhao, Wanli Ouyang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/483d0d0eab1ac0196bee081fb497d32608a84398.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 用多模态搜索推理增强多模态大模型
tldr: 多模态大模型受限于内部世界知识，现有工具调用式增强方法假设单一图像查询与少量文本查询即可召回关键证据，难以应对真实场景中的视觉噪声与深层推理。本文提出Vision-DeepResearch，激励MLLM进行多轮、多尺度的视觉与文本搜索推理。实验表明该方法在需要大量事实信息的任务上取得显著提升，为多模态检索增强推理提供了新范式。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 现有MLLM的工具调用式检索增强假设单一图像查询即可召回证据，无法应对视觉噪声与深层推理需求。
method: 提出Vision-DeepResearch，激励多模态大模型开展多轮、多尺度的视觉与文本搜索推理以获取充分证据。
result: 在需要大量事实信息的任务上，该方法相比既有工具调用式增强方案取得显著性能提升。
conclusion: 该工作重新定义了多模态搜索设定，为MLLM的深度检索增强推理提供了可行路线。
---

## Abstract
Multimodal large language models (MLLMs) have achieved remarkable success across a broad range of vision tasks.
However, constrained by the capacity of their internal world knowledge, prior work has proposed augmenting MLLMs by ``reasoning-then-tool-call'' for visual and textual search engines to obtain substantial gains on tasks requiring extensive factual information. 
However, these approaches typically define multimodal search in a naive setting, assuming that a single full-level or entity-level image query and few text query suffices to retrieve the key evidence needed to answer the question, which is unrealistic in real-world scenarios with substantial visual noise. 
Moreover, they are often limited in the reasoning depth and search breadth, making it difficult to solve complex questions that require aggregating evidence from diverse visual and textual sources.
Building on this, we propose Vision-DeepResearch, which proposes one new multimodal deep-research paradigm, i.e., performs multi-turn, multi-entity and multi-scale visual and textual search to robustly hit real-world search engines under heavy noise. 
Our Vision-DeepResearch supports dozens of reasoning steps and hundreds of engine interactions, while internalizing deep-research capabilities into the MLLM via cold-start supervision and RL training, resulting in a strong end-to-end multimodal deep-research MLLM.
It substantially outperforming existing multimodal deep-research MLLMs, and workflows built on strong closed-source foundation model such as GPT-5, Gemini-2.5-pro and Claude-4-Sonnet.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用多模态搜索推理增强多模态大模型。

### 2. 核心内容
多模态大模型受限于内部世界知识，现有工具调用式增强方法假设单一图像查询与少量文本查询即可召回关键证据，难以应对真实场景中的视觉噪声与深层推理。本文提出Vision-DeepResearch，激励MLLM进行多轮、多尺度的视觉与文本搜索推理。实验表明该方法在需要大量事实信息的任务上取得显著提升，为多模态检索增强推理提供了新范式。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=2Cgy0P2v8s](https://openreview.net/forum?id=2Cgy0P2v8s)
