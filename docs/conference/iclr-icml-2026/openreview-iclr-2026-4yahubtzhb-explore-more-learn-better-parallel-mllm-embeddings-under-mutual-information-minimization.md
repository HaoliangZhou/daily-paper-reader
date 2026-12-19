---
title: "Explore More, Learn Better: Parallel MLLM Embeddings under Mutual Information Minimization"
title_zh: 多探索、学更好：互信息最小化下的并行MLLM嵌入
authors: "Zhicheng Wang, Chen Ju, Xu Chen, Shuai Xiao, Jinsong Lan, Xiaoyong Zhu, Zhiguo Cao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=4YAHuBtzHb"
tags: ["query:umr"]
score: 9.0
evidence: 基于MLLM主干的并行多模态嵌入学习
tldr: 现有多模态嵌入学习受限于单输入、单嵌入与对比监督的范式，把信息丰富的输入压缩为单一向量，未能充分发挥多模态大模型的潜力。作者提出并行解耦框架PDF，利用MLLM可被显式指令引导产生差异化响应的特性，对共享主干做条件化以生成多个并行嵌入，并用互信息最小化保证它们彼此区分。实验表明该框架在多模态嵌入任务上取得更好表现，为超越单一向量范式提供了新思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有多模态嵌入范式局限于单输入、单一嵌入与对比监督，把丰富多面的输入压缩成单一向量，未充分发挥MLLM能力。
method: 提出并行解耦框架PDF，利用MLLM可被指令引导生成差异化响应的特性，对共享MLLM主干进行条件化以产出多个并行嵌入。
result: 在互信息最小化约束下，多个嵌入覆盖输入的不同侧面，在多模态嵌入与检索任务上取得更优表现。
conclusion: 为多模态嵌入学习提供了超越单一向量范式的新思路，释放了MLLM的表达潜力。
---

## Abstract
Embedding models are a cornerstone of modern AI. Driven by Multimodal Large Language Models (MLLMs), they have made great progress in architecture and data curation, while the holistic paradigm is still limited to SSC, {\em i.e.}, single input, singular embedding, contrastive supervision, which collapses rich, multifaceted inputs into monolithic embeddings and fails to fully exploit MLLM capabilities. In this paper, we tailor one \textbf{P}arallel \textbf{D}ecoupling \textbf{F}ramework (PDF) for multimodal embedding learning, by utilizing the proprietary steerability of MLLMs, {\em i.e.}, their ability to flexibly generate quite differentiated response under explicit instructions. Concretely, PDF conditions a shared MLLM backbone on distinct, learnable prefixes to roll out multiple parallel paths for one input, then relies on these paths to obtain parallel embeddings. To promote full parallel diversity, we employ Mutual Information Minimization (MIM) as an explicit constraint, coupled with per-path contrastive supervision to maintain semantic alignment. Such dual-objectives force PDF to yield robust semantic coverage and a generalizable embedding space. Ultimately, the remarkable embedding space are accessible at inference via one single forward pass, incurring negligible computational overhead. We instantiate PDF on multiple MLLM backbones and prove its effectiveness on MMEB benchmark. Significant gains are consistently achieved across various resolutions and model sizes, {\em e.g.}, boosting the VLM2Vec-LLaVA-1.6-LR model by a remarkable +8.9\% (7B), and the VLM2Vec-Qwen2VL models by +4.2\% (2B) and +3.1\% (7B). In terms of efficiency, our 2B model surpasses its baseline by +2.6\% using only half the computational budget. Code will be available.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于MLLM主干的并行多模态嵌入学习。

### 2. 核心内容
现有多模态嵌入学习受限于单输入、单嵌入与对比监督的范式，把信息丰富的输入压缩为单一向量，未能充分发挥多模态大模型的潜力。作者提出并行解耦框架PDF，利用MLLM可被显式指令引导产生差异化响应的特性，对共享主干做条件化以生成多个并行嵌入，并用互信息最小化保证它们彼此区分。实验表明该框架在多模态嵌入任务上取得更好表现，为超越单一向量范式提供了新思路。

### 3. 对应检索需求
Multimodal Embeddings。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=4YAHuBtzHb](https://openreview.net/forum?id=4YAHuBtzHb)
