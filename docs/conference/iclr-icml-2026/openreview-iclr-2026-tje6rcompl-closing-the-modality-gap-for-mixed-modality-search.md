---
title: Closing the Modality Gap for Mixed Modality Search
title_zh: 消除混合模态搜索中的模态鸿沟
authors: "Binxu Li, Yuhui Zhang, Xiaohan Wang, Weixin Liang, Ludwig Schmidt, Serena Yeung-Levy"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=tJE6rcoMPL"
tags: ["query:umr"]
score: 9.0
evidence: 跨图像文本与多模态文档的混合模态检索
tldr: 混合模态搜索需在图像、文本与多模态文档构成的异构语料中检索，而CLIP等对比视觉语言模型存在明显模态鸿沟，导致模态内排序偏差与跨模态融合失效。本文提出GR-CLIP，一种轻量的后处理校准方法，用于消除CLIP嵌入空间中的模态鸿沟。在首个混合模态搜索基准MixBench上的评测验证了其有效性，为跨模态统一检索提供了简单可部署的方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 混合模态搜索中，CLIP类模型存在明显模态鸿沟，导致模态内排序偏差与跨模态融合失败。
method: 提出GR-CLIP，一种轻量后处理校准方法，用于消除CLIP嵌入空间中的模态鸿沟。
result: 在首个混合模态搜索基准MixBench上验证了该校准方法的检索效果提升。
conclusion: 为异构语料下的统一跨模态检索提供了可部署的校准方案。
---

## Abstract
Mixed modality search, retrieving information across a heterogeneous corpus composed of images, texts, and multimodal documents, is an important yet underexplored real-world application. In this work, we investigate how contrastive vision-language models, such as CLIP, perform on the mixed modality search task. Our analysis reveals a critical limitation: these models exhibit a pronounced modality gap in the embedding space, where image and text embeddings form distinct clusters, leading to intra-modal ranking bias and inter-modal fusion failure. To address this issue, we propose GR-CLIP, a lightweight post-hoc calibration method that removes the modality gap in CLIP’s embedding space. Evaluated on MixBench, the first benchmark specifically designed for mixed modality search, GR-CLIP improves NDCG@10 by up to 26% over CLIP, surpasses recent vision-language generative embedding models by 4%, while using 75x less compute.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
跨图像文本与多模态文档的混合模态检索。

### 2. 核心内容
混合模态搜索需在图像、文本与多模态文档构成的异构语料中检索，而CLIP等对比视觉语言模型存在明显模态鸿沟，导致模态内排序偏差与跨模态融合失效。本文提出GR-CLIP，一种轻量的后处理校准方法，用于消除CLIP嵌入空间中的模态鸿沟。在首个混合模态搜索基准MixBench上的评测验证了其有效性，为跨模态统一检索提供了简单可部署的方案。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=tJE6rcoMPL](https://openreview.net/forum?id=tJE6rcoMPL)
