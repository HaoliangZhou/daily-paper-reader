---
title: "SMAR: Soft Modality-Aware Routing Strategy for MoE-based Multimodal Large Language Models Preserving Language Capabilities"
title_zh: SMAR：面向MoE多模态大模型的软模态感知路由策略及其语言能力保持
authors: "Guoyang Xia, Yifeng Ding, Fengfa Li, Lei Ren, Chen Wei, Fangxiang Feng, Xiaojie Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=IzAnago8Tl"
tags: ["query:umr"]
score: 6.0
evidence: 面向MoE多模态大模型的模态感知路由正则化
tldr: 将MoE架构扩展到多模态任务时，现有做法或训练成本高昂，或在适配预训练模型后损害原有语言能力。作者提出软模态感知路由SMAR，用KL散度正则化跨模态的路由概率分布，促使专家形成模态专业化分工，而无需改动模型结构或大量文本数据。视觉指令微调实验显示其能较好保持语言能力，为低成本构建多模态MoE模型提供了简单有效的方案。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 构建多模态MoE模型要么训练成本高，要么在适配预训练模型时损害语言能力。
method: 提出软模态感知路由SMAR，用KL散度正则化跨模态路由概率分布，促使专家分工而不改动模型结构。
result: 在视觉指令微调实验中，SMAR在获得多模态能力的同时较好保持了原有语言能力。
conclusion: 为低成本扩展MoE多模态大模型并避免语言能力退化提供了简单有效的正则化手段。
---

## Abstract
Mixture-of-Experts (MoE) architectures have become a key approach for scaling large language models, with growing interest in extending them to multimodal tasks. Existing methods to build multimodal MoE models either incur high training costs or suffer from degraded language capabilities when adapting pretrained models. To address this, we propose Soft Modality-Aware Routing (SMAR), a novel regularization technique that uses Kullback–Leibler divergence to control routing probability distributions across modalities, encouraging expert specialization without modifying model architecture or heavily relying on textual data. Experiments on visual instruction tuning show that SMAR preserves language ability at 86.6% retention with only 2.5% pure text, outperforming baselines while maintaining strong multimodal performance. Our approach offers a practical and efficient solution to balance modality differentiation and language capabilities in multimodal MoE models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向MoE多模态大模型的模态感知路由正则化。

### 2. 核心内容
将MoE架构扩展到多模态任务时，现有做法或训练成本高昂，或在适配预训练模型后损害原有语言能力。作者提出软模态感知路由SMAR，用KL散度正则化跨模态的路由概率分布，促使专家形成模态专业化分工，而无需改动模型结构或大量文本数据。视觉指令微调实验显示其能较好保持语言能力，为低成本构建多模态MoE模型提供了简单有效的方案。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=IzAnago8Tl](https://openreview.net/forum?id=IzAnago8Tl)
