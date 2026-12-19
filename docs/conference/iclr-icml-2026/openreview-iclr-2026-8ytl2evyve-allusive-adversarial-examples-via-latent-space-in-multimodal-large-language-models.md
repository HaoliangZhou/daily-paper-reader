---
title: Allusive Adversarial Examples via Latent Space in Multimodal Large Language Models
title_zh: 多模态大语言模型潜空间中的暗示性对抗样本
authors: "Sijia Xie, Hengyu Liu, Manali Sharma, Ruo Yang, Ning Luo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=8YtL2EVYve"
tags: ["query:umr"]
score: 4.0
evidence: 利用多模态大语言模型共享潜空间的对抗攻击
tldr: 多模态大语言模型依赖图像与文本等异构输入生成文本，现有对抗攻击往往需要改动文本指令，难以隐蔽操纵输出。本文提出暗示性对抗样本，利用跨模态对齐与模型共享潜空间，将目标指令不可感知地编码进非文本模态。在LLaVA、InternVL、Qwen-VL与Gemma上的实验表明攻击高效且有效，揭示了多模态系统潜在的安全风险，提示需加强非文本输入的鲁棒性。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态大模型依赖异构输入生成文本，现有对抗攻击难以在不改变文本指令的情况下隐蔽操纵输出。
method: 提出暗示性对抗样本，借助跨模态对齐与共享潜空间把目标指令编码进非文本模态。
result: 在LLaVA、InternVL、Qwen-VL与Gemma上验证攻击高效有效，暴露多模态系统安全隐患。
conclusion: 揭示共享潜空间带来的跨模态安全风险，强调需提升非文本输入的鲁棒性。
---

## Abstract
Multimodal large language models (MLLMs) generate text by conditioning on heterogeneous inputs such as images and text. We present allusive adversarial examples, a new class of attacks that imperceptibly encode target instructions into non-textual modalities. Unlike prior adversarial examples, these attacks manipulate model outputs without altering the textual instruction. To construct them, we introduce a practical learning framework that leverages cross-modal alignment and exploits the shared latent space of MLLMs. Empirical evaluation on LLaVA, InternVL, Qwen-VL, and Gemma demonstrates that our method produces efficient and effective adversarial examples, uncovering a critical security risk in multimodal systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用多模态大语言模型共享潜空间的对抗攻击。

### 2. 核心内容
多模态大语言模型依赖图像与文本等异构输入生成文本，现有对抗攻击往往需要改动文本指令，难以隐蔽操纵输出。本文提出暗示性对抗样本，利用跨模态对齐与模型共享潜空间，将目标指令不可感知地编码进非文本模态。在LLaVA、InternVL、Qwen-VL与Gemma上的实验表明攻击高效且有效，揭示了多模态系统潜在的安全风险，提示需加强非文本输入的鲁棒性。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=8YtL2EVYve](https://openreview.net/forum?id=8YtL2EVYve)
