---
title: "MINT: Causally Tracing Information Fusion in Multimodal Large Language Models"
title_zh: MINT：因果追踪多模态大语言模型中的信息融合
authors: "Shao-Hsiang Chien, Yang Sui, Hanjie Chen"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=zyu1tXMcbh"
tags: ["query:umr"]
score: 5.0
evidence: 对多模态大模型内部视觉与文本融合的因果分析
tldr: 多模态大语言模型虽能整合视觉与语言信息，但其内部融合机制仍不清楚，难以解释预测与错误成因。本文提出MINT，用因果追踪方法分析语言解码器中视觉与文本信号的融合过程，识别导致物体幻觉和空间描述错误的关键环节。分析结果揭示了多模态信息融合的因果结构，为提升模型可解释性与错误诊断提供了依据。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态大模型内部视觉与文本信号的融合机制尚不清楚，难以解释预测结果与常见错误的成因。
method: 提出MINT，基于因果追踪分析语言解码器中视觉与文本信号的融合路径，定位导致幻觉等错误的关键环节。
result: 分析揭示了多模态信息融合的关键因果结构，有助于解释物体幻觉与空间描述错误。
conclusion: 为多模态大模型的可解释性与错误诊断提供了因果层面的分析工具。
---

## Abstract
Multimodal Large Language Models (MLLMs) have demonstrated impressive performance on tasks that involve understanding and integrating information across different modalities, particularly vision and language. Despite their effectiveness, the internal representations of these Vision Language Models (VLMs) remain poorly understood, making it difficult to interpret their predictions or identify the causes of common errors. A crucial step toward improved interpretability is understanding how visual and textual signals fuse within the language decoder of these models. This integration process is particularly important since failures to properly combine modalities frequently lead to errors such as object hallucinations and incorrect spatial descriptions. In this paper, we systematically investigate the internal mechanisms of multimodal fusion in three representative VLMs: LLaVA-1.5-7B, DeepSeek-VL2-Tiny, and Qwen2-VL-7B. We propose MINT (Multimodal INtervention Tracing), a method that builds on the principle of hidden state patching to create a causal map of multimodal processing by systematically intervening at each layer of the language decoder. From these maps, we identify a critical region we term the `fusion band'—the decisive window of layers where visual and linguistic signals are actively fused to guide the model's output. Our analysis reveals that the location and width of this band are not uniform across models; they highlight fundamental differences in their fusion mechanisms that directly correlate with a model's ability to resolve contradictions, ground language, and perform complex spatial reasoning. This causal mapping offers a diagnostic framework to explain common VLM failures. Finally, we validate the practical utility of MINT by demonstrating a surgical LoRA fine-tuning strategy that targets the identified fusion band, correcting hallucination failures with near-perfect efficiency using less than half the parameters of baseline approaches.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
对多模态大模型内部视觉与文本融合的因果分析。

### 2. 核心内容
多模态大语言模型虽能整合视觉与语言信息，但其内部融合机制仍不清楚，难以解释预测与错误成因。本文提出MINT，用因果追踪方法分析语言解码器中视觉与文本信号的融合过程，识别导致物体幻觉和空间描述错误的关键环节。分析结果揭示了多模态信息融合的因果结构，为提升模型可解释性与错误诊断提供了依据。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=zyu1tXMcbh](https://openreview.net/forum?id=zyu1tXMcbh)
