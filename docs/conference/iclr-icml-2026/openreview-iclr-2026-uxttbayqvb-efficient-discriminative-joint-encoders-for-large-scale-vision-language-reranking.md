---
title: Efficient Discriminative Joint Encoders for Large Scale Vision-Language Reranking
title_zh: 面向大规模视觉-语言重排序的高效判别式联合编码器
authors: "Mitchell Keren Taraday, Shahaf Wagner, Chaim Baskin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=UXtTBAyqVB"
tags: ["query:umr"]
score: 9.0
evidence: 面向多模态检索的视觉-语言联合编码重排序
tldr: 多模态检索长期依赖CLIP类嵌入向量检索，缺乏像文本检索那样实用的联合编码重排序器，而BLIP等模型受制于昂贵的视觉特征提取。为此作者提出EDJE，离线预计算视觉token并通过轻量注意力适配器压缩，使在线推理只需在少量视觉token与文本上运行紧凑联合编码器。实验表明其在保持强检索效果的同时大幅降低推理开销，使大规模视觉-语言重排序得以落地，为多模态检索补齐了关键一环。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 多模态检索仍主要依赖CLIP式向量检索，缺少实用的视觉-语言联合编码重排序器，而BLIP等模型视觉特征提取开销过大。
method: 提出EDJE，离线预计算视觉token并用轻量注意力适配器压缩，在线仅对少量视觉token与文本运行紧凑联合编码器。
result: 在大规模视觉-语言检索重排序上保持强检索性能的同时显著降低在线推理成本，使联合编码器重排序可实际部署。
conclusion: 为多模态检索提供了可扩展的高效判别式重排序方案，补齐了视觉-语言联合编码器这一环节。
---

## Abstract
Multimodal retrieval still leans on embedding-based models like CLIP for fast
vector search over pre-computed image embeddings. Yet, unlike text retrieval
where joint-encoder rerankers are standard, comparable vision–language rerankers
are largely absent. We find that seminal joint encoders such as BLIP are severely
bottlenecked by an expensive visual feature-extraction stage, preventing practical deployment at scale.
Motivated by this bottleneck, we introduce EDJE , an
Efficient Discriminative Joint Encoder that precomputes vision tokens offline and
compresses them via a lightweight attention-based adapter, so online inference runs
only a compact joint encoder over a small set of visual tokens plus the text. EDJE
preserves strong retrieval performance while drastically reducing storage and online
compute, enabling high-throughput inference. Specifically, EDJE processes 50k
image–text pairs/second while requiring 49kB of disk storage per image, matching
prior art on Flickr (zero-shot) and COCO (fine-tuned) retrieval.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多模态检索的视觉-语言联合编码重排序。

### 2. 核心内容
多模态检索长期依赖CLIP类嵌入向量检索，缺乏像文本检索那样实用的联合编码重排序器，而BLIP等模型受制于昂贵的视觉特征提取。为此作者提出EDJE，离线预计算视觉token并通过轻量注意力适配器压缩，使在线推理只需在少量视觉token与文本上运行紧凑联合编码器。实验表明其在保持强检索效果的同时大幅降低推理开销，使大规模视觉-语言重排序得以落地，为多模态检索补齐了关键一环。

### 3. 对应检索需求
Multimodal Retrieval。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=UXtTBAyqVB](https://openreview.net/forum?id=UXtTBAyqVB)
