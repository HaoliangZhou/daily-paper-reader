---
title: "ASRU: Activation Steering Meets Reinforcement Unlearning for Multimodal Large Language Models"
title_zh: ASRU：结合激活引导与强化遗忘的多模态大语言模型方法
authors: "Jiahui Guang, Haiyan Wang, Yingjie Zhu, Cuiyun Gao, Jing Li, Di Shao, Zhaoquan Gu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/6ac4503610d9565cb6c39f8bc20fafcae7b35420.pdf"
tags: ["query:umr"]
score: 4.0
evidence: 面向多模态大语言模型的可控多模态遗忘框架
tldr: 多模态大语言模型在预训练中可能记住敏感跨模态信息，而现有遗忘方法只关注输出偏差，忽视遗忘后的生成质量，容易导致幻觉或生硬回复。本文提出可控的多模态遗忘框架ASRU，先通过激活重定向诱导初始拒答行为，再利用定制奖励函数优化细粒度拒答边界。实验表明该方法在遗忘有效性与生成质量之间取得更好平衡，为多模态模型的安全可用遗忘提供了新方案。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态大模型预训练会记住敏感跨模态信息，现有遗忘方法只看输出偏差而忽视遗忘后生成质量。
method: 提出可控遗忘框架ASRU，先用激活重定向诱导拒答，再用定制奖励函数优化细粒度拒答边界。
result: 实验表明ASRU在遗忘效果与生成质量间取得更好平衡，减少幻觉与生硬回复。
conclusion: 将生成质量纳入核心评估，为多模态模型的安全遗忘提供更可用方案。
---

## Abstract
Multimodal large language models (MLLMs) may memorize sensitive cross-modal information during pretraining, making machine unlearning (MU) crucial. Existing methods typically evaluate unlearning effectiveness based on output deviations, while overlooking the generation quality after unlearning. This can easily lead to hallucinated or rigid responses, thereby affecting the usability and safety of the unlearned model. To address this issue, we propose ASRU, a controllable multimodal unlearning framework that incorporates generation quality as a core evaluation objective. ASRU first induces initial refusal behavior through activation redirection, and then optimizes fine-grained refusal boundaries using a customized reward function, thereby achieving a better trade-off between target knowledge unlearning and model utility. Experiments on Qwen3-VL show that ASRU significantly improves unlearning effectiveness (+24.6%) on average and generation quality (5.8×) on average  while effectively preserving model utility, using only a small amount of retained supervision data.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态大语言模型的可控多模态遗忘框架。

### 2. 核心内容
多模态大语言模型在预训练中可能记住敏感跨模态信息，而现有遗忘方法只关注输出偏差，忽视遗忘后的生成质量，容易导致幻觉或生硬回复。本文提出可控的多模态遗忘框架ASRU，先通过激活重定向诱导初始拒答行为，再利用定制奖励函数优化细粒度拒答边界。实验表明该方法在遗忘有效性与生成质量之间取得更好平衡，为多模态模型的安全可用遗忘提供了新方案。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=DXq3HH4S5o](https://openreview.net/forum?id=DXq3HH4S5o)
