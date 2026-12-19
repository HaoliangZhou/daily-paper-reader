---
title: "STT: Towards Training-Free Zero-Shot Composed Image Retrieval via Semantic Transition and Transportation"
title_zh: STT：通过语义转移与传输实现免训练零样本组合图像检索
authors: "Miaoge Li, Dongsheng Wang, Zening Sun, Jinsen Zhang, Hui Huang, Jingcai Guo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=unphMN7NDP"
tags: ["query:umr"]
score: 9.0
evidence: 通过语义转移实现免训练零样本组合图像检索
tldr: 免训练零样本组合图像检索中，基于大模型生成目标描述的方法易引入参考图像的多余特征，且点对点对齐难以刻画多样组合。本文提出STT，通过语义转移与传输机制处理图像与修改文本之间的语义差距，实现更灵活的组合对齐。实验表明该方法在未见多模态检索设置下优于现有免训练方案，提升了组合图像检索的泛化能力。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有免训练零样本组合图像检索生成的描述易混入参考图像多余特征，且点对点对齐难以捕捉多样组合。
method: 提出STT，利用语义转移与传输机制处理图像与修改文本间的语义差距，实现更灵活的组合检索对齐。
result: 实验表明STT在零样本组合图像检索上优于现有免训练方法，泛化性更强。
conclusion: 为未见多模态检索场景提供了无需训练的通用组合检索方案。
---

## Abstract
Training-free zero-shot composed image retrieval (ZS-CIR) models are recently gaining increasing research interest due to their generalizability and flexibility in unseen multimodal retrieval. Recent LLM-based advances focus on generating the expected target caption by exploring the compositional ability behind the LLMs. Although efficient, we find that 1) the generated captions tend to introduce unexpected features from the reference image due to the semantic gap between the input image and text modification, where the image contains much more details than the text; 2) the point-to-point alignment during the retrieval stage fails to capture diverse compositions.
To address these challenges, this paper introduces a novel Semantic Transition and Transportation (STT) framework for training-free ZS-CIR tasks. Specifically, given the composed caption inferred by an LLM, we aim to refine it through a transition vector in the embedding space and make it closer to the target image. Combining LLMs with user instruction, the refined caption concentrates more on the core modification intent and thus filters out unnecessary noise. Moreover, to explore diverse alignment during the retrieval stage, we model the caption and image as discrete distributions and reformulate the retrieval task as a set-to-set alignment task. Finally, a bidirectional transportation distance is developed to consider fine-grained alignments across modalities and calculate the retrieval score.
Extensive experiments and ablations demonstrate that our method can be general, effective, and beneficial for many CIR tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
通过语义转移实现免训练零样本组合图像检索。

### 2. 核心内容
免训练零样本组合图像检索中，基于大模型生成目标描述的方法易引入参考图像的多余特征，且点对点对齐难以刻画多样组合。本文提出STT，通过语义转移与传输机制处理图像与修改文本之间的语义差距，实现更灵活的组合对齐。实验表明该方法在未见多模态检索设置下优于现有免训练方案，提升了组合图像检索的泛化能力。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=unphMN7NDP](https://openreview.net/forum?id=unphMN7NDP)
