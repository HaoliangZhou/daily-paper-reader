---
title: Very Efficient Listwise Multimodal Reranking for Long Documents
title_zh: 面向长文档的高效列表式多模态重排序
authors: "Yiqun Sun, Pengfei Wei, Lawrence B. Hsieh"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/0af73d0f2188575221122cd269e93cd0cade4106.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 面向多模态检索的高效列表式重排序
tldr: 列表式重排序是视觉检索与多模态RAG中的关键但高开销环节，现有VLM重排序器因视觉token过长和自回归解码导致延迟过高。本文提出ZipRerank，通过查询-图像早期交互缩短输入，并在单次前向中为所有候选打分，从而消除多步生成。采用文本重排序数据渲染为图像的列表式预训练与VLM教师监督的多模态微调两阶段训练。实验显示其在保持精度的同时大幅降低延迟。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: VLM列表式重排序在长文档多模态检索中精度虽高，但受视觉token过长与自回归解码影响延迟过高。
method: 提出ZipRerank，用查询-图像早期交互压缩输入，并在单次前向中为全部候选打分，配合两阶段训练配方。
result: 实验表明该方法在保持列表式重排序精度的同时显著降低多模态检索的时延开销。
conclusion: 该工作使多模态重排序在实际长文档检索与M-RAG系统中变得可负担。
---

## Abstract
Listwise reranking is a critical yet costly component in vision-centric retrieval and multimodal retrieval-augmented generation (M-RAG) over long documents. Although recent VLM-based rerankers achieve strong accuracy, they are often impractical due to long visual-token inputs and autoregressive decoding, resulting in high latency. We propose ZipRerank, a very efficient listwise multimodal reranker that directly addresses both bottlenecks: it shortens the input via query-image early interaction and eliminates multi-step generation by scoring all candidates in a single forward pass. ZipRerank is trained with a two-stage recipe: listwise pretraining on large-scale text reranking data rendered as images, followed by multimodal finetuning with VLM-teacher supervision and a soft-ranking objective to handle noisy rankings. Extensive experiments on the MMDocIR benchmark demonstrate that ZipRerank matches or surpasses state-of-the-art multimodal rerankers while reducing LLM inference latency by up to an order of magnitude, making it well-suited for latency-sensitive real-world systems. Source code is available at https://anonymous.4open.science/r/ZipRerank.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态检索的高效列表式重排序。

### 2. 核心内容
列表式重排序是视觉检索与多模态RAG中的关键但高开销环节，现有VLM重排序器因视觉token过长和自回归解码导致延迟过高。本文提出ZipRerank，通过查询-图像早期交互缩短输入，并在单次前向中为所有候选打分，从而消除多步生成。采用文本重排序数据渲染为图像的列表式预训练与VLM教师监督的多模态微调两阶段训练。实验显示其在保持精度的同时大幅降低延迟。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=9lV4ZvcOAL](https://openreview.net/forum?id=9lV4ZvcOAL)
