---
title: "LEMUR: Leveraging Vision-Language Models for Fine-Grained Multimodal Retrieval"
title_zh: LEMUR：利用视觉语言模型实现细粒度多模态检索
authors: "Xun Liang, Honghui Yang, Weihang Pan, Boyuan Pan, Yao Hu, Binbin Lin, Deng Cai"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=IF4ccCwSKd"
tags: ["query:umr"]
score: 8.0
evidence: 基于视觉语言模型的区域级细粒度多模态检索
tldr: 现有基于CLIP或VLM的检索方法多聚焦图像级任务，难以应对电商商品搜索等需要区域级细粒度匹配的场景。本文提出LEMUR框架，引入区域感知编码器从查询区域提取细节特征以补充全局图像表示，在不损失图像级性能的前提下增强区域表示。实验表明其在细粒度多模态检索上取得提升。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 现有CLIP或VLM检索方法停留在图像级匹配，无法满足电商等场景的区域级细粒度检索需求。
method: 提出LEMUR框架，用区域感知编码器提取查询区域细节特征，并与全局图像表示互补融合。
result: 在细粒度多模态检索任务上取得提升，同时保持图像级检索性能不下降。
conclusion: 该工作把多模态检索从图像级推进到区域级，拓展了VLM检索的细粒度应用边界。
---

## Abstract
Fine-grained multimodal retrieval is crucial for many real-world applications. For example, E-commerce product search demands retrieving the product with the most relevant image and description based on specific regions of the query image. However, existing CLIP-based or VLM-based retrieval methods primarily focus on image-level tasks and struggle with region-level applications. In this work, we present LEMUR, a VLM-based fine-grained retrieval framework that enhances the regional representations without compromising its image-level retrieval performance. At its core, LEMUR incorporates a Region-Aware Encoder that extracts detailed features from query regions to complement the global image representation. To further enhance fine-grained retrieval capability, we integrate detailed localized captioning and regional contrastive learning tasks, which strengthen the model's fine-grained understanding and representation. In addition, considering the limitations of existing benchmarks, such as the absence of region-level contrastive pairs and the limited diversity of evaluation tasks, we introduce the FGMB benchmark. It comprises 225k contrastive pairs, covering two metatasks and four multimodal retrieval scenarios. Extensive experiments validate the effectiveness of our approach. LEMUR generally outperforms strong baselines in zero-shot settings. Further training with regional contrastive learning leads to an average improvement of 20% in fine-grained retrieval performance, while achieving comparable or better results in image-level retrieval tasks. The code and data will be released to facilitate future research.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于视觉语言模型的区域级细粒度多模态检索。

### 2. 核心内容
现有基于CLIP或VLM的检索方法多聚焦图像级任务，难以应对电商商品搜索等需要区域级细粒度匹配的场景。本文提出LEMUR框架，引入区域感知编码器从查询区域提取细节特征以补充全局图像表示，在不损失图像级性能的前提下增强区域表示。实验表明其在细粒度多模态检索上取得提升。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=IF4ccCwSKd](https://openreview.net/forum?id=IF4ccCwSKd)
