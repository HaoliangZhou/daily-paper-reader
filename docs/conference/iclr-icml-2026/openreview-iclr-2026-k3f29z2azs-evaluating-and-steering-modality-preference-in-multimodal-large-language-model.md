---
title: Evaluating and Steering Modality Preference in Multimodal Large Language Model
title_zh: 评估与引导多模态大语言模型中的模态偏好
authors: "Yu Zhang, Jinlong Ma, Yongshuai Hou, Xuefeng Bai, Kehai Chen, Yang Xiang, Jun Yu, Min Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=k3F29Z2azs"
tags: ["query:umr"]
score: 5.0
evidence: 评估与引导多模态大语言模型中的模态偏好
tldr: 现有多模态大语言模型虽表现强劲，但其在跨模态证据冲突时是否存在模态偏好尚缺乏系统研究。本文提出MC2基准，通过构造受控的证据冲突场景来评估模型决策中的模态偏好。实验显示20个被测模型普遍存在明显偏好，且该偏好可作为下游任务表现的指示器，并可通过指令引导加以调控。该工作为多模态大模型的行为诊断与可控性研究提供了新视角。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多模态大模型在处理多模态上下文时是否存在模态偏好仍缺乏系统性的研究。
method: 提出MC2基准，构造受控的证据冲突场景以评估并引导模型的模态偏好行为。
result: 20个被测模型均表现出明显模态偏好，该偏好可指示下游表现并受指令调控。
conclusion: 模态偏好可作为诊断多模态大模型能力的指标，并能通过指令实现有效引导。
---

## Abstract
Multimodal large language models (MLLMs) have achieved remarkable performance on complex multimodal tasks. 
However, it remains insufficiently explored whether they exhibit \textit{modality preference}, a tendency to favor one modality over another when processing multimodal contexts.
To study this question, we introduce $MC^2$ benchmark, which constructs controlled evidence-conflict scenarios to systematically evaluate modality preference in decision-making.
Extensive experiments reveals that all 20 tested MLLMs generally demonstrate clear modality preferences, and such preferences can serve as a useful indictor of downstream task performances of MLLMs. 
Further analysis shows that modality preference can be controlled by instruction guidance and be captured within the latent representations of MLLMs.
Built on these insights, we propose a probing and steering method based on representation engineering to explicitly control modality preference without requiring additional fine-tuning. 
This method effectively amplifies modality preference toward a desired direction and demonstrates promising improvements across multiple downstream applications, including multimodal visual understanding and multimodal machine translation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
评估与引导多模态大语言模型中的模态偏好。

### 2. 核心内容
现有多模态大语言模型虽表现强劲，但其在跨模态证据冲突时是否存在模态偏好尚缺乏系统研究。本文提出MC2基准，通过构造受控的证据冲突场景来评估模型决策中的模态偏好。实验显示20个被测模型普遍存在明显偏好，且该偏好可作为下游任务表现的指示器，并可通过指令引导加以调控。该工作为多模态大模型的行为诊断与可控性研究提供了新视角。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=k3F29Z2azs](https://openreview.net/forum?id=k3F29Z2azs)
