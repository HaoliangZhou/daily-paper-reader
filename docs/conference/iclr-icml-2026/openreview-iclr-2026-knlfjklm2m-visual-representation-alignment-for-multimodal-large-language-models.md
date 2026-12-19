---
title: Visual Representation Alignment for Multimodal Large Language Models
title_zh: 面向多模态大语言模型的视觉表示对齐
authors: "Heeji Yoon, Jaewoo Jung, Junwan Kim, Hyungyu Choi, Heeseong Shin, Sangbeom Lim, Honggyu An, Chaehyun Kim, Jisang Han, Donghyun Kim, Chanho Eom, Sunghwan Hong, Seungryong Kim"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=kNLFJkLM2m"
tags: ["query:umr"]
score: 5.0
evidence: 将MLLM内部视觉表示与视觉基础模型对齐
tldr: 多模态大语言模型经视觉指令微调后，在目标计数、空间推理等视觉中心任务上仍显薄弱，原因在于纯文本监督使视觉细节在训练中被丢弃。该文提出VIRAL正则化策略，显式对齐MLLM内部视觉表示与预训练视觉基础模型的表示。实验表明该策略能保留更细粒度的视觉信息，提升多项视觉中心任务表现，为改善MLLM视觉表示质量提供了通用手段。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 纯文本监督导致MLLM丢弃视觉编码器的细粒度细节，视觉中心任务表现受限。
method: 提出VIRAL正则化，将MLLM内部视觉表示与预训练视觉基础模型表示显式对齐。
result: 在计数、空间推理等视觉中心任务上取得提升，并保留了更丰富的视觉细节。
conclusion: 表明视觉表示对齐是提升MLLM视觉理解能力的简单有效途径。
---

## Abstract
Multimodal large language models (MLLMs) trained with visual instruction tuning have achieved strong performance across diverse tasks, yet they remain limited in vision-centric tasks such as object counting or spatial reasoning. We attribute this gap to the prevailing text-only supervision paradigm, which provides only indirect guidance for the visual pathway and often leads MLLMs to discard fine-grained visual details from the vision encoder during training. In this paper, we present VIsual Representation ALignment (VIRAL), a simple yet effective regularization strategy that aligns the internal visual representations of MLLMs with those of pre-trained vision foundation models (VFMs). By explicitly enforcing this alignment, VIRAL enables the model not only to retain critical visual details from its own vision encoder but also to complement additional visual knowledge from VFMs, thereby enhancing its ability to reason over complex visual inputs. Our experiments consistently demonstrate performance improvements across all tasks on widely adopted multimodal benchmarks, with gains reaching up to 17.3% and an average improvement of 9.4% over the baseline. Furthermore, we conduct comprehensive ablation studies to validate the key design choices underlying our framework. We believe this simple finding opens up an important direction for the effective integration of visual information in training MLLMs.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将MLLM内部视觉表示与视觉基础模型对齐。

### 2. 核心内容
多模态大语言模型经视觉指令微调后，在目标计数、空间推理等视觉中心任务上仍显薄弱，原因在于纯文本监督使视觉细节在训练中被丢弃。该文提出VIRAL正则化策略，显式对齐MLLM内部视觉表示与预训练视觉基础模型的表示。实验表明该策略能保留更细粒度的视觉信息，提升多项视觉中心任务表现，为改善MLLM视觉表示质量提供了通用手段。

### 3. 对应检索需求
Multimodal large language models。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=kNLFJkLM2m](https://openreview.net/forum?id=kNLFJkLM2m)
