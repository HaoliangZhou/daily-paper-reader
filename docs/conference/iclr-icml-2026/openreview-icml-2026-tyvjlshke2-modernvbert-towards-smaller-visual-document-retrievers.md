---
title: "ModernVBERT: Towards Smaller Visual Document Retrievers"
title_zh: ModernVBERT：面向更小的视觉文档检索器
authors: "Paul Teiletche, Quentin Macé, Max Conti, António Loison, Gautier Viaud, Pierre Colombo, Manuel Faysse"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf/151de7aab313d4daaa7959e309cf8b022f720218.pdf"
tags: ["query:umr"]
score: 8.0
evidence: 系统构建视觉文档检索嵌入模型
tldr: 视觉文档检索通常直接嵌入文档页面图像，但现有模型多由生成式视觉语言模型改造而来，其设计未必最优。本文从头系统构建VDR模型，通过控制实验分析注意力掩码、多模态数据配比与对比目标等训练因素的影响。结果发现生成式建模制约了检索性能，所提更小的检索器在效率与效果上更具优势，为文档检索嵌入模型设计提供了新参考。
source: ICML-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉文档检索模型多由生成式视觉语言模型改造而来，其设计选择是否最优尚未被系统检验。
method: 从头系统构建VDR模型，通过控制实验考察注意力掩码、多模态数据配比与对比目标等训练因素的影响。
result: 实验表明生成式建模限制了当前VDR性能，所提更小的检索器模型可取得更强或相当的检索效果。
conclusion: 为视觉文档检索提供了更高效的小型化嵌入模型设计路径。
---

## Abstract
Large-scale document retrieval (search) is key in many modern industrial AI pipelines to ground models with relevant contextual information. Increasingly, Visual Document Retrieval (VDR) models, which directly embed images of document pages, are used as an alternative to text-only retrievers. While these models are historically repurposed generative VLMs fine-tuned for embedding tasks, we revisit this design choice in this paper and systematically develop strong VDR models from the ground up. Through controlled experiments, we isolate the impact of key training factors such as attention masking, multi-modal data regimes, and contrastive objectives at all phases of training. Our findings confirm current VDR performance is constrained by generative modeling, especially in multi-vector settings. Building on these insights, we train ModernVBERT, a 250M-parameter vision-language encoder that outperforms recent models up to 10 times its size when fine-tuned on document retrieval tasks. Thanks to its compact design, ModernVBERT enables efficient retrieval inference on CPU hardware, while maintaining competitive performance. Models, code and data are available at https://huggingface.co/ModernVBERT.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
系统构建视觉文档检索嵌入模型。

### 2. 核心内容
视觉文档检索通常直接嵌入文档页面图像，但现有模型多由生成式视觉语言模型改造而来，其设计未必最优。本文从头系统构建VDR模型，通过控制实验分析注意力掩码、多模态数据配比与对比目标等训练因素的影响。结果发现生成式建模制约了检索性能，所提更小的检索器在效率与效果上更具优势，为文档检索嵌入模型设计提供了新参考。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICML-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=TyVJlSHke2](https://openreview.net/forum?id=TyVJlSHke2)
