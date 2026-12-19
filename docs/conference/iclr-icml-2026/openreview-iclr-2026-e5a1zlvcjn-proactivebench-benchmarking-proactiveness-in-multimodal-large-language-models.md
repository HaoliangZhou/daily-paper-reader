---
title: "ProactiveBench: Benchmarking Proactiveness in Multimodal Large Language Models"
title_zh: ProactiveBench：评测多模态大语言模型的主动性
authors: "Thomas De Min, Subhankar Roy, Stéphane Lathuilière, Elisa Ricci, Massimiliano Mancini"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=e5a1ZlVcjN"
tags: ["query:umr"]
score: 6.0
evidence: 评测多模态大语言模型主动性的基准
tldr: 当图像中目标被部分或完全遮挡时，人类会主动追问或寻求更多视觉线索，但多模态大语言模型是否具备类似主动性尚缺乏评测。本文提出ProactiveBench基准，从七个数据集改造出遮挡物体识别、图像质量增强与粗略草图解读等任务。对21个MLLM的评测显示模型普遍缺乏主动提问能力，该基准填补了MLLM主动性评估的空白。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多模态大语言模型在视觉信息不足时是否主动追问，缺乏系统评测基准。
method: 构建ProactiveBench，基于七个改造数据集覆盖遮挡识别与草图解读等任务。
result: 评测21个MLLM发现其普遍缺乏在不确定时主动寻求信息的倾向。
conclusion: 为MLLM协作场景下的主动性能力评估提供了首个标准化基准。
---

## Abstract
How do multimodal large language models (MLLMs) handle images where the object of interest is partially or fully occluded? While a human would naturally ask follow-up questions or seek additional visual cues before answering, do MLLMs exhibit similar “proactive” behavior by prompting the user for more information? Despite their growing use in collaborative settings, no benchmark currently evaluates the proactiveness of MLLMs. To fill this gap, we introduce ProactiveBench, a benchmark built from seven repurposed datasets to evaluate proactiveness across tasks such as recognizing occluded objects, enhancing image quality, and interpreting coarse sketches, to name a few. We evaluated 21 MLLMs on ProactiveBench and found that they generally lack proactiveness. Model capacity shows no clear correlation with proactiveness, and adding “hints” in the query to elicit proactive suggestions yields only marginal gains. Surprisingly, conversation histories and in-context learning introduce negative biases, hindering performance. Overall, our results highlight the challenge of instilling proactiveness in MLLMs, with ProactiveBench being a first step toward building more proactive models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
评测多模态大语言模型主动性的基准。

### 2. 核心内容
当图像中目标被部分或完全遮挡时，人类会主动追问或寻求更多视觉线索，但多模态大语言模型是否具备类似主动性尚缺乏评测。本文提出ProactiveBench基准，从七个数据集改造出遮挡物体识别、图像质量增强与粗略草图解读等任务。对21个MLLM的评测显示模型普遍缺乏主动提问能力，该基准填补了MLLM主动性评估的空白。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=e5a1ZlVcjN](https://openreview.net/forum?id=e5a1ZlVcjN)
